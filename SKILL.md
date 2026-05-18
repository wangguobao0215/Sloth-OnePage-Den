---
name: Sloth-OnePage-Den
version: 1.0.0
description: >-
  Generates professional single-file HTML slide decks (web-based PPT) from structured content.
  Produces dark-themed, self-contained HTML files with mouse/keyboard navigation, auto-play,
  progress bars, and responsive layouts. Use when the user asks to create a presentation,
  make slides, build a web PPT, generate a personal intro deck, skill showcase, or service
  brochure in HTML format.
description_zh: >-
  深呈 · 技能呈现工坊。将结构化内容（个人介绍、技能矩阵、服务方案等）一键生成专业级
  单文件 HTML 网页幻灯片（网页版 PPT）。深色主题、支持鼠标/键盘翻页、自动播放、进度条、
  全响应式布局，双击即用，零依赖。
---

# 深呈 · 技能呈现工坊 (Sloth-OnePage-Den)

> <p align="center"><img src="https://raw.githubusercontent.com/wangguobao0215/sloth-skills-poster/master/assets/qrcode.jpg" width="80" /><br/><sub>扫码关注 <b>树懒老K</b> · 获取更多 AI 技能</sub><br/><i>慢一点，深一度</i></p>
>
> 单文件 HTML 网页幻灯片引擎。将个人介绍、技能全家桶、服务内容等结构化内容，
> 渲染为专业级深色主题网页 PPT，支持鼠标点击/键盘/滚轮翻页，双击即可演示。

## 核心定位

区别于 `Sloth-SlideSmith-Den`（输出原生 .pptx 文件），本 Skill 输出的是**单文件 HTML 网页幻灯片**：
- **零依赖**：一个 `.html` 文件即包含全部 CSS + JS，双击浏览器打开即用
- **零托管成本**：可直接发邮件/微信传文件，或丢到任何静态托管（GitHub Pages / 对象存储）
- **交互体验**：鼠标点击翻页、键盘方向键、滚轮、自动播放、进度条、暂停/继续
- **响应式**：自动适配 PC / 平板 / 手机，padding 和字体随视口缩放

## 支持的页面类型

| 页面类型 | 用途 | 典型内容 |
|----------|------|----------|
| `cover` | 封面页 | 头像、姓名/品牌、头衔、核心数据、Slogan |
| `profile` | 个人简介 | 社会职务、专业领域、教育学历、技能产品 |
| `timeline` | 履历时间线 | 公司名 + 职位，时间轴式排列 |
| `projects` | 项目经验 | 分类卡片，每类列出代表性客户/项目 |
| `ring` | 价值环/飞轮 | 环形 SVG 图，展示技能之间的流转关系 |
| `skill` | 技能单页 | 技能名称、痛点、核心能力、版本亮点、链接 |
| `section` | 章节分隔页 | 大标题 + 副标题 + 技能预览卡片 |
| `service` | 服务内容页 | 服务项目标题、描述、要点列表 |
| `end` | 结束页 | Slogan、品牌名、二维码、联系方式 |

## 输出规格

### 视觉系统（深海蓝）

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

### 字体栈

```css
font-family: "PingFang SC", "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;
```

### 布局约束

| 约束项 | 规格 |
|--------|------|
| 画布 | 100vw × 100vh，全屏幻灯片 |
| 内边距 | 默认 `100px 80px`（PC），`100px 30px`（移动端 ≤900px）|
| 最大内容宽度 | 1100px（个人页）、1280px（技能页） |
| 过渡动画 | `opacity 0.4s ease` + `transform 0.5s cubic-bezier(0.4,0,0.2,1)` |
| 自动翻页间隔 | 8000ms |
| 进度条 | 底部 3px 渐变蓝条，随翻页推进 |

## 执行流程（Agent 视角）

### Step 1: 确认需求

必须明确：
- **内容来源**：用户提供的文本 / Markdown / 已有技能数据 / 对话描述
- **页面结构**：需要哪些页面类型（封面 → 简介 → 履历 → 项目 → 价值环 → 技能页 → 服务 → 结尾）
- **技能数量**：每个技能单页包含 痛点 / 核心能力 / 版本亮点 / 链接
- **受众**：面向客户 / 内部团队 / 公开推广

### Step 2: 内容结构化

将用户提供的内容整理为结构化数据：

```json
{
  "cover": {
    "name": "王国宝",
    "title": "工信部产业实践教授 · 湖南大学产业导师",
    "stats": [
      {"num": "25+", "label": "年咨询经验"},
      {"num": "14", "label": "项AI技能"},
      {"num": "100+", "label": "企业项目"}
    ],
    "slogan": "慢一点，深一度",
    "avatar": "sloth-avatar.jpg"
  },
  "skills": [
    {
      "name": "深构 · 研发协同",
      "code": "HybridDev",
      "stage": "研发管理",
      "audience": "SaaS+AI混合研发团队 | 技术负责人",
      "pain": "SaaS确定性与AI概率性开发并行...",
      "features": ["中枢神经架构编排", "协议锻造所..."],
      "changelog": ["v1.1.1 四子技能协同..."],
      "tags": [{"type": "new", "text": "NEW"}, {"type": "version", "text": "v1.1.1"}],
      "links": {
        "demo": "https://weixin.qq.com/sph/xxx",
        "poster": "https://wangguobao0215.github.io/sloth-skills-poster/hybriddev-eido.html",
        "ppt": "https://wangguobao0215.github.io/sloth-skills-poster/hybriddev-deck.html"
      }
    }
  ],
  "services": [
    {
      "icon": "🎓",
      "title": "AI 赋能培训",
      "desc": "面向企业管理层与业务骨干...",
      "items": ["AI思维与方法论...", "业务场景实战..."]
    }
  ]
}
```

### Step 3: HTML 渲染

使用单文件 HTML 方式输出，CSS 和 JS 全部内联：

1. **HTML 骨架**：`<!DOCTYPE html>` + 内联 `<style>` + 内联 `<script>`
2. **幻灯片系统**：每页一个 `<div class="slide" data-index="N">`
3. **导航交互**：鼠标点击（左35%上一页 / 右35%下一页 / 中间暂停）、键盘 ←→、滚轮
4. **自动播放**：`setInterval(nextSlide, 8000)`，点击暂停/继续
5. **进度条**：`<div class="progress-bar">` 宽度随当前页推进

### Step 4: 质量检查

交付前必须验证：

- [ ] 单文件自包含：无外部 CDN 依赖（除头像/二维码图片外）
- [ ] 图片路径相对化：确保 `assets/qrcode.jpg` 和 `sloth-avatar.jpg` 与 HTML 同级或在正确子目录
- [ ] 页码连续：`data-index="0"` 到 `data-index="N-1"`，无跳号
- [ ] 进度条计算正确：`((index + 1) / totalSlides) * 100%`
- [ ] 技能单页链接格式：有演示则放「观看演示」，有海报/PPT 则放「🖼️ 海报」「📊 PPT」，私有仓库加「🔒 私有仓库」提示
- [ ] 移动端适配：`<meta name="viewport">` 已设置，媒体查询 `@media (max-width: 900px)` 生效
- [ ] 二维码可见：所有 `onerror="this.style.display='none'"` 兜底，确保图片缺失时页面不崩

## 页面级设计规范

### 封面页（cover）

```html
<div class="slide active" data-index="0">
  <div class="top-bar">
    <div class="brand-top">树懒老K · 深X技能全家桶</div>
    <div class="page-indicator"><span class="current">1</span> / N</div>
  </div>
  <div class="cover-content">
    <img src="sloth-avatar.jpg" class="cover-avatar" onerror="this.style.display='none'">
    <div class="cover-title">姓名/品牌名</div>
    <div class="cover-subtitle">头衔描述</div>
    <div class="cover-stats">
      <div class="stat-item"><div class="stat-num">数字</div><div class="stat-label">标签</div></div>
    </div>
    <div class="cover-slogan">慢一点，深一度</div>
  </div>
</div>
```

### 技能单页（skill）

左右双栏布局：左侧 300px（固定信息）+ 右侧自适应（详细内容）。

```html
<div class="skill-slide-inner">
  <div class="skill-left">
    <div class="stage-tag">📋 售前咨询</div>
    <div>
      <div class="skill-title-main">深略 · 战略对齐</div>
      <div class="skill-title-code">StratAlign</div>
    </div>
    <div class="tags-row">
      <span class="tag-updated">UPDATED</span>
      <span class="tag-version tag-upgraded">v1.4.0</span>
    </div>
    <div class="audience-block">
      <div class="audience-label">目标用户</div>
      <div class="audience-text">管理咨询顾问 | CIO/CTO/CDO</div>
    </div>
    <div class="skill-qr">
      <img src="assets/qrcode.jpg" alt="" onerror="this.style.display='none'">
      <span>扫码关注</span>
    </div>
  </div>
  <div class="skill-right">
    <div class="block block-pain"><div class="block-label">痛点</div><div class="block-content">...</div></div>
    <div class="block block-features"><div class="block-label">核心能力</div><ul class="block-content">...</ul></div>
    <div class="block block-changelog"><div class="block-label">版本亮点</div><ul class="block-content">...</ul></div>
    <div class="skill-links">
      <a href="DEMO_URL" target="_blank">观看演示</a>
      <a href="POSTER_URL" target="_blank">🖼️ 海报</a>
      <a href="PPT_URL" target="_blank">📊 PPT</a>
      <span class="private-tag">🔒 私有仓库，如需试用请联系树懒老K</span>
    </div>
  </div>
</div>
```

### 章节分隔页（section）

```html
<div class="section-slide-inner">
  <div class="section-icon-big">◆</div>
  <div class="section-title-big">行业场景深X方案</div>
  <div class="section-sub-big">面向制造业客户的垂直场景能力</div>
  <div class="section-skills-preview">
    <div class="preview-card">
      <div class="preview-card-name">🏭 深筹 · 产销协同</div>
      <div class="preview-card-code">ProdSync</div>
    </div>
  </div>
</div>
```

## 导航交互规范

### 鼠标交互

```javascript
document.addEventListener('click', (e) => {
  const cx = e.clientX;
  const width = window.innerWidth;
  if (cx < width * 0.35) { stopAutoPlay(); prevSlide(); }
  else if (cx > width * 0.65) { stopAutoPlay(); nextSlide(); }
  else { togglePause(); }
});
```

- 左 35% → 上一页
- 右 35% → 下一页
- 中间 30% → 暂停 / 继续
- 排除链接、按钮等可点击元素的误触发

### 键盘交互

```javascript
document.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowRight' || e.key === ' ') { nextSlide(); }
  else if (e.key === 'ArrowLeft') { prevSlide(); }
  else if (e.key === 'p' || e.key === 'P') { togglePause(); }
});
```

### 滚轮交互

```javascript
document.addEventListener('wheel', (e) => {
  if (Math.abs(e.deltaY) < 30) return;
  e.preventDefault();
  stopAutoPlay();
  if (e.deltaY > 0) nextSlide(); else prevSlide();
}, { passive: false });
```

## 文件结构

```
sloth-onepage-den/
├── SKILL.md                    # 技能定义（本文件）
├── README.md                   # 中文说明
├── README_EN.md                # 英文说明
├── LICENSE                     # MIT
├── CHANGELOG.md                # 版本记录
├── .gitignore                  # 忽略规则
├── references/
│   └── design-spec.md          # 视觉设计规范详细说明
├── templates/
│   └── deck-template.html      # 基础 HTML 模板骨架
├── examples/
│   └── example-intro-deck.html # 完整示例：王国宝个人介绍 + 14技能 + 服务
└── assets/
    ├── qrcode.jpg              # 示例二维码
    └── sloth-avatar.jpg        # 示例头像
```

## 参考文档

- 设计规范详细说明：[references/design-spec.md](references/design-spec.md)
- 完整示例输出：[examples/example-intro-deck.html](examples/example-intro-deck.html)
- 基础模板骨架：[templates/deck-template.html](templates/deck-template.html)
