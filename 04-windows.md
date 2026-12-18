# 四、Windows 客户端

> 第一次用 Visual Studio 打开 C++ 项目，请先看 [06-vs-cpp.md](06-vs-cpp.md)（安装→导入→编译→运行全流程）。本章是日常运行、调试和格式避坑。

## WIN-01 下载 Visual Studio

- **建议下载：VS2022 Community**，插件兼容最好，对老 .NET Framework、老 C++ 项目友好。官网自行下载，文档不提供下载地址。
- **注意：不是 Visual Studio Code，是 Visual Studio**，不是一个东西。带 Code 的是写网页的轻量编辑器，不带 Code 的是编 C++ 客户端的重型 IDE。

## WIN-02 选择编译语言（工作负载）

- 需要根据现有项目所用的语言选（不确定问研发）。
- 大部分程序用 C++；.NET 对 UI 界面友好。

![Visual Studio Installer 工作负载选择](assets/vs-installer-workloads.png)

图示要点：Workloads 页勾选「Desktop development with C++」，右侧是该工作负载包含的组件清单和总占用空间。

## WIN-03 运行项目

### 运行模式

- 先检查当前运行模式是 **Release**（正式构建）还是 **Debug**（开发调试），构建时选择 Debug。
- 获得相关代码管理人员的许可后，可在 Debug 模式添加自定义 mock 数据；**必须先沟通是否可以上传到代码库**。
- 完成构建后，需要在正式构建（Release）中再检查一遍。

![Visual Studio 运行模式选择 Debug](assets/vs-debug-mode.png)

图示要点：工具栏高亮处是运行模式下拉，当前选 Debug；旁边显示当前进程和项目名。

### 项目目录

常见项目会把单独的功能界面分目录保存，在顶部下拉框可以切换到对应要修改的文件。

![顶部项目目录下拉切换](assets/vs-project-dropdown.png)

图示要点：红框处是项目下拉框（如 token-hub-ui），点开可切换到要修改的文件/项目。

### 运行按钮

从左到右：开始/暂停、停止、刷新。

![运行控制按钮：开始暂停、停止、刷新](assets/vs-run-buttons.png)

图示要点：工具栏红框内三个按钮依次对应开始/暂停、停止、刷新。

## WIN-04 调试：实时预览界面

- **步骤**：在正在运行的界面上方工具栏里找到「屏幕图标」，点击后可在 VS 客户端里查看当前运行的界面；鼠标移动到实时预览的界面上可查看布局。

![实时预览的屏幕图标位置](assets/vs-live-preview.png)

图示要点：红框标注右侧工具栏的屏幕图标，点击后在 VS 内查看当前运行界面。

## WIN-05 避坑：图标和动画格式

### 先问框架，再定格式

WPF 和 WinForms 不支持 SVG。动手前先问开发：用的是什么框架、支持什么格式的图标。

| 方案 | 原生支持 | 动态换色 | 依赖 | 缩放 |
|---|---|---|---|---|
| Path（XAML 几何） | ✅ WPF/WinUI | ✅ Fill 绑定 | 无 | 矢量无损 |
| SVG 文件 + 第三方库 | ❌ WPF/WinForms | 麻烦 | 需要包 | 矢量无损 |
| SVGImageSource（WinUI3） | ✅ | ❌ 不跟随 Foreground | 无 | 矢量无损 |
| PNG 位图 | ✅ | ❌ | 无 | 高清屏模糊 |

### 分框架说明

1. **WinUI3（微软现代推荐）✅ 原生支持 SVGImageSource**
- 限制：只支持静态安全 SVG，不支持动画、JS、复杂滤镜、外部引用。
- 硬伤：`ImageIcon` 不跟随 Foreground 变色，按钮 hover / 选中状态换色麻烦，颜色写死在 svg 里。
2. **WPF ❌ 原生完全不支持 SVG**
- 想直接用 svg 必须引入第三方库：SharpVectors、Svg.NET。
- 代价：增加依赖、打包体积变大、版本兼容坑、Release 模式偶尔渲染异常、部分复杂 svg 渲染错乱。
- 最佳实践：单色图标 → SVG 转 XAML Path；多色再考虑第三方库加载 svg。
3. **WinForms ❌ 原生 PictureBox 不支持 SVG**
- 同样依赖 Svg.NET / DevExpress 等库，低版本 Windows（Win7）兼容性更差。
4. **程序主窗口图标（exe 图标）⚠️ 不能直接用 svg**
- Windows exe 资源、任务栏图标、托盘图标，必须编译成 **.ico**，SVG 不能直接作为程序图标嵌入资源。

### WPF 图标怎么选（默认方案：XAML Path）

1. **单色线条图标（设置、关闭、箭头、菜单）✅ 首选：XAML Path**——矢量、高分屏清晰、支持主题/hover 变色、无依赖。
2. **多色静态图标**：WinUI3 用 SVG；WPF 谨慎用 SVG（要 SharpVectors），不想加依赖就用多套 DPI 的 PNG。
3. **程序托盘 / EXE 图标**：必须 `.ico`。
4. ❌ 不推荐直接全用 PNG：高分屏容易糊，要做多套尺寸。

### WPF 动画怎么选（默认方案：XAML Storyboard）

1. **简单 UI 动效（淡入、位移、旋转、颜色变化）✅ 首选：XAML Storyboard**——原生、零依赖、可配合 Path 一起变色。
2. **设计师产出的复杂矢量动画（加载、成功提示）✅ 首选：Lottie（.json）**——AE 导出矢量动画，需要 NuGet 包（LottieSharp）；缺点是很难动态换色。
3. **实拍 / 视频类画面**：MP4（MediaElement）。
4. ❌ 尽量避开 GIF、序列 PNG：位图、色彩差、容易卡顿、高分糊。
