# VESC Tool 连接、电机控制与数据显示工作流

这份文档关注三条最重要的运行链路：

1. 用户如何在界面上连接 VESC 控制器。
2. 用户如何通过界面或快捷键发送电机控制命令。
3. 控制器回传的数据如何经过信号和槽更新到界面。

它不是 UI 使用手册，而是面向源码阅读的“工作流地图”。如果你想弄清楚一个按钮从界面一路走到串口、TCP、BLE 或 CAN，再从设备回到图表显示，主要看这份。

## 总体架构

核心模块可以分成四层：

| 层级 | 作用 | 主要文件 |
|---|---|---|
| 主窗口层 | 创建页面、右侧工具栏、底部快捷控制区，连接全局信号槽 | `mainwindow.h`、`mainwindow.cpp`、`mainwindow.ui` |
| 页面层 | 连接页、实时数据页、采样数据页等具体 UI | `pages/pageconnection.*`、`pages/pagertdata.*`、`pages/pagesampleddata.*` |
| 通信中枢层 | 保存连接状态，管理串口/TCP/UDP/BLE/CAN，连接 `Commands` 和 `Packet` | `vescinterface.h`、`vescinterface.cpp` |
| 命令和封包层 | 把业务命令编码成 VESC 协议包，解析控制器返回的数据 | `commands.h`、`commands.cpp`、`packet.h`、`packet.cpp`、`vbytearray.*` |

可以把关系想成这样：

```text
UI 页面 / 主窗口按钮
        |
        v
VescInterface::commands()
        |
        v
Commands 生成命令字节
        |
        v
VescInterface 选择传输通道
        |
        v
Packet 封包 -> 串口/TCP/UDP/BLE/CAN
        |
        v
控制器执行命令并返回数据
        |
        v
Packet 解包 -> Commands::processPacket()
        |
        v
emit valuesReceived / samplesReceived / statusMessage ...
        |
        v
MainWindow / PageRtData / PageSampledData 更新界面
```

## 入口：MainWindow 创建全局对象和页面

主窗口构造函数在 `mainwindow.cpp` 中完成大部分全局初始化。

关键对象：

```cpp
mVesc = new VescInterface(this);
mPreferences = new Preferences(this);
mPreferences->setVesc(mVesc);
```

`mVesc` 是全项目里最关键的通信对象。绝大多数页面都会通过 `setVesc(mVesc)` 拿到同一个 `VescInterface`，然后调用：

```cpp
mVesc->commands()
mVesc->mcConfig()
mVesc->appConfig()
```

主窗口在 `MainWindow::reloadPages()` 中创建页面。例如连接页和实时数据页：

```cpp
mPageConnection = new PageConnection(this);
mPageConnection->setVesc(mVesc);
ui->pageWidget->addWidget(mPageConnection);

mPageRtData = new PageRtData(this);
mPageRtData->setVesc(mVesc);
ui->pageWidget->addWidget(mPageRtData);
```

位置：

- `MainWindow::MainWindow()`：`mainwindow.cpp`
- `MainWindow::reloadPages()`：`mainwindow.cpp`
- 页面类声明：`mainwindow.h`
- 主窗口 UI：`mainwindow.ui`

## 连接工作流

### 连接页面在哪里

连接页面对应：

- `pages/pageconnection.h`
- `pages/pageconnection.cpp`
- `pages/pageconnection.ui`

页面类是 `PageConnection`。主窗口创建它后调用：

```cpp
mPageConnection->setVesc(mVesc);
```

这个调用让连接页获得通信中枢 `VescInterface`。

### PageConnection 初始化了哪些信号槽

`PageConnection` 构造函数里创建了一个 20ms 定时器：

```cpp
mTimer = new QTimer(this);
connect(mTimer, SIGNAL(timeout()),
        this, SLOT(timerSlot()));
mTimer->start(20);
```

这个定时器主要用于刷新连接页上的状态文本、CAN 转发状态、TCP/UDP server 显示等。

`PageConnection::setVesc()` 里连接了若干和设备发现、CAN、配对相关的信号：

```cpp
connect(mVesc->commands(), SIGNAL(pingCanRx(QVector<int>,bool)),
        this, SLOT(pingCanRx(QVector<int>,bool)));
connect(mVesc, SIGNAL(CANbusNewNode(int)),
        this, SLOT(CANbusNewNode(int)));
connect(mVesc, SIGNAL(CANbusInterfaceListUpdated()),
        this, SLOT(CANbusInterfaceListUpdated()));
connect(mVesc, SIGNAL(pairingListUpdated()),
        this, SLOT(pairingListUpdated()));
```

如果启用了蓝牙，还会连接 BLE 扫描完成信号：

```cpp
connect(mVesc->bleDevice(), SIGNAL(scanDone(QVariantMap,bool)),
        this, SLOT(bleScanDone(QVariantMap,bool)));
```

### 串口连接按钮的调用链

用户在 Connection 页点击串口连接按钮后，进入：

```cpp
PageConnection::on_serialConnectButton_clicked()
```

它调用：

```cpp
mVesc->connectSerial(ui->serialPortBox->currentData().toString(),
                     ui->serialBaudBox->value());
```

对应文件：

- UI 按钮：`pages/pageconnection.ui`
- 按钮槽函数：`pages/pageconnection.cpp`
- 真正连接串口：`VescInterface::connectSerial()`，在 `vescinterface.cpp`

`VescInterface::connectSerial()` 做的事情包括：

1. 检查串口是否存在。
2. 检查 Unix 下串口文件是否可写。
3. 设置端口名、波特率、数据位、校验位、停止位、流控。
4. 保存最后连接的串口和波特率。
5. 设置最后连接类型为 `CONN_SERIAL`。

关键片段：

```cpp
mSerialPort->setPortName(port);
mSerialPort->open(QIODevice::ReadWrite);
mSerialPort->setBaudRate(baudrate);
mSerialPort->setDataBits(QSerialPort::Data8);
mSerialPort->setParity(QSerialPort::NoParity);
mSerialPort->setStopBits(QSerialPort::OneStop);
mSerialPort->setFlowControl(QSerialPort::NoFlowControl);
```

### 串口数据接收链路

`VescInterface` 构造时把串口的 `readyRead()` 信号连接到自己的槽：

```cpp
connect(mSerialPort, SIGNAL(readyRead()),
        this, SLOT(serialDataAvailable()));
```

串口收到字节后：

```cpp
void VescInterface::serialDataAvailable()
{
    while (mSerialPort->bytesAvailable() > 0) {
        mPacket->processData(mSerialPort->readAll());
    }
}
```

也就是：

```text
QSerialPort::readyRead()
    -> VescInterface::serialDataAvailable()
    -> Packet::processData()
    -> Packet::packetReceived(QByteArray&)
    -> VescInterface::packetReceived(QByteArray&)
    -> Commands::processPacket()
```

`Packet` 负责处理 VESC 协议的帧结构、长度、CRC 等；`Commands` 负责理解 payload 里的命令 ID 和数据含义。

### TCP、UDP、BLE、CAN 的位置

连接方式不止串口。对应入口都在 `PageConnection` 和 `VescInterface`：

| 方式 | PageConnection 槽函数 | VescInterface 方法 | 相关底层对象 |
|---|---|---|---|
| 串口 | `on_serialConnectButton_clicked()` | `connectSerial()` | `QSerialPort` |
| TCP | `on_tcpConnectButton_clicked()` | `connectTcp()` | `QTcpSocket` |
| UDP | `on_udpConnectButton_clicked()` | `connectUdp()` | `QUdpSocket` |
| BLE | `on_bleConnectButton_clicked()` | `connectBle()` | `BleUart` / `BleUartDummy` |
| CAN bus | `on_CANbusConnectButton_clicked()` | `connectCANbus()` | `QCanBusDevice` |

虽然传输通道不同，但最终都会尽量汇入同一套：

```text
Packet 解包
Commands::processPacket()
Commands emit 信号
页面更新 UI
```

这就是项目设计比较清楚的地方：页面不需要关心底层到底是 USB 串口、TCP 还是 BLE。页面只调用 `mVesc->commands()`。

## 电机控制工作流

电机控制主要来自两个地方：

1. 主窗口底部的即时控制按钮。
2. Keyboard Control 键盘快捷控制。

相关文件：

- 控制按钮 UI：`mainwindow.ui`
- 按钮槽函数：`mainwindow.cpp`
- 命令编码：`commands.cpp`
- 通信发送：`vescinterface.cpp`、`packet.cpp`

### 底部按钮到 Commands 的链路

主窗口底部有这些按钮和数值框：

| UI 控件 | 代码名 | 触发槽函数 | Commands 方法 |
|---|---|---|---|
| Duty cycle | `dutyBox` + `dutyButton` | `on_dutyButton_clicked()` | `setDutyCycle()` |
| Current | `currentBox` + `currentButton` | `on_currentButton_clicked()` | `setCurrent()` |
| Speed | `speedBox` + `speedButton` | `on_speedButton_clicked()` | `setRpm()` |
| Position | `posBox` + `posButton` | `on_posButton_clicked()` | `setPos()` |
| Brake current | `brakeCurrentBox` + `brakeCurrentButton` | `on_brakeCurrentButton_clicked()` | `setCurrentBrake()` |
| Handbrake current | `handbrakeBox` + `handbrakeButton` | `on_handbrakeButton_clicked()` | `setHandbrake()` |
| Stop | `stopButton` | `on_stopButton_clicked()` | `setCurrent(0)` |
| Full brake | `fullBrakeButton` | `on_fullBrakeButton_clicked()` | `setDutyCycle(0)` |

典型例子：

```cpp
void MainWindow::on_currentButton_clicked()
{
    mVesc->commands()->setCurrent(ui->currentBox->value());
    ui->actionSendAlive->setChecked(true);
}
```

这表示：用户点击 Current 按钮后，主窗口从 `currentBox` 取当前值，然后调用 `Commands::setCurrent()`。

### Commands 如何把控制命令变成字节

`Commands` 位于：

- `commands.h`
- `commands.cpp`

以电流控制为例：

```cpp
void Commands::setCurrent(double current)
{
    VByteArray vb;
    vb.vbAppendInt8(COMM_SET_CURRENT);
    vb.vbAppendDouble32(current, 1e3);
    emitData(vb);
}
```

这里做了三件事：

1. 创建一个 `VByteArray`。
2. 写入命令 ID：`COMM_SET_CURRENT`。
3. 把电流值按协议格式压入字节数组，然后调用 `emitData()`。

其他控制命令类似：

```cpp
COMM_SET_DUTY          -> setDutyCycle()
COMM_SET_CURRENT      -> setCurrent()
COMM_SET_CURRENT_BRAKE-> setCurrentBrake()
COMM_SET_RPM          -> setRpm()
COMM_SET_POS          -> setPos()
COMM_SET_HANDBRAKE    -> setHandbrake()
```

`Commands::emitData()` 会处理 CAN 转发和 limited mode，然后发出信号：

```cpp
emit dataToSend(data);
```

### Commands 到 VescInterface 的发送信号槽

`VescInterface` 构造函数里有这条连接：

```cpp
connect(mCommands, SIGNAL(dataToSend(QByteArray&)),
        this, SLOT(cmdDataToSend(QByteArray&)));
```

所以链路变成：

```text
MainWindow::on_currentButton_clicked()
    -> Commands::setCurrent()
    -> Commands::emitData()
    -> emit Commands::dataToSend(QByteArray&)
    -> VescInterface::cmdDataToSend(QByteArray&)
```

然后 `VescInterface` 根据当前连接类型，把数据交给 `Packet` 封包并发出去。

`VescInterface` 里还有：

```cpp
connect(mPacket, SIGNAL(dataToSend(QByteArray&)),
        this, SLOT(packetDataToSend(QByteArray&)));
```

这代表 `Packet` 生成完整 VESC 帧之后，会交给 `VescInterface::packetDataToSend()`，由它写到串口、TCP、UDP、BLE 或 CAN。

### Keyboard Control 工作流

键盘控制在 `MainWindow::eventFilter()` 中处理。

重要条件：

1. 必须已经连接控制器：

```cpp
if (!mVesc->isPortConnected()) {
    return false;
}
```

2. `Keyboard Control` 工具栏按钮必须勾选：

```cpp
if (!ui->actionKeyboardControl->isChecked()) {
    return false;
}
```

3. 如果当前焦点在文本编辑框里，会临时禁用，避免打字时误控：

```cpp
if (qApp->focusWidget() &&
    QString(qApp->focusWidget()->metaObject()->className()).contains("edit", Qt::CaseInsensitive)) {
    ui->actionKeyboardControl->setEnabled(false);
    return false;
}
```

按键对应关系：

| 按键 | 代码行为 |
|---|---|
| `Esc` | 触发 `stopButton->animateClick()` |
| `Up` | 按下：`setCurrent(currentBox)`；松开：`setCurrent(0)` |
| `Down` | 按下：`setCurrent(-currentBox)`；松开：`setCurrent(0)` |
| `PageDown` | 按下：`setCurrentBrake(-currentBox)`；松开：`setCurrent(0)` |
| `Left` / `Right` | 改变 `mKeyLeft` / `mKeyRight`，由 `timerSlot()` 平滑调整 duty |

`Left` / `Right` 不直接在 `eventFilter()` 里发 duty，而是在 `MainWindow::timerSlot()` 里根据 `mKeyLeft`、`mKeyRight` 计算 `keyPower`，再调用：

```cpp
mVesc->commands()->setDutyCycle(keyPower);
```

这让 duty 逐步爬升或下降，而不是按键瞬间跳到大输出。

## 数据显示工作流

数据显示有两类：

1. 主窗口底部的小显示条：当前电流、duty。
2. `Realtime Data` 页面里的文本和图表。

相关文件：

- 主窗口显示：`mainwindow.cpp`、`mainwindow.ui`
- 实时数据页面：`pages/pagertdata.h`、`pages/pagertdata.cpp`、`pages/pagertdata.ui`
- 采样数据页面：`pages/pagesampleddata.*`
- 显示条控件：`widgets/displaybar.*`
- 命令解析：`commands.cpp`
- 数据结构：`datatypes.h`

### 数据请求从哪里发出

主窗口构造函数中设置了多个轮询定时器。实时数据定时器是 `mPollRtTimer`：

```cpp
connect(&mPollRtTimer, &QTimer::timeout, [this]() {
    if (ui->actionRtData->isChecked()) {
        mVesc->commands()->getValues();
        mVesc->commands()->getValuesSetup();
        mPollRtTimer.setInterval(
            int(1000.0 / mSettings.value("poll_rate_rt_data", 50).toDouble()));
    }
});
```

这表示：

1. 用户勾选右侧工具栏的 `Realtime Data`。
2. 定时器周期性调用 `Commands::getValues()`。
3. `Commands::getValues()` 发送 `COMM_GET_VALUES`。
4. 控制器返回实时值。

`Commands::getValues()` 的核心：

```cpp
void Commands::getValues()
{
    if (mTimeoutValues > 0) {
        return;
    }

    mTimeoutValues = mTimeoutCount;

    VByteArray vb;
    vb.vbAppendInt8(COMM_GET_VALUES);
    emitData(vb);
}
```

这里的 `mTimeoutValues` 是防止请求堆积的简单限流机制。

### 控制器返回值如何进入 Commands

接收方向的底层链路是：

```text
串口/TCP/UDP/BLE/CAN 收到字节
    -> VescInterface 对应 dataAvailable 槽函数
    -> Packet::processData()
    -> Packet::packetReceived(QByteArray&)
    -> VescInterface::packetReceived(QByteArray&)
    -> Commands::processPacket(QByteArray)
```

`Commands::processPacket()` 会取出第一个字节作为命令 ID：

```cpp
COMM_PACKET_ID id = COMM_PACKET_ID(vb.vbPopFrontUint8());
```

然后进入 `switch (id)`。当收到 `COMM_GET_VALUES` 对应返回时，会填充 `MC_VALUES values`，最后发出：

```cpp
emit valuesReceived(values, mask);
```

`MC_VALUES` 的定义在 `datatypes.h`，里面包含：

- `temp_mos`
- `temp_motor`
- `current_motor`
- `current_in`
- `duty_now`
- `rpm`
- `id`
- `iq`
- `vd`
- `vq`
- 以及其他实时状态字段

### MainWindow 如何显示电流和 duty

主窗口构造函数里连接了：

```cpp
connect(mVesc->commands(), SIGNAL(valuesReceived(MC_VALUES,unsigned int)),
        this, SLOT(valuesReceived(MC_VALUES,unsigned int)));
```

对应槽函数：

```cpp
void MainWindow::valuesReceived(MC_VALUES values, unsigned int mask)
{
    (void)mask;
    ui->dispCurrent->setVal(values.current_motor);
    ui->dispDuty->setVal(values.duty_now * 100.0);
}
```

这就是底部显示条的更新来源：

```text
Commands::valuesReceived
    -> MainWindow::valuesReceived
    -> dispCurrent / dispDuty
```

### PageRtData 如何显示文本和图表

`Realtime Data` 页面在 `PageRtData::setVesc()` 里也订阅了同一个信号：

```cpp
connect(mVesc->commands(), SIGNAL(valuesReceived(MC_VALUES,uint)),
        this, SLOT(valuesReceived(MC_VALUES,uint)));
```

收到数据后：

```cpp
void PageRtData::valuesReceived(MC_VALUES values, unsigned int mask)
{
    (void)mask;
    ui->rtText->setValues(values);

    appendDoubleAndTrunc(&mTempMosVec, values.temp_mos, maxS);
    appendDoubleAndTrunc(&mCurrInVec, values.current_in, maxS);
    appendDoubleAndTrunc(&mCurrMotorVec, values.current_motor, maxS);
    appendDoubleAndTrunc(&mDutyVec, values.duty_now, maxS);
    appendDoubleAndTrunc(&mRpmVec, values.rpm, maxS);

    mUpdateValPlot = true;
}
```

这里分两步：

1. `ui->rtText->setValues(values)` 更新文本表格。
2. 把各个字段追加到曲线数组里，例如温度、电流、duty、RPM。

真正绘图不在 `valuesReceived()` 里立刻做，而是在 `PageRtData::timerSlot()` 里检查：

```cpp
if (mUpdateValPlot) {
    ui->currentPlot->graph(...)->setData(...);
    ui->tempPlot->graph(...)->setData(...);
    ui->rpmPlot->graph(...)->setData(...);
    ui->focPlot->graph(...)->setData(...);
    ui->currentPlot->replotWhenVisible();
    ...
    mUpdateValPlot = false;
}
```

这样做的好处是：数据接收和绘图刷新解耦，避免每收到一次数据就立刻重绘导致界面卡顿。

### Sampled Data 的信号链

`Sampled Data` 页面更像示波器，接收的是采样字节流，不是普通实时值。

关键连接在 `pages/pagesampleddata.cpp`：

```cpp
connect(mVesc->commands(), SIGNAL(samplesReceived(QByteArray)),
        this, SLOT(samplesReceived(QByteArray)));
```

流程是：

```text
PageSampledData 请求采样
    -> Commands::samplePrint(...)
    -> 控制器返回采样数据
    -> Commands::processPacket()
    -> emit samplesReceived(QByteArray)
    -> PageSampledData::samplesReceived(QByteArray)
    -> 解析并绘图
```

`Realtime Data` 是连续状态监控，`Sampled Data` 是一段波形采样，两者用途不同。

## 连接、控制、数据显示三条链路汇总

### 连接链路

```text
用户点击 Connection 页面按钮
    -> PageConnection::on_xxxConnectButton_clicked()
    -> VescInterface::connectSerial/connectTcp/connectUdp/connectBle/connectCANbus
    -> Qt 底层 socket/serial/ble/can 对象打开
    -> 连接状态由 VescInterface 保存
    -> PageConnection::timerSlot() 周期刷新状态标签
```

### 发送控制命令链路

```text
用户点击 Current/Duty/Speed/Brake 按钮
    -> MainWindow::on_xxxButton_clicked()
    -> mVesc->commands()->setCurrent/setDutyCycle/setRpm/...
    -> Commands 写入 COMM_xxx 命令 ID 和参数
    -> Commands::emitData()
    -> emit Commands::dataToSend(QByteArray&)
    -> VescInterface::cmdDataToSend(QByteArray&)
    -> Packet 封包
    -> VescInterface::packetDataToSend(QByteArray&)
    -> 串口/TCP/UDP/BLE/CAN 发出
```

### 接收实时数据显示链路

```text
用户勾选 Realtime Data
    -> mPollRtTimer 定时触发
    -> Commands::getValues()
    -> 控制器返回 COMM_GET_VALUES 数据
    -> Packet::processData()
    -> VescInterface::packetReceived()
    -> Commands::processPacket()
    -> emit Commands::valuesReceived(MC_VALUES, mask)
    -> MainWindow::valuesReceived() 更新底部显示条
    -> PageRtData::valuesReceived() 更新文本和数据数组
    -> PageRtData::timerSlot() 刷新图表
```

## 信号与槽速查表

| 发出者 | 信号 | 接收者 | 槽/回调 | 作用 |
|---|---|---|---|---|
| `QSerialPort` | `readyRead()` | `VescInterface` | `serialDataAvailable()` | 串口收到字节后交给 `Packet` |
| `Packet` | `dataToSend(QByteArray&)` | `VescInterface` | `packetDataToSend(QByteArray&)` | Packet 封包后由接口写到实际通道 |
| `Packet` | `packetReceived(QByteArray&)` | `VescInterface` | `packetReceived(QByteArray&)` | Packet 解包后交给命令层 |
| `Commands` | `dataToSend(QByteArray&)` | `VescInterface` | `cmdDataToSend(QByteArray&)` | 业务命令准备发送 |
| `Commands` | `valuesReceived(MC_VALUES, uint)` | `MainWindow` | `valuesReceived(MC_VALUES, uint)` | 更新底部 current/duty 显示条 |
| `Commands` | `valuesReceived(MC_VALUES, uint)` | `PageRtData` | `valuesReceived(MC_VALUES, uint)` | 更新实时数据文本和曲线缓存 |
| `Commands` | `samplesReceived(QByteArray)` | `PageSampledData` | `samplesReceived(QByteArray)` | 更新采样数据图 |
| `Commands` | `pingCanRx(QVector<int>, bool)` | `PageConnection` / `MainWindow` | `pingCanRx(...)` | CAN 扫描结果 |
| `VescInterface` | `statusMessage(QString, bool)` | `MainWindow` | `showStatusInfo(QString, bool)` | 状态栏提示 |
| `VescInterface` | `messageDialog(...)` | `MainWindow` | `showMessageDialog(...)` | 弹窗提示 |
| `ConfigParams` | `updated()` | `VescInterface` / 页面 | 多个槽和 lambda | 配置读取或变化后刷新 |

## 读代码建议

建议按这个顺序读：

1. `mainwindow.cpp`
   - 看构造函数里创建 `mVesc` 和全局信号槽。
   - 看底部按钮槽函数。
   - 看 `mPollRtTimer` 和 `valuesReceived()`。

2. `pages/pageconnection.cpp`
   - 看 `setVesc()`。
   - 看 `on_serialConnectButton_clicked()`、`on_tcpConnectButton_clicked()`、`on_bleConnectButton_clicked()`。

3. `vescinterface.cpp`
   - 看构造函数里 `Commands`、`Packet`、串口、TCP、UDP、BLE 的信号槽。
   - 看 `connectSerial()`。
   - 看 `serialDataAvailable()` 和其他 data available 函数。

4. `commands.cpp`
   - 看 `setCurrent()`、`setDutyCycle()`、`getValues()`。
   - 看 `emitData()`。
   - 看 `processPacket()` 中如何解析返回数据并 emit 信号。

5. `pages/pagertdata.cpp`
   - 看 `setVesc()` 如何订阅 `valuesReceived`。
   - 看 `valuesReceived()` 如何把 `MC_VALUES` 放进图表数组。
   - 看 `timerSlot()` 如何刷新曲线。

## 常见误解

### 页面是不是直接操作串口？

通常不是。页面一般调用：

```cpp
mVesc->commands()->...
```

页面不关心具体通道。通道由 `VescInterface` 管。

### `Commands` 是不是负责真正写串口？

不是。`Commands` 负责编码和解析业务协议。真正写到串口/TCP/UDP/BLE 的是 `VescInterface`，封包由 `Packet` 完成。

### 实时数据页是不是主动收数据？

它订阅 `Commands::valuesReceived`，但请求实时数据的定时器在 `MainWindow` 里。也就是说，勾选右侧工具栏的 `Realtime Data` 后，主窗口负责定时发 `getValues()`；数据回来后，实时数据页负责显示。

### 为什么一个信号能更新多个地方？

Qt 信号可以连接多个槽。`Commands::valuesReceived` 同时连接到：

- `MainWindow::valuesReceived()`：更新底部显示条。
- `PageRtData::valuesReceived()`：更新实时数据页。
- `VescInterface` 内部 lambda：用于实时日志等功能。

这就是信号槽在这个项目里的核心价值：数据源只有一个，但多个模块可以各自响应。
