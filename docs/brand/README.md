# BioClock — 品牌与 Logo 使用规范（Brand & Logo Guidelines）

> 本指南面向开发、产品与设计协作者，提供 BioClock（方向 A：Sundial Drop 日晷药滴）主标识及全平台图标套件的规范用法。

---

## 1. 标识概念（The Logo）

- **核心创意（Idea）**：在饱满柔和的生物药滴负空间中雕刻 12:00 与 4:00 时钟指针（120° 夹角），将“生物制剂护理”与“精准规律节律”融为一体，同时避免注射针头带来的心理焦虑与传统对勾/红十字的行业同质化。
- **版本体系**：
  - **Gradient Edition（数字端主用）**：由生物青（Bio Teal `#2D9596`）过渡至临床蓝（Clinical Blue `#2B6CB0`）与深信蓝（Deep Trust Blue `#1D4D87`），用于桌面/移动端 App 图标、启动页、网站与深浅色 UI。
  - **Flat Master（扁平/单色基准版）**：纯单色 `#2B6CB0`、纯黑 `#000000`、反白 `#FFFFFF`（含光学光晕补偿减细版 `bioclock-symbol-white-reversed.svg`），用于 PDF 报告印章、通知栏单色层、打印与极简界面。
  - **组合形式**：横向组合（`horizontal`）、竖向堆叠（`stacked`）、纯图形标志（`symbol`）、纯字标（`wordmark`）与 16px 小尺寸专用版（`symbol-small`）。

---

## 2. 安全留白（Clear Space）

- 以字标 **小写字母 `o` 的高度**（或纯图形中 **中心时钟指针圆角端直径，约主标志宽度的 1/8**）作为一个单位 **`1x`**。
- 在 Logo 四周始终保留至少 **`1x`** 的净空区域，避免文字、边框、按钮或其他图标侵入该安全区。

---

## 3. 最小使用尺寸（Minimum Size）

| 版本 | 屏幕（Screen） | 印刷（Print） | 说明 |
|---|---|---|---|
| 横向组合（Horizontal） | ≥ 120 px 宽 | ≥ 30 mm 宽 | 低于 120 px 时请切换为纯图形标志 |
| 竖向堆叠（Stacked） | ≥ 80 px 宽 | ≥ 22 mm 宽 | 适用于卡片封面、启动页、分享海报 |
| 纯图形标志（Symbol） | ≥ 16 px（16–24 px 请使用 `-small` 版本） | ≥ 6 mm 宽 | `bioclock-symbol-small*.svg` 加宽了内部时钟通道以确保极小尺寸清晰 |

---

## 4. 品牌色彩（Colour Palette）

### 主色与渐变（Primary & Gradient）
| 名称 | HEX | RGB | CMYK（数字转换参考） | 用途 |
|---|---|---|---|---|
| **Bio Teal（生物青）** | `#2D9596` | `45, 149, 150` | `70 / 1 / 0 / 41` | 渐变起点（左上）、`i` 点滴饰 |
| **Clinical Blue（临床蓝）** | `#2B6CB0` | `43, 108, 176` | `76 / 39 / 0 / 31` | 核心品牌色、扁平主标、浅色 UI 主色（`theme.dart`） |
| **Deep Trust Blue（深信蓝）** | `#1D4D87` | `29, 77, 135` | `79 / 43 / 0 / 47` | 渐变终点（右下）、图标底板暗部 |

> **App 图标底板渐变**：线性渐变 `135°`（`#2F989B` 0% → `#2B6CB0` 54% → `#1B467C` 100%），内部放置光学居中且经过反白光晕减细补偿的纯白日晷药滴（`#FFFFFF`）。

### 深色模式与中性色（Dark UI & Neutrals）
| 名称 | HEX | RGB | CMYK（参考） | 用途 |
|---|---|---|---|---|
| **Bio Aqua（深色端青）** | `#5AC8C8` | `90, 200, 200` | `55 / 0 / 0 / 22` | 深色模式渐变起点 |
| **Mist Sky（柔雾天蓝）** | `#6AA9DE` | `106, 169, 222` | `52 / 24 / 0 / 13` | 深色模式主色（`darkAppTheme.primary`） |
| **Deep Slate Ink（深石板墨）** | `#1A202C` | `26, 32, 44` | `41 / 27 / 0 / 83` | 浅色背景下的 `BioClock` 字标色 |
| **Cloud White（云白）** | `#F0F4F8` | `240, 244, 248` | `3 / 2 / 0 / 3` | 深色背景下的 `BioClock` 字标色 |

*(注：若用于四色胶印或专色印刷，请使用扁平主色文件并配合实物色卡对色；数字渐变在不同印刷介质上色彩表现会有所收敛。)*

### 推荐背景搭配（Approved Backgrounds）
- **浅色/白色背景**：使用渐变彩色版（`*-gradient.svg`）、扁平彩色版（`*-color.svg`）或纯黑版（`*-black.svg`）。
- **深色背景（如 `#0F1419` / `#171E26`）**：使用深色模式专用版（`*-dark.svg` / `bioclock-symbol-dark-ui.svg`）或纯白反白版（`bioclock-symbol-white-reversed.svg` / `*-white.svg`）。
- **品牌色底板 / 照片背景**：在品牌蓝渐变底板上使用反白图标；复杂照片上优先使用圆角图标容器（`bioclock-symbol-app-icon.svg`）。

---

## 5. 字体与字标（Typography）

- **Logo 字标 `BioClock`**：采用纯几何路径定制绘制（全部已转为 `<path>` 轮廓，不依赖系统字体），包含圆弧过冲补偿（+2 单位）、横笔减细（16 vs 18.5 竖笔）、光学字距微调及水滴形 `i` 点。**请勿使用现成字体直接输入替代 Logo 字标。**
- **应用正文字体**：`MiSans`（400 / 500 / 600 / 700 静态字重，已内置于 `assets/fonts/`），回退栈为 `Microsoft YaHei UI`、`PingFang SC`、`Noto Sans CJK SC`、`Segoe UI`。

---

## 6. 禁止事项（Don'ts）

- 请勿拉伸、压扁或斜切变形 Logo。
- 请勿在未经允许的色相（如荧光绿、高饱和警戒红）中重设主标配色。
- 请勿任意旋转日晷药滴或更改 12:00 / 4:00 时钟指针角度。
- 请勿添加额外外发光、重投影、描边或浮雕特效。
- 请勿自行拆分、改变横向/竖向组合中图形与 `BioClock` 字标的相对比例和间距。
- 请勿在无容器保护的杂乱背景上直接摆放低对比度版本。

---

## 7. 交付文件结构与交接说明（Handover）

- [`source/`](source/)：矢量母版（扁平版 + 渐变版 + 深色 UI 版 + 小尺寸版 + 光学反白版 + 自适应图标图层）。
- [`digital/`](digital/)：数字端多格式交付包（`color` / `gradient` / `dark` / `black` / `white` / `mono` / `square` / `app-icon` SVG 及 512–1200 px PNG）。
- [`web/`](web/)：`favicon.ico`、`favicon.svg`、`favicon-{16,32,48}.png`、`apple-touch-icon.png`、`icon-{192,512}.png`、`maskable-512.png`、`site.webmanifest`、`head-snippet.html`。
- [`presentation/`](presentation/)：品牌展示板（`bioclock-brand-board.html` 与 `slides/*.png`）。
- **已同步替换的项目应用图标**：
  - `assets/images/{icon.png, splash-icon.png, favicon.png, android-icon-background.png, android-icon-foreground.png, android-icon-monochrome.png}`
  - `android/app/src/main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher*.png`、`mipmap-anydpi-v26/ic_launcher.xml`、`raw/keep.xml`
  - `ios/Runner/Assets.xcassets/AppIcon.appiconset/*.png`（全部 18 个尺寸）
  - `windows/runner/resources/app_icon.ico`（16–256 px 多尺寸图标）
- **待用户核验事项**：正式上线应用商店或注册品牌前，建议在相关商标数据库及反向以图搜图工具中进行商标检索核查。
