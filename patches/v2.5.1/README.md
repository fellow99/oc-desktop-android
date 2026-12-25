# patches/v2.5.1 — oc-desktop-android 上游幂等补丁

基线：opencode **v2.5.1**（tag `v2.5.1` / 提交 `d98c6c183c` / 分支 `Branch_v2.5.1`）。

| 补丁 | 落点 | 作用 | 为什么上游不能直接接受 | v2.5.1 迁移 |
| --- | --- | --- | --- | --- |
| `0001-node-target-ohos` | `packages/cli/vite.node.config.ts` | `OPENCODE_NODE_TARGET` 覆盖 + `ohos` 条件优先 | 上游只支持三平台 + node26 SEA | 原样 |
| `0003-runtime-stubs-ohos` | `packages/core/package.json` + `pty/pty.ohos.ts` / `binary.ohos.ts` | `ohos` 变体打桩（`available=false`） | 上游无 ohos 原生 pty | 原样 |
| `0006-shell-select-ohos` | `packages/core/src/shell/select.ts` | `stat()` 吞 `EACCES` + `OC_SHELL_FALLBACK` | 上游未处理应用域 `EACCES` | 原样 |
| `0010-branding-oc-desktop` | `packages/app/index.html` | `<title>` → `OC Desktop` | 品牌化是发行方决策 | 原样 |
| `0011-android-hardware-back` | `entry.tsx`、`runtime/android/back.ts`、`session/screen.tsx`、`settings/shell.tsx` | 硬件返回键接线（宿主 `evaluateJavascript("window.__ocAndroidBack()")`） | 上游无 Android 宿主返回处理 | **重做**（v2.5.1 设置壳新增 Roles/Secrets 页与主题选择器，锚点更新；语义不变） |
| `0012-pty-inprocess` | `packages/cli/vite.node.config.ts` + `packages/core/package.json` + `pty/pty.android.ts` | `android` 条件优先；`#pty` 走**惰性**加载的 node-pty；`#persistent-pty-binary` 走 in-process | 上游无 android 条件，且 `pty.node.ts` 模块初始化期 require 原生 pty | **重做**（v2.5.1 新增 ripgrep 资产处理与 `#websocket-constructor` 等条件，锚点更新；语义不变） |

## 0012 为什么改成惰性变体（沿用 v2.4.1 结论）

上游 `pty.node.ts` 在**模块初始化期**执行 `createRequire(...)(process.env.OPENCODE_NODE_PTY_PATH ?? "@lydell/node-pty")`：

1. 载荷按 `linux-arm64` 构建，`@lydell/node-pty-linux-arm64/lib/index.js` 在 `process.platform === "win32"`
   分支里 `require('./windowsTerminal')` —— 该文件只存在于 win32 包。在 Windows 构建机上跑
   host 门禁（`smoke-node26.mjs`）会直接在 bundle 导入期崩掉。
2. 设备侧若原生模块缺失或 ABI 不符，同样会让**整个服务端**起不来，而不是"终端不可用"。

`pty.android.ts` 把加载推迟到第一次 `spawn()`，类型与错误面与 `pty.node.ts` 完全一致：
加载失败只影响发起终端的调用方（与 ohos 桩同一条自门控约定）。

## v2.4.1 → v2.5.1 迁移记录（需求 011-version-2.5.1，2026-12-25）

上游漂移 **1214 提交 / 5870 文件**。`git apply --check` 实测：4/6 补丁（0001/0003/0006/0010）
干净通过原文迁移；0011 / 0012 两条锚点漂移，在 v2.5.1 基线上重做（`back.ts` / `pty.android.ts`
为纯平台无关新文件，原样保留；三处/两处锚点按新结构更新）。全链 6/6 重放验证通过。

## 仍未迁移（⬜ 待重做，沿用 v2.4.1 决策 E1-a）

- `0007-workspace-roots-picker`、`0009-workspace-import-actions`（`workspaces/selection` 状态机重构）；
- `0008-git-credentials-settings`（`settings` 状态机重构）。
三者自门控，缺失时完整回退上游行为。
