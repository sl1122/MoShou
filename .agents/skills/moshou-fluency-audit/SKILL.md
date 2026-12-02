---
name: moshou-fluency-audit
description: >-
  墨守（MoShou）专属交互流畅度、动画衔接与 UI 线程零阻塞审计清单。
  每当新增或修改按钮、抽屉、浮层、棋盘过渡动画、桌面坐标读写或收纳回溯逻辑时激活此技能，逐项核查并消除卡顿、不跟手、丢动画和异步竞态。
---

# 墨守流畅度与动画衔接审计指南

在提交任何 UI 或交互改动前，必须按以下六大维度逐项审计代码：

## 1. UI 线程零阻塞检查
- [ ] 是否存在动画 `Completed` 回调、按钮点击事件中直接调用 `TrimMemory()`（`GC.Collect` / `GC.WaitForPendingFinalizers`）？必须改为 `ScheduleTrimMemory()` 延迟至动画结束 `1800ms` 后在后台线程执行。
- [ ] `Desk.Scan()`、`Engine.Capture()`、`Engine.Backup()`、`JsonStore.Save()`、`ApplyDesktopExact()`、`File.Move()` 是否全部在 `ThreadPool` 后台线程执行？
- [ ] 所有后台任务入口是否统一使用 `BeginBusy(...)` / `EndBusy()`（12 秒看门狗自动防死锁），且在异常与早退分支全部配对调用 `EndBusy()`？

## 2. 按压跟手性检查（0ms 瞬时反馈）
- [ ] 主按钮（`InkButton`）、抽屉按钮（`MiniDrawerBtn`）、确认浮层按钮（`MakeConfirmBtn`）是否在 `MouseLeftButtonDown` 瞬间触发按压缩放（`ScaleTransform 1.0 → 0.965 / 60~80ms`）或墨晕反馈，并在 `MouseLeftButtonUp` / `MouseLeave` 弹性回弹至 `1.0`？
- [ ] 所有抽屉、浮层内的可点击控件是否均设置了 `MouseLeftButtonDown => e.Handled = true`，避免外层 `shell` 误捕获触发 `DragMove()` 吞掉点击？

## 3. 抽屉与主棋盘过渡动画衔接检查（防遮挡、防丢帧）
- [ ] 点击抽屉内「仅设为记忆」等不修改桌面的操作，是否做到 **0ms 立即收起抽屉 + 后台静默写盘**，不让用户干等文件 I/O？
- [ ] 关闭抽屉后播放主棋盘动画（`AnimSave` / `AnimRestore` / `AnimRestoreFromFolder`）时，是否等待抽屉淡出完成（`~150ms`）后再起播，避免抽屉半透明遮住棋盘动画前半段？
- [ ] 连续快速点击或撤销时，棋子动画是否先写定目标本地坐标再用 `FillBehavior.Stop` 过渡，杜绝旧 `Completed` 回调回写覆盖？

## 4. 桌面读写与收纳/吐回响应速度检查
- [ ] `WaitDesktopNamesState` / `_wait_desktop_names_state` 轮询间隔是否控制在 `60ms` 以内，做到图标一现身/一消失即刻放行？
- [ ] `ApplyDesktopExact` 写完坐标后的校验等待是否足够克制（`<= 50ms`），且所有跨进程 `SendMessage` 均走 `SendMessageTimeout`（防 Explorer 繁忙挂起）？
- [ ] 「立即应用到桌面」与「归位」两条路径是否保持完全一致的收纳吐回能力与 `snapDt < absDt` 时间戳因果校验？

## 5. 视觉底线回归检查（联动 `02-失败清单.md`）
- [ ] 宣纸/夜墨双主题下文字、边框、朱砂点与动画色值对比度是否清晰（深底用浅线、浅底用深线）？
- [ ] 四角圆角裁切与无边框 `WS_THICKFRAME` 临时切换是否完好（无黑角/白角）？

## 6. 编译与跨平台同步检查
- [ ] Windows `csc.exe /warn:4` 编译 `墨守.exe` 与 `墨守_安装程序.exe` 均 `EXIT=0` 且 **0 警告**。
- [ ] macOS `moshou_mac.py` 通过 `python -m py_compile` 校验，双端语义与交互一致。
