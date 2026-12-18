# 三、Android 客户端

## AND-01 安装 Android Studio 并编译客户端代码

- **前置条件**：从官网下载安装 Android Studio（含项目插件和依赖）；**项目目录必须是英文字符命名**（不含中文）。
- **概念**：
- **Gradle**：构建引擎（本体）。
- **AGP（Android Gradle Plugin）**：给 Gradle 增加安卓打包能力的插件，版本要和 Gradle 本体配对。

### Gradle 自动下载很慢时：手动安装（非必选）

1. 先查项目用的 Gradle 版本：看项目里的 `gradle/wrapper/gradle-wrapper.properties`（`distributionUrl` 一行）。
2. 从官网手动下载对应版本，放到本地固定位置（示例：`C:\gradle\gradle-8.13`）。
3. 在 Android Studio 设置里把 Distribution 从 wrapper 改成 **Local installation**，并填本地 Gradle 路径。

![Gradle 设置页选择 Local installation](assets/as-gradle-local.png)

图示要点：设置路径 Build, Execution, Deployment > Build Tools > Gradle；Distribution 选 Local installation，路径指向本地 Gradle 目录。

![Distribution 下拉框选中 Local installation](assets/as-gradle-distribution.png)

图示要点：下拉框里高亮选中「Local installation」，右侧输入框是本地 Gradle 路径。

- **完成判定**：项目能正常 Sync，不再卡在 Gradle 下载。

## AND-02 添加设备投屏

- **步骤**：设备用 USB 或 Wi-Fi 连接后，在 Android Studio 右上角点「+」，选择设备投屏。

![右上角添加设备投屏入口](assets/as-device-mirror.png)

图示要点：右上角加号和右侧设备管理图标是入口；Running Devices 区域提示连接实体设备后可在镜像设置中激活投屏。

- **没有实体设备时**：在 Device Manager（设备管理）页面添加虚拟设备运行。

![Device Manager 创建虚拟设备入口](assets/as-device-manager.png)

图示要点：左侧加号是创建虚拟设备按钮（Create Virtual Device），右侧边栏图标打开设备管理面板。

## AND-03 选择设备并运行

- **步骤**：连接手机后，顶部下拉框显示当前设备名称；选中设备后点右侧运行，客户端会自动安装到连接的设备上。绿色虫子按钮是 debug 模式运行。

![顶部运行设备选择下拉框](assets/as-running-device.png)

图示要点：下拉框显示当前设备（如 motorola XT2537-4），选中状态高亮。

### 工具栏按钮速查

![Android Studio 工具栏按钮](assets/as-toolbar-buttons.png)

图示要点：从左到右依次是锤子、应用代码、重启 Activity、发光按钮、绿色虫子（debug）、大象（Gradle）、圆形按钮。

| 场景 | 点哪个 |
|---|---|
| 第一次跑项目，编译、构建 | 锤子 |
| 只改函数里面的代码 | 第二个（只应用代码） |
| 改页面 XML、改布局 | 第三个（重启 Activity） |
| App 已经开着，想加 debug 场景调试 | 虫子按钮 |
| 修改 gradle 配置文件、加依赖 | 大象按钮 |

## AND-04 查看组件布局

### 不知道组件命名

让智能体打开组件预览，观察布局结构并调整。

![组件预览与布局结构](assets/as-component-preview.png)

图示要点：左侧组件编辑/预览区、中间应用运行预览、右侧文档，可对照观察布局结构。

### 知道组件命名

在文件目录中找，或双击 Shift 在搜索框中搜索组件名，双击结果即可打开。

![双击 Shift 全局搜索组件](assets/as-search-component.png)

图示要点：左侧是项目文件目录，中间是双击 Shift 唤起的搜索面板，右侧是命中的布局文件预览。

## AND-05 在 Android Studio 里管理仓库和切换分支

如果有 GitLab token，也可以在 Android Studio 里一键管理仓库。

**方法 A：顶部分支下拉菜单。** 点击顶部当前分支名，在菜单里选目标分支；菜单里还有 Update Project、Commit 等操作，以及 Recent / 本地 / 远程分支列表。

![顶部分支下拉菜单](assets/as-branch-menu.png)

图示要点：顶部高亮显示当前分支名（截图为演示），点开是分支操作菜单。

**方法 B：Git 面板右键 Checkout。** 左侧边栏打开 Git 面板，在分支列表里右键目标分支，选 Checkout。

![Git 面板右键 Checkout 切换分支](assets/as-git-checkout.png)

图示要点：左侧 Git 入口、分支列表、右键菜单里的 Checkout 三处为操作点。

- **完成判定**：顶部显示的当前分支已变成目标分支。
