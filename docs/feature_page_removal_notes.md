# 功能与页面裁剪维护记录

这份文档记录本项目在“删除、隐藏或临时关闭功能页面”时改过哪些文件，以及这些改动为什么必要。它的用途不是解释页面怎么用，而是给以后继续裁剪功能、排查启动闪退、或恢复某个页面时当索引用。

当前策略是“隐藏并断开入口”，不是彻底删除源文件。也就是说，相关页面的 `.cpp/.h/.ui` 文件大多还在项目中，也仍可能参与编译；真正改变的是主窗口不再创建这些页面、不再把它们加入左侧页面列表，同时对相关信号槽做空指针保护。

## 当前保留的页面

左侧页面列表目前只保留这些页面：

| 保留页面 | 说明 | 主要代码位置 |
|---|---|---|
| Welcome & Wizards | 欢迎页和向导入口 | `pages/pagewelcome.*`，由 `mainwindow.cpp` 的 `MainWindow::reloadPages()` 创建 |
| Connection | 连接控制器、串口/CAN 等连接相关操作 | `pages/pageconnection.*` |
| Firmware | 固件相关页面 | `pages/pagefirmware.*` |
| VESC Packages | VESC package 页面 | `pages/pagevescpackage.*` |
| Motor Settings | 电机设置总入口 | `pages/pagemotorsettings.*` |
| Motor Settings 下属页面 | General、BLDC、DC、FOC、GPDrive、PID Controllers、Additional Info、Experiments、Comparison | `pages/pagemotor.*`、`pagebldc.*`、`pagedc.*`、`pagefoc.*`、`pagegpd.*`、`pagecontrollers.*`、`pagemotorinfo.*`、`pageexperiments.*`、`pagemotorcomparison.*` |
| Data Analysis | 数据分析页面 | `pages/pagedataanalysis.*` |
| Realtime Data | 实时数据显示 | `pages/pagertdata.*` |
| Sampled Data | 采样数据显示 | `pages/pagesampleddata.*` |
| Experiment Plot | 实验绘图 | `widgets/experimentplot.*` |

## 本轮主要修改文件

### `mainwindow.cpp`

这是裁剪页面最核心的文件。主窗口负责创建页面、把页面加入 `ui->pageWidget`，并在左侧 `ui->pageList` 中创建对应栏目。

重点修改点：

| 位置 | 修改内容 | 原因 |
|---|---|---|
| `MainWindow::reloadPages()` 开头 | 增加 `mPageNameIdList.clear()`，并把隐藏页面的成员指针重置为 `nullptr` | 重新加载页面时清空旧页面索引，避免隐藏页面遗留旧索引；指针置空后可以判断页面是否存在 |
| `MainWindow::reloadPages()` 中部 | 保留 Welcome、Connection、Firmware、VESC Packages、Motor Settings 及其下属页面、Data Analysis、Realtime Data、Sampled Data、Experiment Plot 的创建和 `addPageItem()` | 这些是当前要保留的可见功能入口 |
| `MainWindow::reloadPages()` 中部到后部 | 用 `#if 0 ... #endif` 暂时关闭 App Settings、自定义配置、IMU Data、BMS Data、Log Analysis、VESC Dev Tools、Terminal、QML Scripting、LispBM Scripting、CAN Tools、Display Tool、Debug Console 等页面注册代码 | 不删除源文件，只是不创建页面、不显示在左侧列表，方便以后恢复 |
| `MainWindow::reloadPages()` 后部 | ESP Programmer 和 SWD Programmer 页面创建代码保持注释状态 | 之前已经要求关闭这两个 programmer 页面 |
| 构造函数中页面隐藏逻辑 | 增加 `setPageHidden(const QString &id, bool hidden)` lambda | 原代码直接用 `mPageNameIdList.value("xxx")`，隐藏页面不再注册后会默认返回 0，可能误操作 Welcome 页 |
| `fwRxChanged` 相关 lambda | 将直接 `ui->pageList->item(...)->setHidden(...)` 改为 `setPageHidden(...)` | 页面不存在时自动跳过，避免空索引或误隐藏 |
| `configurationChanged` lambda | 对被隐藏页面的 `reloadParams()` 加 `if (mPage...)` 判断 | 页面没有创建时不能直接调用成员函数，否则会空指针崩溃 |
| `customConfigLoadDone` lambda | 如果 `app_custom_config_0` 没有注册就直接 `return` | 自定义配置页面已隐藏，不再更新这些页面的标题和可见性 |
| 定时保存设置 `mSettingSyncTimer` | `mPageLisp`、`mPageScripting`、`mPageEspProg` 保存状态前先判断是否存在 | 这些页面被隐藏或关闭后不再保证指针有效 |
| `timerSlotDebugMsg()`、`timerSlot()`、`showStatusInfo()` | Debug Console、Scripting、Lisp 相关调用都加空指针保护 | Debug Console / Scripting / Lisp 页面不再创建，但全局日志和状态逻辑还会运行 |
| Terminal 菜单动作 | `on_actionTerminalPrintFaults_triggered()` 等函数先判断 `mPageTerminal` 是否存在 | Terminal 页面隐藏后，菜单动作不能再尝试跳转到 Terminal 页面 |

一个很重要的点：`ui->pageList` 和 `ui->pageWidget` 的索引必须一一对应。每创建一个页面并 `ui->pageWidget->addWidget(page)`，通常也要紧跟一个 `addPageItem(...)`。如果只加 widget 不加列表项，或者只加列表项不加 widget，点击左侧页面时就可能跳到错误页面。

### `mainwindow.h`

这里保存 `MainWindow` 持有的页面指针。

本轮把被隐藏页面的指针初始化为 `nullptr`，例如：

```cpp
PageDataAnalysis *mPageDataAnalysis = nullptr;
PageDebugPrint *mPageDebugPrint = nullptr;
PageAppSettings *mPageAppSettings = nullptr;
PageTerminal *mPageTerminal = nullptr;
PageScripting *mPageScripting = nullptr;
PageLisp *mPageLisp = nullptr;
PageEspProg *mPageEspProg = nullptr;
```

这样做是为了让 `mainwindow.cpp` 中的保护判断可靠：

```cpp
if (mPageLisp) {
    mPageLisp->saveStateToSettings();
}
```

如果没有初始化，指针可能是随机值，`if (mPageLisp)` 不一定能正确判断。

## 被隐藏但尚未从工程中移除的页面

下面这些页面目前不显示在左侧，也不会由 `MainWindow::reloadPages()` 创建：

| 页面 | 对应源文件 |
|---|---|
| App Settings | `pages/pageappsettings.*` |
| App General | `pages/pageappgeneral.*` |
| PPM | `pages/pageappppm.*` |
| ADC | `pages/pageappadc.*` |
| UART | `pages/pageappuart.*` |
| VESC Remote / Nunchuk | `pages/pageappnunchuk.*` |
| NRF | `pages/pageappnrf.*` |
| PAS | `pages/pageapppas.*` |
| App IMU | `pages/pageappimu.*` |
| Custom Config 0/1/2 | `pages/pagecustomconfig.*` |
| IMU Data | `pages/pageimu.*` |
| BMS Data | `pages/pagebms.*` |
| Log Analysis | `pages/pageloganalysis.*` |
| VESC Dev Tools | `widgets/vtextbrowser.*` 被用来显示说明文本 |
| Terminal | `pages/pageterminal.*` |
| QML Scripting | `pages/pagescripting.*` |
| LispBM Scripting | `pages/pagelisp.*` |
| CAN Tools | `pages/pagecananalyzer.*` |
| Display Tool | `pages/pagedisplaytool.*` |
| Debug Console | `pages/pagedebugprint.*` |
| SWD Programmer | `pages/pageswdprog.*` |
| ESP Programmer | `pages/pageespprog.*` |

这些源文件仍在工程中，所以当前改动属于“隐藏入口”。如果以后要进一步缩小编译体积，再考虑从 `.pro` 文件的 `SOURCES`、`HEADERS`、`FORMS`、`RESOURCES` 里移除对应文件，但那会牵涉更多依赖检查。

## 恢复某个页面时怎么做

以恢复 Terminal 页面为例：

1. 在 `mainwindow.cpp` 的 `MainWindow::reloadPages()` 中找到 Dev Tools 那段 `#if 0`。
2. 把 `mPageTerminal = new PageTerminal(this);` 到 `addPageItem(tr("Terminal"), ...)` 这一小段移出 `#if 0`，或把对应 `#if 0` 拆开。
3. 确认 `mainwindow.h` 里 `PageTerminal *mPageTerminal = nullptr;` 可以保留，这不影响页面恢复。
4. 如果页面需要被程序动态隐藏/显示，需要给它插入 `mPageNameIdList.insert("某个id", ui->pageList->count() - 1);`。
5. 编译并启动测试，确认左侧列表和右侧页面顺序一致。

## 继续删除功能时的检查清单

每次要隐藏或删除一个功能页面，建议按这个顺序查：

1. 查 `mainwindow.cpp` 的 `MainWindow::reloadPages()`：确认页面在哪里创建、在哪里 `addPageItem()`。
2. 查 `mainwindow.h`：确认是否有对应成员指针，隐藏后最好初始化为 `nullptr`。
3. 用 `rg "mPageXxx"` 搜索这个页面指针：所有非创建位置都要判断页面可能为空。
4. 查菜单和工具栏 action：例如 `on_actionTerminal..._triggered()` 这种槽函数可能还会跳转隐藏页面。
5. 查定时器和全局信号：例如 `mSettingSyncTimer`、`timerSlot()`、`configurationChanged` 可能会在页面不存在时仍然运行。
6. 编译：至少运行一次 `make -j8`，确认没有编译错误。
7. 启动测试：重点看程序是否启动闪退、左侧页面点击是否对应正确、连接页和保留数据页是否还能正常使用。

## 最近一次验证结果

最近一次页面调整：

- 将 Data Analysis 页面重新显示出来。
- 修改位置：`mainwindow.cpp` 的 `MainWindow::reloadPages()`，恢复 `PageDataAnalysis` 的创建、`setVesc(mVesc)`、`ui->pageWidget->addWidget(...)` 和 `addPageItem(...)`。
- 文档同步：Data Analysis 已从“隐藏页面”列表移到“当前保留的页面”列表。

最近一次修改后已经运行：

```bash
make -j8
```

编译通过。当前改动只隐藏页面入口和保护相关调用，没有从工程文件中移除源文件。
