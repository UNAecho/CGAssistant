# cga源码（C++ 技术层）

## 开发规则

- 将已确认的模块职责和接口入口记入所属项目或模块的索引。调用链路和可复用的排查结论写入对应说明文档，在索引中附上链接。

## 目录索引

Windows 编译环境、构建步骤和产物位置见[中文项目说明](READMECN.md)。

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
