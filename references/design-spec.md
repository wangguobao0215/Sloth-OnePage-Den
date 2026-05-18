# 深呈 · 技能呈现工坊 — 视觉设计规范

> 版本：1.0.0 | 日期：2026-05-18
> 本规范定义 Sloth-OnePage-Den 输出的单文件 HTML 幻灯片的完整视觉系统。

---

## 一、设计哲学

- **深海蓝主题**：以 `#0f1a2e` 为底色，营造专业、沉稳、有深度的品牌气质
- **零依赖自包含**：所有样式与脚本内联于单一 HTML 文件，不依赖任何外部 CDN
- **全屏沉浸**：每页占据 `100vw × 100vh`，无滚动条，通过翻页切换内容
- **微光层次**： radial-gradient 光晕 + 毛玻璃卡片，创造空间纵深感

---

## 二、CSS 变量系统

```css
:root {
  --bg: #0f1a2e;              /* 主背景 - 深海蓝 */
  --bg-light: #162238;        /* 浅背景 */
  --primary: #1a2a4a;         /* 主色块 */
  --accent: #2d4a7c;          /* 强调色 */
  --highlight: #7ec8e3;       /* 高亮 */
  --text: #e2e8f0;            /* 主文字 */
  --text-dim: #94a3b8;        /* 辅助文字 */
  --card-bg: rgba(255,255,255,0.06);
  --card-border: rgba(126,200,227,0.15);
}
```

### 语义映射

| 语义 | 色值 | 用途 |
|------|------|------|
| 品牌主色 | `#4a80a8` | 标题、统计数字、进度条、图标 |
| 品牌辅色 | `#5A9E8F` | NEW 标签、成功状态 |
| 升级色 | `#C57B3A` | UPDATED / UPGRADED 标签 |
| 私有提示 | `#8E8B6A` | 私有仓库锁标 |
| 纯白 | `#fff` | 大标题、核心文字 |
| 半透明白 70% | `rgba(255,255,255,0.7)` | 正文内容 |
| 半透明白 50% | `rgba(255,255,255,0.5)` | 辅助说明、痛点描述 |
| 半透明白 35% | `rgba(255,255,255,0.35)` | 页码、次要标签 |

---

## 三、全局布局

### 3.1 画布

```css
.slideshow {
  width: 100vw; height: 100vh;
  position: relative;
}
.slide {
  position: absolute; inset: 0;
  display: flex; flex-direction: column;
  justify-content: center; align-items: center;
  padding: 100px 80px 100px;   /* PC 默认 */
  opacity: 0; pointer-events: none;
  transform: translateX(60px);
  transition: opacity 0.4s ease,
              transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}
.slide.active {
  opacity: 1; pointer-events: auto;
  transform: translateX(0); z-index: 10;
}
.slide.prev { transform: translateX(-60px); opacity: 0; }
```

### 3.2 背景层次

每页默认三层背景：

1. **线性渐变基底**：`linear-gradient(160deg, #192536, #1e2e3f, #1a2839, #161f2d)`
2. **左上光晕**：`radial-gradient(ellipse at 20% 30%, rgba(74,136,176,0.07), transparent 50%)`
3. **右下光晕**：`radial-gradient(ellipse at 80% 70%, rgba(90,158,143,0.04), transparent 50%)`

加上两个伪元素大圆光晕（`::before` 右上，`::after` 左下），形成 5 层景深。

### 3.3 顶部栏

```css
.top-bar {
  position: absolute; top: 0; left: 0; right: 0;
  height: 60px;
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 60px; z-index: 20;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  background: linear-gradient(to bottom, rgba(21,30,43,0.6), transparent);
}
```

- 左侧：品牌名 `.brand-top`（圆角胶囊，毛玻璃背景）
- 右侧：页码指示器 `.page-indicator`（当前页高亮 `#4a80a8`）

### 3.4 进度条

```css
.progress-bar {
  position: absolute; bottom: 0; left: 0;
  height: 3px;
  background: linear-gradient(90deg, #4a80a8, #5b9ab8);
  transition: width 0.5s ease; z-index: 20;
}
.progress-bg {
  position: absolute; bottom: 0; left: 0; right: 0;
  height: 3px; background: rgba(255,255,255,0.05); z-index: 19;
}
```

宽度计算：`((currentIndex + 1) / totalSlides) * 100%`

### 3.5 暂停提示

右下角悬浮胶囊，自动播放时显示 pause 图标，暂停时显示 play 图标 + 橙色高亮。

---

## 四、页面类型详细规范

### 4.1 封面页（cover）

| 元素 | 样式 |
|------|------|
| 头像 | `110px` 圆形，`border: 3px solid rgba(74,136,176,0.3)`，阴影 |
| 品牌名 | `14px`，`#4a80a8`，`letter-spacing: 6px` |
| 姓名标题 | `52-56px`，`#fff`，`font-weight: 800`，`letter-spacing: 4-6px` |
| 副标题 | `18px`，`rgba(255,255,255,0.5)`，`letter-spacing: 2px` |
| 统计栏 | 内联 flex，`gap: 50px`，圆角 `16px`，半透明背景 + 边框 |
| 统计数字 | `40px`，`#4a80a8`，`font-weight: 700` |
| Slogan | `24px`，`#4a80a8`，`letter-spacing: 8px` |

### 4.2 个人简介页（profile）

```css
.profile-content { max-width: 1100px; }
.profile-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 30px;
}
.profile-card {
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 14px; padding: 24px 28px;
  backdrop-filter: blur(12px);
}
```

卡片标题：`13px`，大写，`letter-spacing: 2px`，`rgba(255,255,255,0.4)`
卡片内容：`14.5px`，`rgba(255,255,255,0.7)`，`line-height: 1.8`
列表项前缀：5px 圆点，`#4a80a8`

### 4.3 履历时间线（timeline）

```css
.timeline-content { max-width: 1000px; }
.timeline-list { display: flex; flex-direction: column; gap: 16px; }
.timeline-item {
  display: flex; align-items: baseline; gap: 20px;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 12px; padding: 16px 24px;
}
.timeline-company { font-size: 16px; font-weight: 600; color: #fff; min-width: 320px; }
.timeline-role { font-size: 14px; color: rgba(255,255,255,0.6); }
```

### 4.4 项目经验（projects）

```css
.projects-content { max-width: 1100px; }
.projects-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.project-card {
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 14px; padding: 20px 24px;
}
.project-card h3 { font-size: 15px; font-weight: 600; color: #4a80a8; margin-bottom: 10px; }
.project-card p { font-size: 13px; color: rgba(255,255,255,0.6); line-height: 1.7; }
```

### 4.5 价值环（ring）

- 中心圆：`r=76`，`url(#hubGrad)` 径向渐变填充
- 外圈虚线：`r=180`，`stroke-dasharray: 10,6`
- 6 个节点：圆角矩形 `rx=20`，白色背景 92% 透明度
- 6 条辐条：`stroke-dasharray: 5,4`
- 6 个箭头：三角形 marker，顺时针排列

### 4.6 技能单页（skill）

核心布局：左栏固定 `300px` + 右栏自适应 `1fr`，`gap: 56px`。

**左栏结构（从上到下）：**

```
.stage-tag          → 阶段标签，胶囊形状，#4a80a8
skill-title-main    → 技能中文名，44px，#fff
skill-title-code    → 技能代码名，15px，等宽字体，rgba(255,255,255,0.35)
tags-row            → NEW/UPDATED + 版本号标签
audience-block      → 目标用户标签 + 内容
skill-qr            → 二维码图片 + "扫码关注"
```

左栏左侧有一条竖向渐变装饰线：
```css
.skill-left::before {
  content: ''; position: absolute; left: 0; top: 8px; bottom: 0;
  width: 3px; border-radius: 2px;
  background: linear-gradient(to bottom, #4a80a8, rgba(90,158,143,0.4), transparent);
}
```

**右栏结构（从上到下）：**

```
.block-pain          → 痛点描述
.block-features      → 核心能力列表（ul > li）
.block-changelog     → 版本亮点列表（ul > li，› 前缀）
.skill-links         → 观看演示 / 🖼️ 海报 / 📊 PPT / 🔒 私有提示
```

Block 卡片样式：
```css
.block {
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 14px; padding: 18px 22px;
  backdrop-filter: blur(12px);
  box-shadow: 0 4px 24px rgba(0,0,0,0.15);
}
.block-label { font-size: 10px; font-weight: 600; color: rgba(255,255,255,0.4); letter-spacing: 2px; text-transform: uppercase; }
```

Skill 链接按钮：
```css
.skill-links a {
  font-size: 12.5px; color: #4a80a8; text-decoration: none;
  padding: 5px 14px; border: 1px solid rgba(74,136,176,0.3); border-radius: 20px;
  transition: all 0.2s;
}
.skill-links a:hover { background: rgba(74,136,176,0.2); border-color: rgba(74,136,176,0.5); transform: translateY(-1px); }
```

### 4.7 章节分隔页（section）

```css
.section-slide-inner { text-align: center; }
.section-icon-big { font-size: 44px; margin-bottom: 16px; }
.section-title-big { font-size: 38px; font-weight: 800; color: #fff; letter-spacing: 2px; }
.section-sub-big { font-size: 15px; color: rgba(255,255,255,0.45); letter-spacing: 1px; }
.section-skills-preview { margin-top: 36px; display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; }
.preview-card {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 12px; padding: 16px 24px;
  text-align: left; min-width: 220px;
}
```

### 4.8 服务内容页（service）

```css
.service-content { max-width: 900px; }
.service-card-main {
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 18px; padding: 36px 44px;
  backdrop-filter: blur(12px);
}
```

标题 `40px`，副标题 `16px` `rgba(255,255,255,0.45)`，列表项前缀 `›` `#4a80a8`。

### 4.9 结束页（end）

```css
.end-content { text-align: center; }
.end-slogan { font-size: 48px; font-weight: 800; color: #4a80a8; letter-spacing: 12px; }
.end-brand { font-size: 16px; color: rgba(255,255,255,0.4); letter-spacing: 4px; }
.end-contact { font-size: 14px; color: rgba(255,255,255,0.5); line-height: 2; }
```

二维码容器：`140px` 方形，`border-radius: 12px`，`border: 2px solid rgba(255,255,255,0.15)`，下方文字 `13px` 居中。

---

## 五、响应式断点

| 断点 | 规则 |
|------|------|
| `max-width: 1200px` | 技能页左栏缩至 `280px`，标题 `30px`，profile/projects 单列 |
| `max-width: 900px` | 技能页变单栏 `1fr`，slide padding 改为 `100px 30px 80px`，封面标题 `36px`，timeline 纵向排列，service padding 缩小 |

---

## 六、标签系统

| 标签 | 类名 | 样式 |
|------|------|------|
| NEW | `.tag-new` | 渐变绿底 `#5A9E8F`，白字，`border-radius: 4px` |
| UPDATED | `.tag-updated` | 渐变橙底 `#C57B3A`，白字 |
| 版本号 | `.tag-version` | 透明底，绿边框，`#5A9E8F` 字 |
| 升级版本 | `.tag-upgraded` | 同 UPDATED 样式（渐变橙底） |
| 私有提示 | `.private-tag` | 黄棕边框 `#8E8B6A`，黄棕字，圆角胶囊 |

---

## 七、字体栈

```css
font-family: "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
```

等宽字体（技能代码）：
```css
font-family: "SF Mono", Monaco, monospace;
```

---

## 八、动效规范

| 动效 | 参数 |
|------|------|
| 幻灯片切换 | `opacity 0.4s ease` + `transform 0.5s cubic-bezier(0.4,0,0.2,1)` |
| 进度条推进 | `width 0.5s ease` |
| 链接悬停 | `background/border 0.2s` + `translateY(-1px)` |
| 自动翻页间隔 | `8000ms` |
