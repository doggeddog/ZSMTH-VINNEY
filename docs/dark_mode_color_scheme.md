# 暗色模式配色方案文档

本文档详细说明了应用程序在暗色模式（夜间模式）下使用的配色方案。该方案基于 `app/src/main/res/values-night/colors.xml` 和 `app/src/main/res/values/colors.xml` 中的资源定义。

## 概述

应用程序使用 Android 的资源限定符系统 (`values-night`) 来处理暗色模式。核心调色板（主色、强调色）基本保持一致，而背景和文本颜色则针对低光环境进行了反转或调整。

## 配色方案对比

下表对比了默认（亮色）模式和夜间模式之间的颜色值。

| 颜色名称 | 描述 | 默认（亮色）值 | 夜间模式值 |
| :--- | :--- | :--- | :--- |
| **核心主题颜色** | | | |
| `colorPrimary` | 应用栏 / 品牌色 | `#607D8B` (蓝灰色) | `#607D8B` (相同) |
| `colorPrimaryDark` | 状态栏 | `#455A64` | `#455A64` (相同) |
| `colorPrimaryLight` | 浅色变体 | `#CFD8DC` | `#CFD8DC` (相同) |
| `colorAccent` | UI 控件 / 强调色 | `#FF4081` (粉色) | `#FF4081` (相同) |
| **文本颜色** | | | |
| `colorPrimaryText` | 主要文本 | `#212121` | `#212121` |
| `colorSecondaryText` | 次要文本 | `#727272` | `#727272` |
| `status_text_night` | 状态/正文文本 | `#000000` (黑色) | `#ABC2DA` (浅蓝灰) |
| `blue_text_night` | 链接/高亮 | `#0099FF` | `#0077CC` |
| `simple_text_color` | 简单文本 | `#FF52991F` | `#FF52991F` |
| **背景与表面** | | | |
| `body_background_night` | 主要内容背景 | `#FFFFFF` (白色) | `#000000` (黑色) |
| `nav_background` | 侧边导航栏背景 | `#ffffff` | `#232529` (深灰) |
| `popupwindow_background`| 弹窗背景 | `#b3dcbc` | `#607D8B` |
| `progress_dialog_background` | 对话框背景 | `#FFFFFF` | `#FFFFFF` |
| **列表 / Recycler View** | | | |
| `recycler_view_item_normal` | 列表项背景 | `#FFFFFF` | `#000000` |
| `recycler_view_item_pressed` | 列表项按下状态 | `#cee4d3` | `#3e6342` (深绿) |
| `recycler_view_seperator` | 分区/类别分隔符 | `#c6d4d4` | `#3a3b3e` |
| `recycler_view_divider` | 列表项分割线 | `#c6d4d4` | `#3a3b3e` |
| `recycler_view_item_sticky` | 粘性头部 | `#c6d4d4` | `#273864` |
| `recycler_view_item_new` | 新条目高亮 | `#bbadca` | `#6600cc` |
| **导航与按钮** | | | |
| `nav.item.background.default` | 导航项默认 | `#ffffff` | `#232529` |
| `nav.item.background.active` | 导航项激活 | `#cee4d3` | `#3e6342` |
| `navigation_button_background` | 导航按钮 | `#c6d4d4` | `#3a3b3e` |
| `navigation_button_background_pressed` | 导航按钮按下 | `#bebbbb` | `#878686` |
| `mail_folder_button_background` | 邮件文件夹按钮 | `#c6d4d4` | `#3a3b3e` |
| **其他** | | | |
| `post_title_background` | 帖子标题背景 | `#c6d4d4` | `#3a3b3e` |
| `black_overlay` | 遮罩层 | `#66000000` | `#66000000` |
| `avatar_border_color` | 头像边框 | `#FFFFFF` | `#FFFFFF` |

## 主题实现

夜间模式主题在 `app/src/main/res/values-night/styles.xml` 中定义为 `AppTheme`。

- **父主题**: `Theme.AppCompat.Light.DarkActionBar` (注意：虽然继承自 Light，但手动覆盖了颜色)。
- **窗口背景**: `@color/black_background` (`#000000`)。
- **状态栏**: 使用 `colorPrimary` (`#607D8B`)。
- **对话框**: `MyDialogStyle` 将 `android:windowBackground` 设置为 `@color/nav_background` (`#232529`)。

## 关键观察

1.  **高对比度**: 暗色模式使用纯黑 (`#000000`) 作为正文和列表项的背景，与浅色文本颜色（如 `#ABC2DA`）形成对比。
2.  **深灰色点缀**: 次要背景（导航、分隔符、按钮）使用深灰色调，如 `#232529` 和 `#3a3b3e`。
3.  **绿色选中态**: 选中状态（`pressed`, `active`）通常偏向绿色调 (`#3e6342`)，这与亮色模式的 `#cee4d3` 类似。
4.  **遗留颜色**: 一些颜色如 `colorPrimaryText` (`#212121`) 虽然已定义，但在实际布局或代码中可能会被 `status_text_night` 等特定样式覆盖，因为 `#212121` 对于暗色模式文本来说太暗了。
