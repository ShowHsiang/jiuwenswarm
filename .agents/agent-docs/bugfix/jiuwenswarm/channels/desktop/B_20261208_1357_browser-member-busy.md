---
id: B_20261208_1357_browser-member-busy
title: 集群浏览器任务结束后成员页签持续忙碌
type: B
author: ShowHsiang
author_email: xiangxiaoneng@h-partners.com
modules:
  - jiuwenswarm/channels/desktop/electron
  - jiuwenswarm/channels/web/frontend/src/components/DesktopBrowserPane
files:
  - jiuwenswarm/channels/desktop/electron/main.cjs
  - jiuwenswarm/channels/web/frontend/src/components/DesktopBrowserPane/index.tsx
  - jiuwenswarm/channels/web/frontend/tests/browserReopen.test.mjs
  - tests/electron/browser_panels.test.cjs
  - pyproject.toml
  - uv.lock
designs: []
design_note: 用户确认 issue 14233 现场分析后要求同步分支并修复，沿用现有生命周期及面板状态契约，无独立设计。
---

# 集群浏览器任务结束后成员页签持续忙碌

## 现象与因果

[Issue #14233](https://github.com/openJiuwen-ai/jiuwenswarm/issues/14233) 的现场日志确认：
两个成员的 MCP/page 不同，但 SDK reader/batch 工具共用 owner。17:06:03 B 完成并清理后，
17:06:26–29 A 调用 reader 却重新启动 B；17:14:29 A 清理自身，17:15:39 团队结束，
B 的健康 heartbeat 仍持续至 17:36:28。因而该现场首先是活连接泄漏，不只是图标缓存。
这批决策为 LLM 模式，没有 Jev 请求；不归因于模型、验证码或供应商故障。

另外发现两个独立 UI 边界：状态事件只改当前工具栏，未改成员列表中的 busy；
MCP 进程异常退出时，失效租约检查没有定时向页签发布结果。

## 修复与边界

- SDK 在 `create_browser_agent` 使用已有 `tool_owner_id` 隔离每个实例的辅助工具，
  并复用 prepare/cleanup 注册和移除自身工具。契约与回归留在 core 的 S_18 及
  `F_20261208_1357_browser-tool-ownership`，本仓通过依赖 pin 消费该修复。
- DesktopBrowserPane 将状态同步到对应成员列表，过滤其他会话，保持当前选择；
  初始 getState 不覆盖已到达的新事件。
- Electron 复用已有 10 秒端点发布心跳刷新面板快照，经现有租约/PID 检查清理死亡连接。
  正常 DELETE 仍即时更新；任意活租约保留 busy。

不新增计时器或状态管理器；不以 LLM 完成文本强制 busy=false；不关闭其他成员页面，
不重启浏览器、不清 Cookie。当前契约同步到 `docs/zh/desktop-electron-packaging.md` 的双语说明。

## 回归证据

2026-12-08，Windows，develop 合并基线 `b8e2df6f8` 与官方 release `c85a70b77`：

- 两个基线分别运行 `node --test tests/electron/browser_panels.test.cjs tests/electron/browser_display.test.cjs`：各 **10 项通过**。
  新用例运行真实主进程状态函数及既有心跳回调，验证死亡成员转 idle、另有活租约的成员保持 busy。
- 两个基线分别运行前端 `npm run test:browser-reopen`：各 **30 项通过**。
  实际 React 组件覆盖当前/后台成员 idle、会话隔离、选择保持与晚到初始响应。
- SDK 最新 develop 与 release 实际 pin 分别通过 **87 项**定向回归；
  真实工厂/注册/派发/清理链验证 B 先结束或取消、A 继续调用不会重启 B。

未重跑打包 Electron 的外部网站集群全流程；上述测试使用受控 IPC/MCP I/O，不声称已经现场验收。
发布时应验证两个成员并发，先完成者不再被另一成员的工具调用重启，最终所有连接解除且页签停止忙碌。
原始日志仅用于本地分析，不进入提交。
