# 通知炸了 (SandClear)

清除通知的时候，让它们碎掉。

点击通知栏的「全部清除」，通知卡片会按自身圆角轮廓碎成玻璃碎片，
带旋转与重力翻滚向外飞散、下落淡出，约 480ms 结束。

## 效果预览

<p align="center">
  <img src="screenshots/preview.jpg" width="300" alt="清除全部通知时的玻璃碎裂效果">
</p>

## 功能

- 清除全部通知时播放玻璃破碎特效，碎片贴合通知卡片圆角轮廓
- 碎块带旋转、重力加速与淡出，飞散方向随卡片位置分布
- 可选震感反馈
- 设置页提供开关与参数调节
- 可一键重启 SystemUI 使改动立即生效

## Hook 点

作用域：`com.android.systemui`

- `NotificationStackScrollLayoutController#clearAllNotifications$1`
- `NotificationStackScrollLayout#setClearAllInProgress(boolean)`
- `NotificationStackScrollLayout#clearNotifications(int, boolean)`

## 使用要求

- Android 17 / MagicOS 11 的 SystemUI 通知栈结构
- LSPosed，作用域勾选「系统界面」
- 需重启 SystemUI 或在系统界面作用域生效后生效

## 兼容性说明

本模块针对 Android 17 / MagicOS 11 的 SystemUI 通知栈实现。
其它 ROM 或系统版本上 hook 点可能不存在，此时模块会自动降级为
不播放特效并写入 Xposed 日志，不会导致 SystemUI 崩溃。
仅 SystemUI 作用域，不修改通知数据、不接管通知生命周期。
