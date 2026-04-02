---
name: nfh-ppt-ys
description: Generate PowerPoint presentations in the official ADBC (Agricultural Development Bank of China / 中国农业发展银行) brand style. Uses gold+white color scheme, wheat motif decorations, and 微软雅黑 font. Triggers: 农发行, ADBC, 农业发展银行, 农发行PPT, 农发行演示.
---

# 农发行品牌风格 PPT 生成器

本 Skill 基于农发行官方 PPT 模板，生成符合品牌规范的演示文稿。**核心工具链复用 pptx skill 的 slideConverter.js 和 PptxGenJS**，但注入农发行专属的配色、字体、品牌素材和布局规则。

## 快速开始

生成流程与 pptx skill 的"从头创建"模式一致：
1. **阅读本文件**了解农发行设计规范
2. **阅读 pptx skill 的 slide-generator.md** 获取 HTML→PPTX 转换的完整技术细节（路径：`skills/pptx/slide-generator.md`）
3. 按照下方模板设计 HTML 幻灯片
4. 用 `slideConverter.js` 转换并用 PptxGenJS 添加动态内容
5. 预览验证

> **重要**：本 Skill 仅定义农发行品牌规范和模板。HTML/CSS 规则、slideConverter API、PptxGenJS 用法等技术细节请查阅 pptx skill 的 [slide-generator.md](../pptx/slide-generator.md)。

---

## 品牌设计规范

### 配色方案

**固定调色板 — 所有农发行 PPT 必须严格使用以下颜色：**

| 角色 | 色值 | 说明 |
|------|------|------|
| **核心金** | `#C6A86F` | 标题文字、装饰线、图标 — 使用频率最高 |
| **深金** | `#AA8241` | 线条、图形填充、正文加粗标题 |
| **辅助深金** | `#A57F40` | 正文标题、信息卡片文字 |
| **暗金** | `#9E8148` | 辅助文字、次要标题 |
| **浅金** | `#CAAF79` | 装饰圆环、轻量图形 |
| **极浅金** | `#EDD7AE` | 装饰色块填充 |
| **主背景** | `#FFFFFF` | 所有页面主背景 |
| **暖米色** | `#FCF8F0` | 内容区域背景块 |
| **正文黑** | `#231815` | 正文文字 |
| **品牌红(主)** | `#C8102E` | 仅在品牌标识中使用，PANTONE 186C |
| **品牌红(辅)** | `#C7000B` | PANTONE 185C |
| **紫蓝色** | `#8590CA` | 图表装饰色（少量使用） |

**PptxGenJS 中使用时去掉 `#` 前缀**：`"C6A86F"`, `"AA8241"` 等。

**图表配色方案**（按优先级排列）：
```javascript
const nfhChartColors = ["C6A86F", "AA8241", "A57F40", "8590CA", "CAAF79", "9E8148"];
```

### 字体方案

| 用途 | 字体 | 大小 | 粗细 | 颜色 |
|------|------|------|------|------|
| 封面主标题 | Microsoft YaHei | 54pt | **Bold** | #C6A86F |
| 章节标题 | Microsoft YaHei | 66pt | **Bold** | #C6A86F |
| 章节编号(PART XX) | Microsoft YaHei | 48pt | Regular | #C6A86F |
| 内容页标题 | Microsoft YaHei | 28pt | **Bold** | #C6A86F |
| 正文标题 | Microsoft YaHei | 14pt | **Bold** | #A57F40 |
| 正文 | Microsoft YaHei | 14pt | Regular | #231815 |
| 副标题/日期 | Microsoft YaHei | 16pt | Regular | #C6A86F |
| 页码 | Microsoft YaHei | 14pt | Regular | #231815 |

> **注意**：在 HTML 中 `font-family` 写为 `'Microsoft YaHei', Arial, sans-serif`。slideConverter 会自动传递字体到 PPTX。如果 Microsoft YaHei 不可用于渲染环境，HTML 会 fallback 到 Arial，但 PPTX 中仍指定 Microsoft YaHei。

### 品牌素材

本 Skill 附带以下品牌素材（`assets/` 目录）：

| 文件 | 说明 | 使用场景 |
|------|------|---------|
| `adbc-logo.png` | ADBC Logo 全称（金色） | 封面左上角 |
| `adbc-logo-small.png` | ADBC Logo（小尺寸） | 内容页右上角 |
| `wheat-solid.png` | 实心金色麦穗图案 | 封面右下角装饰 |
| `wheat-solid-end.png` | 实心金色麦穗（结尾用） | 结尾页右下角 |
| `wheat-outline.png` | 线描金色麦穗 | 轻量装饰 |
| `wheat-strip.png` | 底部麦穗装饰带 | 内容页底部 |
| `gold-bar.png` | 金色渐变横条 | 封面底部分隔 |
| `clover-decor.png` | 四瓣花叶装饰 | 角落装饰 |
| `paper-texture.jpeg` | 暖米色纸张纹理 | 可选背景 |
| `content-bg.jpeg` | 内容页完整背景 | 内容页背景 |

**获取素材路径**：
```javascript
const path = require('path');
const ASSETS = path.join(__dirname, '..', '..', 'skills', 'nfh-ppt-ys', 'assets');
// 或使用绝对路径
const ASSETS = '/Users/houtaiyu/.qoderwork/skills/nfh-ppt-ys/assets';
```

---

## 幻灯片类型与 HTML 模板

农发行 PPT 包含 **5 种标准页面类型**。每种类型的 HTML 模板如下：

### 类型 A：封面页

白色背景 + 左上角 ADBC Logo + 居中偏左标题 + 右下角麦穗装饰 + 底部金色横条。

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
body {
  width: 720pt; height: 405pt; margin: 0; padding: 0;
  background: #ffffff;
  font-family: 'Microsoft YaHei', Arial, sans-serif;
  display: flex; position: relative;
}
.logo { position: absolute; top: 35pt; left: 50pt; }
.title-area { position: absolute; top: 130pt; left: 50pt; width: 470pt; }
.title-area h1 { font-size: 36pt; color: #C6A86F; font-weight: bold; margin: 0 0 25pt 0; }
.subtitle { font-size: 14pt; color: #C6A86F; margin: 0; }
.wheat-decor { position: absolute; right: 0; bottom: 45pt; width: 280pt; }
.gold-bar { position: absolute; bottom: 0; left: 0; width: 100%; height: 40pt; }
</style>
</head>
<body>
  <img class="logo" src="ASSETS/adbc-logo.png" style="width: 170pt; height: auto;">
  <div class="title-area">
    <h1>演示文稿标题</h1>
    <p class="subtitle">汇报部门  2025年X月</p>
  </div>
  <img class="wheat-decor" src="ASSETS/wheat-solid.png">
  <img class="gold-bar" src="ASSETS/gold-bar.png" style="width: 720pt; height: 40pt;">
</body>
</html>
```

### 类型 B：章节分隔页

极简白色背景 + 章节编号 + 章节标题。用于划分 PPT 大章节。

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
body {
  width: 720pt; height: 405pt; margin: 0; padding: 0;
  background: #ffffff;
  font-family: 'Microsoft YaHei', Arial, sans-serif;
  display: flex; flex-direction: column; justify-content: center;
}
.section-num { font-size: 32pt; color: #C6A86F; margin: 0 0 10pt 55pt; text-align: left; }
.section-title { font-size: 44pt; color: #C6A86F; font-weight: bold; margin: 0 0 0 55pt; }
</style>
</head>
<body>
  <p class="section-num">PART 01</p>
  <p class="section-title">章节标题文字</p>
</body>
</html>
```

### 类型 C：标准内容页

白色背景 + 右上角小 Logo + 金色分隔线（标题下方） + 内容区域 + 底部麦穗装饰带 + 右下角页码。

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
body {
  width: 720pt; height: 405pt; margin: 0; padding: 0;
  background: #ffffff;
  font-family: 'Microsoft YaHei', Arial, sans-serif;
  display: flex; flex-direction: column; position: relative;
}
/* 右上角小Logo - 通过PptxGenJS addImage添加 */
/* 标题区 */
.page-title { font-size: 20pt; color: #C6A86F; font-weight: bold; margin: 22pt 0 0 30pt; }
/* 金色分隔线 */
.gold-divider { width: 660pt; height: 1.5pt; background: #C6A86F; margin: 8pt 0 0 30pt; }
/* 内容区 */
.content-area { flex: 1; margin: 12pt 30pt 0 30pt; overflow: hidden; }
/* 底部装饰（通过PptxGenJS addImage添加） */
/* 页码 */
.page-num { position: absolute; bottom: 28pt; right: 35pt; font-size: 10pt; color: #231815; }
</style>
</head>
<body>
  <p class="page-title">内容页标题</p>
  <div class="gold-divider"></div>
  <div class="content-area">
    <!-- 在此放置具体内容 -->
    <p style="font-size: 14pt; color: #231815;">正文内容区域</p>
  </div>
  <p class="page-num">第 X 页</p>
</body>
</html>
```

**内容页的品牌素材通过 PptxGenJS 叠加**（避免 HTML 背景图限制）：

```javascript
// 在 convertSlide 之后添加品牌素材
const ASSETS = '/Users/houtaiyu/.qoderwork/skills/nfh-ppt-ys/assets';

// 右上角小Logo
slide.addImage({ path: `${ASSETS}/adbc-logo-small.png`, x: 8.2, y: 0.2, w: 1.5, h: 0.16 });

// 底部麦穗装饰带
slide.addImage({ path: `${ASSETS}/wheat-strip.png`, x: 0, y: 5.15, w: 10, h: 0.47 });
```

### 类型 D：暖色内容页（带背景块）

与类型 C 相同，但内容区域使用 `#FCF8F0` 暖米色背景块，适合信息密度较高的页面。

```html
<!-- 在类型C的 .content-area 内添加暖色容器 -->
<div style="background: #FCF8F0; border: 1pt solid #CAAF79; border-radius: 6pt; padding: 15pt;">
  <p style="font-size: 14pt; color: #231815;">内容区域</p>
</div>
```

### 类型 E：结尾页

白色背景 + 右下角大面积麦穗装饰 + 致谢/结束语。

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
body {
  width: 720pt; height: 405pt; margin: 0; padding: 0;
  background: #ffffff;
  font-family: 'Microsoft YaHei', Arial, sans-serif;
  display: flex; flex-direction: column; justify-content: center;
  position: relative;
}
.end-title { font-size: 36pt; color: #C6A86F; font-weight: bold; margin: 0 0 15pt 70pt; }
.end-subtitle { font-size: 16pt; color: #9E8148; margin: 0 0 0 70pt; }
/* 麦穗通过PptxGenJS添加 */
</style>
</head>
<body>
  <p class="end-title">感谢聆听</p>
  <p class="end-subtitle">THANK YOU</p>
</body>
</html>
```

```javascript
// 结尾页麦穗
slide.addImage({ path: `${ASSETS}/wheat-solid-end.png`, x: 6.5, y: 2, w: 3.5, h: 2.7 });
```

---

## 完整生成脚本模板

```javascript
const pptxgen = require('pptxgenjs');
const convertSlide = require('PPTX_SKILL_PATH/scripts/slideConverter');
const path = require('path');

const ASSETS = '/Users/houtaiyu/.qoderwork/skills/nfh-ppt-ys/assets';
const PPTX_SKILL = '/Users/houtaiyu/.qoderwork/skills/pptx';

async function buildNfhPresentation(slidesDir, outputFile) {
    const pptx = new pptxgen();
    pptx.layout = 'LAYOUT_16x9';
    pptx.author = '中国农业发展银行';
    pptx.title = 'PPT标题';

    // --- Slide 1: 封面 (类型A) ---
    const { slide: s1 } = await convertSlide(path.join(slidesDir, 'slide_cover.html'), pptx);

    // --- Slide 2: 章节页 (类型B) ---
    const { slide: s2 } = await convertSlide(path.join(slidesDir, 'slide_section.html'), pptx);

    // --- Slide 3+: 内容页 (类型C) ---
    const { slide: s3, placeholders } = await convertSlide(path.join(slidesDir, 'slide_content.html'), pptx);
    // 添加品牌装饰
    addNfhBranding(s3);
    // 如有图表，使用 placeholder
    if (placeholders.length > 0) {
        s3.addChart(pptx.charts.BAR, chartData, {
            ...placeholders[0],
            chartColors: ["C6A86F", "AA8241", "A57F40", "8590CA"]
        });
    }

    // --- 结尾页 (类型E) ---
    const { slide: sEnd } = await convertSlide(path.join(slidesDir, 'slide_end.html'), pptx);
    sEnd.addImage({ path: `${ASSETS}/wheat-solid-end.png`, x: 6.5, y: 2, w: 3.5, h: 2.7 });

    await pptx.writeFile({ fileName: outputFile });
}

function addNfhBranding(slide) {
    slide.addImage({ path: `${ASSETS}/adbc-logo-small.png`, x: 8.2, y: 0.2, w: 1.5, h: 0.16 });
    slide.addImage({ path: `${ASSETS}/wheat-strip.png`, x: 0, y: 5.15, w: 10, h: 0.47 });
}

buildNfhPresentation('./slides', './output.pptx').catch(console.error);
```

---

## 设计规则清单

生成农发行 PPT 时请严格遵守以下规则：

1. **配色**：仅使用上方配色表中的颜色，不得引入其他色调
2. **字体**：统一使用 `Microsoft YaHei`，不得使用 Segoe UI、SF Pro 等
3. **标题**：所有标题文字为金色 `#C6A86F`，粗体
4. **正文**：使用 `#231815` 近黑色，14pt，行距 28.6pt
5. **金色分隔线**：内容页标题下方必须有 `#C6A86F` 的 1.5pt 水平线
6. **Logo**：封面左上角放大 Logo，内容页右上角放小 Logo
7. **底部装饰**：内容页底部必须有麦穗装饰带（`wheat-strip.png`）
8. **背景**：主背景始终为白色 `#FFFFFF`，内容区可用 `#FCF8F0` 暖米色块
9. **图表**：图表配色必须使用农发行金色系（`C6A86F, AA8241, A57F40...`）
10. **数据容器**：使用 `#FCF8F0` 背景 + `#CAAF79` 边框的圆角矩形包裹数据区
11. **留白**：保持页面边距至少 30pt，底部为装饰带预留 40pt 空间
12. **HTML 限制**：遵守 pptx skill 的 slide-generator.md 中所有 HTML/CSS 规则（不用CSS渐变、文本元素不加border/background等）

---

## 内容布局指南

### 项目看板页（常用布局）

适合展示项目人员、工作量、周期等数据：

```
+-------------------------------------------+
| 页面标题                    [ADBC Logo小]  |
| ─────────────────── 金色分隔线             |
|                                           |
|  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ |
|  │行方人数│ │厂商人数│ │研发工量│ │项目周期│ |
|  │  XX人  │ │  XX人  │ │ XX人月 │ │ XX个月 │ |
|  └───────┘ └───────┘ └───────┘ └───────┘ |
|                                           |
|  ┌─────────────────────────────────────┐  |
|  │ 详细数据表格 / 图表区域（暖米色背景）│  |
|  └─────────────────────────────────────┘  |
|                                           |
| 🌾🌾🌾🌾🌾🌾🌾🌾 底部麦穗装饰带 🌾🌾🌾🌾 |
+-------------------------------------------+
```

### KPI数据卡片

用金色系色块展示关键数据：

```html
<!-- 数据卡片容器（放在 .content-area 内） -->
<div style="display: flex; gap: 12pt;">
  <div style="background: #FCF8F0; border: 1pt solid #CAAF79; border-radius: 6pt; padding: 12pt 15pt; flex: 1; text-align: center;">
    <p style="font-size: 24pt; color: #C6A86F; font-weight: bold; margin: 0;">99.97%</p>
    <p style="font-size: 10pt; color: #9E8148; margin: 5pt 0 0 0;">系统可用率</p>
  </div>
  <!-- 更多卡片... -->
</div>
```

### 架构图/流程图

推荐使用 ImageGen 生成金色调的架构图或流程图，然后在 HTML 中以 `<img>` 引用。ImageGen prompt 要点：
- 风格关键词：`professional, flat design, golden color scheme (#C6A86F, #AA8241), white background, clean lines`
- 避免使用红色或蓝色为主色
- 保持与农发行金色调一致

---

## 依赖

本 Skill 复用 pptx skill 的所有脚本和依赖：
- `slideConverter.js` — HTML 转 PPTX 核心引擎
- `pptxgenjs` — PowerPoint 生成库
- `playwright` — HTML 渲染
- `sharp` — SVG/图标栅格化

确保 pptx skill 已安装且依赖可用。运行脚本时设置 `NODE_PATH`：
```bash
NODE_PATH=/Users/houtaiyu/.qoderwork/skills/pptx/node_modules node your_script.js
```
