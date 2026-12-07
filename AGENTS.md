# cga源码（C++ 技术层）

## 开发规则

- cga源码使用 GitHub Actions 的 Windows 运行器编译和打包，本机无需配置编译环境或执行构建脚本。
- 将已确认的模块职责和接口入口记入所属项目或模块的索引。调用链路和可复用的排查结论写入对应说明文档，在索引中附上链接。

## 目录索引

- path: `.github/workflows/msbuild.yml`
  desc: GitHub Actions 云端编译 Win10 x86 发布包的配置，后续主要维护这份配置
  doc: `READMECN.md`

- path: `.github/workflows/msbuild_win7.yml`
  desc: GitHub Actions 云端编译和打包 Win7 x86 发行版的入口，后续不再维护
  doc: `READMECN.md`

- path: `CGAssistant/`
  desc: Qt 桌面助手的界面和程序入口，生成 cga 项目随脚本分发的 `CGAssistant.exe`
  doc:

- path: `CGANode/`
  desc: 供 cga 的 JavaScript 脚本调用的 Node.js 原生扩展 `node_cga.node`
  doc:

- path: `CGALib/`
  desc: 桌面助手和 Node.js 扩展共用的 C++ 游戏接口库
  doc:

- path: `cgahook/`
  desc: 对接游戏客户端的底层模块，生成 `CGAHook.dll`
  doc:
