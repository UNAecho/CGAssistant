# CGAssistant

![](img/logo.png)

[ENGLISH README](README.md)

CGAssistant 是一个免费开源的用于游戏“CrossGate”的自动化程序。

## 特别声明

本项目仅供学习交流，禁止用于商业用途。

本项目内的所有资源文件和程序，禁止在 GitHub 以外的任何地方进行转载或发布。

使用者必须自己对使用后果负责，包括但不限于由项目中的任何程序问题导致的任何游戏账号及虚拟资产损失或损害。

本项目遵循 MIT 协议，如果本特别声明与 MIT 协议有冲突之处，以本特别声明为准。

您使用或者复制了该项目中的任何代码或程序，则视为已接受此声明，请仔细阅读。

您在本声明未发出之时点使用或者复制了本仓库且本人制作的任何代码或项目且此时还在使用，则视为已接受此声明，请仔细阅读。

## 链接

[源码](https://github.com/hzqst/CGAssistant)

[脚本](https://github.com/hzqst/CGAssistantJS)

[下载](https://github.com/hzqst/CGAssistant/releases)

[使用攻略](https://github.com/hzqst/CGAssistant/wiki)

## 使用 GitHub Actions 云端编译

本项目在 GitHub 托管的 Windows 运行器上编译和打包 x86 发行版，本机无需安装 Visual Studio、Qt 或 Node.js 来编译源码。[Win10 工作流](.github/workflows/msbuild.yml) · [Win7 工作流](.github/workflows/msbuild_win7.yml)

面向 Windows 10 和 Windows 11 的 x86 发布包在 `UNAecho/CGAssistant` 仓库构建。工作流使用 `windows-2022` 镜像和 Visual Studio 2022 的 MSBuild。Windows SDK 版本统一在工作流顶部的 `WINDOWS_SDK_VERSION` 中设置。此前 CGAHook 使用 SDK `10.0.26100.0` 时，`winnt.h` 与项目的 `MINT.h` 重复定义了结构体（`C2011`）。[运行器软件清单](https://github.com/actions/runner-images/blob/main/images/windows/Windows2022-Readme.md)

若 `Build boost` 日志中第一个被跳过的 `.obj` 提示缺少 `msvc-setup.nup`，先核对工具集版本。VS 2022 在 Boost 命令中对应 `msvc-14.3`，在 MSBuild 命令中对应 `v143`。

若 `Build node-gyp` 在 `undici` 中报 `reading 'bind'`，可在 `Install node-gyp` 日志的 `EBADENGINE` 警告中对照 `required` 和 `current`，确认 node-gyp 是否支持当前 Node.js 版本。

向 `UNAecho/CGAssistant` 推送以 `v` 开头的版本标签（如 `v1.2.3`）即可触发构建。在仓库的 **Actions** 页面查看日志，构建成功后从 **Releases** 页面下载该标签对应的 ZIP 包。

### 在 Windows 10/11 上运行发布包

将 ZIP 解压到新目录。助手是 32 位程序，64 位 Windows 也需要 **x86** 版 VC++ v14 运行库。若已安装的 x86 运行库与构建工具版本相同或更新，可直接启动 `CGAssistant.exe`。缺少运行库或版本过旧时，先运行 ZIP 根目录的 `vc_redist.x86.exe` 安装或更新一次。[微软 VC++ 版本兼容性说明](https://learn.microsoft.com/zh-cn/cpp/porting/binary-compat-2015-2017?view=msvc-170)

构建从本次 Visual Studio 工具集取得 x86 安装程序，Windows 10/11 提供 `ucrtbase.dll`。若直接覆盖旧目录，旧文件可能留在 EXE 旁边，请移走 `msvcp140.dll`、`msvcp140_1.dll`、`msvcp140_2.dll` 和 `vcruntime140.dll`。游戏登录器 `POLCN_Launcher.exe` 单独依赖 VC++ 7.1，随包的 7.1 DLL 需要保留。

若点击“获取子账号列表”后游戏仍在、助手闪退，可查看助手运行目录的 `minidump.mdmp`。本次使用 MSVC 14.44 构建的助手加载了旧版 `msvcp140.dll` 14.0.24215.1，在 `_Mtx_lock` 中读取空指针（`0xC0000005`）。移走上述旧 DLL 后，助手加载系统的 x86 运行库 14.51，同一操作恢复正常。

<details>
<summary>原有本地编译说明（仅供查阅）</summary>

### 编译前置需求

1. [Visual Studio 2019, 和 vc142 工具集, 和 Windows SDK](https://visualstudio.microsoft.com/)

2. [QT 5.12 for msvc2017, 32位版本 (x86), 以及 QtCreator](https://www.qt.io/download)

3. [NodeJS v20.11.1 LTS (32位)](https://nodejs.org/)

4. [node-gyp](https://www.npmjs.com/package/node-gyp)

### 本地编译步骤

假设你已经成功安装了所有的前置需求

1. 把`Qt5.**\Tools\QtCreator\bin\`, `Qt5.*\5.**\msvc20**\bin\` and `Qt5.**\Tools\QtCreator\bin\jom` (如果该目录存在的话) 添加到你的系统环境变量 "PATH" 中，就如下图所示的那样。如果不知道如何添加环境变量请自行上网搜索解决方法。

![](img/1.png)

2. 运行 `init-dep.bat`, 等待所有子模块和依赖项目下载完成。 (这一步可能需要花费几分钟时间, 具体取决于你的网速，如果速度很慢或者下载出错请自行尝试科学上网)

3. 运行 `build-boost.bat`, 等待boost的所有静态库编译完成。 (这一步可能需要花费数十分钟时间，具体取决于你的CPU性能)

4. 运行 `build-CGAHook.bat`, 等待 `CGAHook.dll` 生成成功后会自动复制到 `build` 目录下。

5. 运行 `build-qhttp.bat`, 等待 `qhttp.dll` 生成成功后会自动复制到 `build` 目录下。

6. 运行 `build-CGAssiatant.bat`, 等待 `CGAssistant.exe` 生成成功后会自动复制到 `build` 目录下。

7. 运行 `build-nodegyp.bat`, 等待 `node_cga.node` 生成成功后会自动复制到 `build/Release` 目录下。

8. 运行 `windeploy.bat`

如果没有错误发生，那么所有编译好的二进制文件应该都会在 "build" 目录下。

</details>
