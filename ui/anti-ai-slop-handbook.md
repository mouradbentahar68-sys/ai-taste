# 去 AI 味 UI 手册

适用对象：复杂数据表、管理后台、创作工作台。典型界面包括多条件筛选、高密度表格、详情面板、画布或时间轴、导入导出、成员权限。

技术栈按**零构建原生 HTML + CSS Variables + Vanilla JS + Canvas** 来写。规则本身也适用于 React 项目：令牌、间距、状态和文案照做，组件实现换成现有栈即可。

用法：把整份手册，或第 5 节的「重构约束头」加上对应章节，放进编程 AI 的 `AGENTS.md` / System Prompt，或在任务开头附上。每条规则都写成可检查的数值或代码。

动手前先用一句话写下产品方向，避免「现代」「高级」「简洁」这类放在任何产品上都成立的词：

- **产品**：谁在什么场景下完成什么工作。
- **性格**：例如安静、精确、克制。
- **世界**：界面从哪里取材。中性色跟这个世界走，不要默认蓝灰。
- **亮点时刻**：整个产品里唯一值得上颜色和细节的一两处，例如画布、波形、一张关键图表。
- **标志性细节**：一个品牌记忆点。出现一次即可，不做大面积色块。

重构顺序固定为 **文案 → 间距 → 颜色 → 图标 → 字体 → 布局 → 细节**。文案长度会决定控件宽度；间距理顺之后，颜色和图标的问题才看得清。

**目录**

1. 视觉反模式
2. 零构建 CSS 设计令牌
3. 渐进式披露布局
4. 微文案去工程黑话
5. Prompt / Checklist 片段与重构约束头
6. 交付前自检与参考来源

---

## 1. 视觉反模式

下面 16 条对应 daily.dev 对 1,100 个 AI 生成页面的统计（2026-12）、Design Slop Cop 的检测模式、unslop skill 的审计清单，以及 Anthropic frontend-design skill 列出的生成页面常见特征。每条都给出常见症状、错误写法和替代写法。

### 1.1 用 Emoji 当图标

- 错误：`<button>🚀 导入</button>`，侧边栏 `📁 文件`。Emoji 在不同系统上渲染不一样，颜色不受控。
- 改法：全部换成**同一套线性 SVG 图标**。Lucide 的 SVG 可以直接内联。统一 16px、描边 1.5px、`stroke: currentColor`，颜色跟随文字层级。一个界面只用一套图标、一种尺寸、一种描边粗细。
- 纯装饰、不帮助理解的图标直接删掉，例如每个卡片标题前的图标、每个分组标题前的图标。

### 1.2 侧边栏编号与开发术语胶囊

- 错误：`① 总览 [内部代号]`、`② 全量导入`。编号只有在内容本身是顺序流程（步骤、时间线）时才有意义。导航不是流程。
- 改法：侧边栏按业务分组，用不带编号的分组小标题，例如「数据」「协作」「管理」。分组标题用 12px 次级文字，不加全大写、不加字间距。去掉所有术语胶囊。
- 导航行高 32px，行间距 2px，图标固定在同一列，标签左对齐在同一条线上。

### 1.3 高饱和彩色药丸 Badge 泛滥

- 错误：每行都有「分类」「标签」「状态」三个彩色胶囊，红橙黄绿青蓝紫轮流出现。
- 改法：分类信息用**普通次级文字**，必要时加一个 6px 的低饱和圆点。
- 状态信息用 **6–8px 状态圆点 + 文字**（见 2.4）。只有「需要用户立刻处理」的状态（例如导入失败）才允许使用浅底色标签，而且一屏之内同一行最多一个。

### 1.4 多色系撞色

- 错误：侧边栏藏青、表头灰蓝、按钮青绿、链接蓝色，四个色相互相竞争。
- 改法：全站只用**一条中性灰阶**做背景、表面、边框和文字，**一个强调色**只用于品牌标记、当前选中态和焦点环。语义色（成功、警告、错误）只表达状态，并降低饱和度。
- 应用和后台的背景如果看起来明显偏橙、棕、蓝或绿，就已经过头了。

### 1.5 渐变、发光与彩色阴影

- 错误：`background: linear-gradient(135deg, #1e3a8a, #0d9488)`、`box-shadow: 0 0 20px rgba(13,148,136,.6)`、渐变文字。
- 改法：表面一律纯色。渐变只允许出现在同一中性色内部的极小明度变化里，禁止跨色相渐变。按钮和卡片不加任何彩色光晕。

### 1.6 边框和大阴影同时使用

- 错误：`border: 1px solid #cbd5e1; box-shadow: 0 10px 30px rgba(0,0,0,.25)`。
- 改法：平面上的分区只用 **1px 发丝线边框**（文字色 8% 透明度）或只靠表面色阶区分，二选一。
- 阴影只给**真正浮在内容上方**的元素：弹出菜单、Popover、对话框、Toast。浅色主题用小而柔和的中性阴影；深色主题靠表面色阶和发丝线表现层级，基本不用阴影。

### 1.7 圆角滥用

- 错误：输入框、按钮、表格行、卡片全是 `border-radius: 9999px`，或者全部 `12px`。
- 改法：按层级给圆角：小控件 4–6px，按钮和输入框 6px，卡片与面板 8px，浮层 10px。胶囊形（999px）只留给「已选筛选条件」这类可移除的小标签。
- 嵌套圆角：内层圆角 = 外层圆角 − 两者之间的内边距，且不小于 4px。

### 1.8 卡片套卡片

- 错误：页面是一张大卡片，里面每个区块又是一张卡片，表格外面再包一层卡片。
- 改法：数据表格直接铺在页面表面上，用一条发丝线和表头底色区分，不包卡片。卡片只用于**彼此独立、可单独操作的对象**，例如权限页里的角色预设。嵌套层级最多一层。

### 1.9 每个区块都有小号说明文字

- 错误：标题下面永远跟着一行灰色解释：「数据管理 · 多维筛选 · 快速检索」。daily.dev 的测试显示，加一条规则「Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.」就能减少 32% 的 AI 设计特征。
- 改法：标题自己能说清楚就不加副标题。只有副标题提供了标题没有的信息（例如「共 12,480 条」）才保留。
- 不用 `A · B · C` 中点串接的元信息，不用 `WORD — 片段` 这种带空格破折号的标签。

### 1.10 全大写加宽字距的小标签

- 错误：`DATA LIBRARY`、`FILTERS` 这类 tracked-out ALL-CAPS eyebrow 标签。中文界面里常见的变体是每个标题上方都放一个小号加粗标签。
- 改法：中文界面字间距一律为 0；分组标题用正常字重的 12px 次级文字。

### 1.11 字重过重，层级靠加粗堆出来

- 错误：标题 800/900，按钮 700，表格内容也加粗。
- 改法：层级主要靠**字号和颜色**区分，不靠字重。西文只用 400/500，中文可以用 400/500/600 三档（中文字形笔画密，500 和 400 的差别比西文小）。
- 中文不用斜体。中文字体没有真正的斜体，浏览器只是把字形倾斜。

### 1.12 数字没有等宽对齐

- 错误：数量、时长、金额、时间码在表格里左右跳动。
- 改法：所有数字列、计数、时长、时间码使用 `font-variant-numeric: tabular-nums`，数字列右对齐。

### 1.13 控件无主次地全部摊开

- 错误：十几个筛选框折成三行；几十上百个权限复选框全部平铺。
- 改法：用渐进式披露。默认只显示最高频的少数控件，其余放进按需打开的浮层或折叠分组（详见第 3 节）。

### 1.14 固定宽度面板常驻占位

- 错误：右侧三四百像素的检查器写死常驻，没选中对象、进入设置页也占着三分之一屏幕。
- 改法：详情面板按需出现。没选中对象时宽度为 0；离开相关页面时自动收起；需要大画布时切换成底部停靠或全宽模式（详见 3.2）。

### 1.15 动效过多，到处悬浮上移

- 错误：每个卡片 hover 时 `transform: translateY(-4px)` 加阴影加深，页面加载时每块内容依次淡入上滑。
- 改法：只给响应用户操作的状态变化加过渡（hover、展开、选中），时长 120–180ms。hover 只改变背景色，不位移、不加阴影。遵守 `prefers-reduced-motion`。禁止 `transition: all`。

### 1.16 缺少交互状态与焦点样式

- 错误：`outline: none`，hover、选中、键盘焦点看起来一样。
- 改法：hover、选中、键盘焦点三种状态必须能区分。hover 是浅表面色；选中是强调色浅底加左侧 2px 指示条；键盘焦点是 2px 焦点环（`outline: 2px solid var(--focus-ring); outline-offset: 1px`），并且用 `:focus-visible` 而不是 `:focus`。

---

## 2. 零构建原生 CSS 设计令牌

设计原则：

- **中性灰阶略带暖意**（OKLCH 色相约 106），避免默认的蓝灰、青绿后台配色。
- **强调色只做焦点**：品牌标记、选中态指示、焦点环、极少数主操作。它在界面上的面积控制在几个百分点以内。下面配方用一组暗红作为示例，换成你自己的品牌色时，按同样规则限制使用位置。
- **浅色工作台**承载表格、筛选、权限等管理页面；**深色画布**（`[data-theme="dark-canvas"]`）承载预览、波形、时间轴或节点图。
- 下方所有 Hex 对应的 OKLCH 值和对比度均为按 WCAG 相对亮度公式计算的值。

### 2.1 完整令牌文件

可直接保存为 `tokens.css`，在其他样式之前引入。

```css
/* ============ 浅色高密度数据工作台（默认） ============ */
:root {
  color-scheme: light;

  /* --- 表面色阶 --- */
  --bg-canvas:        #F6F6F5;  /* oklch(97.3% 0.001 106.4) 页面底色、侧边栏 */
  --bg-surface:       #FFFFFF;  /* oklch(100% 0 0)         主内容区、表格底 */
  --bg-surface-2:     #FAFAF9;  /* oklch(98.5% 0.001 106.4) 表头、工具栏 */
  --bg-surface-3:     #F2F2F0;  /* oklch(96.1% 0.003 106.4) 分段控件底槽 */
  --bg-inset:         #F0F0EE;  /* oklch(95.5% 0.003 106.4) 输入框内凹底（可选） */
  --bg-hover:         #F3F3F1;  /* oklch(96.4% 0.003 106.4) 行/按钮 hover */
  --bg-pressed:       #EFEFEC;  /* oklch(95.1% 0.004 106.5) 按下 */
  --bg-selected:      #FBECEA;  /* oklch(95.4% 0.017 26.6)  选中行（极浅强调色） */
  --bg-elevated:      #FFFFFF;  /* 浮层：菜单、Popover、对话框 */

  /* --- 1px 发丝线边框 --- */
  --border-subtle:    rgba(28, 28, 26, 0.06);  /* 表格行分隔线 */
  --border-default:   rgba(28, 28, 26, 0.10);  /* 面板、输入框、卡片描边 */
  --border-strong:    rgba(28, 28, 26, 0.16);  /* 输入框 hover、分隔强调 */

  /* --- 文字（对比度：在 #FFFFFF 上 / 在 #F6F6F5 上） --- */
  --text-primary:     #1C1C1A;  /* oklch(22.6% 0.004 106.7)  17.07 / 15.78 */
  --text-secondary:   #5C5C57;  /* oklch(47.3% 0.008 106.7)   6.72 /  6.22 */
  --text-muted:       #6A6A65;  /* oklch(52.3% 0.008 106.7)   5.44 /  5.03；选中行底上 4.73 */
  --text-placeholder: #6A6A65;  /* 与弱化文字同色，白底 5.44 */
  --text-disabled:    #9B9B95;  /* 2.79，仅禁用态 */
  --text-inverse:     #FFFFFF;

  /* --- 示例强调色（暗红，约 #C83E37），可换成品牌色 --- */
  --accent:           #C83E37;  /* oklch(56.4% 0.176 27.2)  品牌标记、选中指示条、焦点环 */
  --accent-strong:    #B4362F;  /* oklch(52.0% 0.164 27.5)  强调色文字/链接；白字按钮底，对比度 5.98 */
  --accent-hover:     #A8332C;  /* oklch(49.6% 0.154 27.6)  主按钮 hover，白字对比度 6.61 */
  --accent-soft:      #FBECEA;  /* 选中底色 */
  --focus-ring:       #C83E37;

  /* --- 主操作按钮：默认用近黑，强调色留给品牌与选中 --- */
  --btn-primary-bg:       #1C1C1A;
  --btn-primary-bg-hover: #333330;
  --btn-primary-text:     #FFFFFF;

  /* --- 低饱和状态色（用于 6–8px 圆点或状态文字） --- */
  --status-success:   #2F7D4F;  /* oklch(52.9% 0.106 154.4) 5.04  已完成、已通过 */
  --status-warning:   #9A6A12;  /* oklch(56.1% 0.112 75.8)  4.73  待审核、部分完成 */
  --status-danger:    #B42318;  /* oklch(50.0% 0.182 29.5)  6.57  失败、删除 */
  --status-info:      #3B6EA8;  /* oklch(53.0% 0.107 253.1) 5.27  进行中 */
  --status-review:    #6B5CA5;  /* oklch(52.2% 0.113 291.4) 5.68  待复核（可选） */
  --status-neutral:   #8A8A85;  /* 草稿、未开始（仅圆点，旁边必须有文字） */

  /* --- 阴影：只给浮层 --- */
  --shadow-popover: 0 4px 16px rgba(28, 28, 26, 0.08), 0 0 0 1px rgba(28, 28, 26, 0.06);
  --shadow-dialog:  0 16px 48px rgba(28, 28, 26, 0.16), 0 0 0 1px rgba(28, 28, 26, 0.06);

  /* --- 字体 --- */
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
               "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC",
               "Source Han Sans SC", sans-serif;
  --font-mono: ui-monospace, "SF Mono", "JetBrains Mono", Menlo, Consolas,
               "Noto Sans Mono CJK SC", monospace;

  /* --- 字号阶梯（工具界面） --- */
  --fs-xs: 11px;   --lh-xs: 16px;   /* 仅刻度、表格辅助角标 */
  --fs-sm: 12px;   --lh-sm: 16px;   /* 表头、辅助信息、分组标题 */
  --fs-md: 13px;   --lh-md: 20px;   /* 表格正文、控件文字（高密度默认） */
  --fs-base: 14px; --lh-base: 22px; /* 表单、说明段落 */
  --fs-lg: 16px;   --lh-lg: 24px;   /* 面板标题 */
  --fs-xl: 20px;   --lh-xl: 28px;   /* 页面标题 */
  --fw-regular: 400;
  --fw-medium: 500;
  --fw-semibold: 600; /* 中文标题可用 */

  /* --- 间距：4px 网格 --- */
  --sp-1: 2px;  --sp-2: 4px;  --sp-3: 8px;  --sp-4: 12px;
  --sp-5: 16px; --sp-6: 20px; --sp-7: 24px; --sp-8: 32px;
  --sp-9: 40px; --sp-10: 48px;

  /* --- 圆角 --- */
  --radius-sm: 4px;    /* 复选框、小标签 */
  --radius-md: 6px;    /* 按钮、输入框、菜单项 */
  --radius-lg: 8px;    /* 面板、卡片 */
  --radius-xl: 10px;   /* 浮层、对话框 */
  --radius-pill: 999px;/* 仅可移除的已选筛选标签 */

  /* --- 控件与布局尺寸 --- */
  --control-h-sm: 28px;
  --control-h: 32px;
  --row-h: 36px;          /* 表格行高（紧凑可切 32px） */
  --header-h: 48px;       /* 页面顶栏 */
  --toolbar-h: 44px;      /* 搜索筛选工具栏 */
  --sidebar-w: 232px;
  --preview-h: 60px;      /* 底部预览/播放条 */
  --inspector-w: 360px;   /* 右侧详情，可拖拽 320–520px */
  --dock-h: 320px;        /* 底部画布或时间轴停靠，可拖拽 200px–60vh */

  /* --- 层级 --- */
  --z-sticky: 10;
  --z-preview: 20;
  --z-drawer: 30;
  --z-popover: 40;
  --z-dialog: 50;
  --z-toast: 60;

  /* --- 动效 --- */
  --dur-fast: 120ms;
  --dur-base: 180ms;
  --ease-out: cubic-bezier(0.2, 0, 0, 1);
}

/* ============ 深色画布：预览、波形、时间轴 ============ */
[data-theme="dark-canvas"] {
  color-scheme: dark;

  --bg-canvas:     #141414;  /* oklch(19.1% 0 0) 画布底 */
  --bg-surface:    #1A1A1A;  /* oklch(21.8% 0 0) 面板 */
  --bg-surface-2:  #202020;  /* oklch(24.4% 0 0) 轨道头、工具条 */
  --bg-elevated:   #262626;  /* oklch(26.9% 0 0) 菜单、浮层 */
  --bg-hover:      #2A2A2A;  /* oklch(28.5% 0 0) */
  --bg-pressed:    #323232;  /* oklch(31.7% 0 0) */
  --bg-preview:    #1C1C1C;  /* oklch(22.6% 0 0) 底部预览条 */
  --bg-selected:   rgba(232, 113, 106, 0.14);

  --border-subtle:  rgba(255, 255, 255, 0.06);
  --border-default: rgba(255, 255, 255, 0.10);
  --border-strong:  rgba(255, 255, 255, 0.16);

  --text-primary:   #ECECEA;  /* oklch(94.3% 0.003 106.5) 在 #1A1A1A 上 14.71 */
  --text-secondary: #A6A6A1;  /* oklch(72.4% 0.007 106.6) 7.12 */
  --text-muted:     #8E8E89;  /* oklch(64.5% 0.007 106.6) 5.29；在 #262626 上 4.60 */
  --text-disabled:  #666662;  /* 3.02，仅禁用态 */
  --text-inverse:   #141414;

  --accent:         #E8716A;  /* oklch(68.7% 0.149 25.2) 深色下的强调色，5.80 */
  --accent-strong:  #F08A83;
  --accent-soft:    rgba(232, 113, 106, 0.14);
  --focus-ring:     #E8716A;

  --btn-primary-bg:       #ECECEA;  /* 深色下主按钮用近白，强调色留给播放头与选中 */
  --btn-primary-bg-hover: #FFFFFF;
  --btn-primary-text:     #141414;

  --status-success: #5DBB82;
  --status-warning: #D9A441;
  --status-danger:  #E5695F;
  --status-info:    #6FA3DC;
  --status-neutral: #8E8E89;

  /* --- 画布专用（Canvas 读取这些变量） --- */
  --canvas-bg:          #161616;
  --canvas-row-a:       #1B1B1B;
  --canvas-row-b:       #171717;
  --canvas-grid-minor:  rgba(255, 255, 255, 0.06);
  --canvas-grid-major:  rgba(255, 255, 255, 0.14);
  --canvas-item:        #E0A458;  /* 当前编辑对象 */
  --canvas-item-selected: #F2C27A;
  --canvas-item-ghost:  #5A5A56;  /* 对照层、参考层 */
  --canvas-item-alt:    #6FB3C9;  /* 第二对照层，低饱和 */
  --canvas-playhead:    #E8716A;
  --canvas-loop:        rgba(232, 113, 106, 0.10);

  --shadow-popover: 0 8px 24px rgba(0, 0, 0, 0.40), 0 0 0 1px rgba(255, 255, 255, 0.08);
  --shadow-dialog:  0 20px 56px rgba(0, 0, 0, 0.55), 0 0 0 1px rgba(255, 255, 255, 0.08);
}

/* ============ 全局基础 ============ */
html { font-family: var(--font-sans); font-size: var(--fs-md); color: var(--text-primary); background: var(--bg-canvas); }
body { margin: 0; line-height: var(--lh-md); -webkit-font-smoothing: antialiased; }
:lang(zh), html[lang^="zh"] { line-break: strict; }  /* 避免标点出现在行首 */

.num, td.num, .timecode, .duration, .count {
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
}
td.num, th.num { text-align: right; }
.timecode { font-family: var(--font-mono); font-variant-numeric: tabular-nums; }

:focus { outline: none; }
:focus-visible { outline: 2px solid var(--focus-ring); outline-offset: 1px; border-radius: var(--radius-sm); }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; }
}
```

### 2.2 颜色使用规则

1. **表面不超过 4 级**：页面底、内容面、次级面（表头/工具栏）、浮层。层级靠 2–4% 的明度差加发丝线区分，不靠阴影。
2. **边框只用 1px**。表格行之间用 `--border-subtle`（6%），面板外框和输入框用 `--border-default`（10%）。不要用 2px 边框，也不要用带颜色的边框。
3. **文字只有三级**：主文字（标题、表格主要内容）、次级文字（表头、说明、次要列）、弱化文字（时间戳、计数、占位提示）。弱化文字在所有浅色表面上对比度都 ≥ 4.5:1。禁用态可以低于 4.5，但不能承载必要信息。
4. **强调色的允许位置**：品牌标记；当前导航项的文字或左侧 2px 指示条；表格选中行的左侧指示条；键盘焦点环；深色画布上的播放头。**不允许**：大面积背景、普通按钮填充、表头、Badge、图标着色。
5. **主按钮**：浅色界面用近黑底白字，让强调色保持稀有。如果产品决定主按钮用强调色，使用 `--accent-strong` 做底色，并核对白字对比度。每个视图最多一个主按钮。
6. **状态色只表达状态**，并且永远配文字，不靠颜色单独传达含义。

### 2.3 品牌标记的用法

```html
<a class="brand" href="/" aria-label="返回首页">
  <img class="brand__mark" src="/assets/mark.svg" alt="" width="24" height="24">
  <span class="brand__name">数据工作台</span>
</a>
```

```css
.brand { display: flex; align-items: center; gap: 8px; height: 48px; padding: 0 12px; text-decoration: none; color: var(--text-primary); }
.brand__mark { width: 24px; height: 24px; }          /* 20–28px，保持原图比例 */
.brand__name { font-size: 14px; font-weight: 600; }
```

品牌标记不再复制到空状态、按钮、加载动画里当装饰。

### 2.4 低饱和状态指示（替代彩色药丸）

```html
<span class="status"><span class="status__dot" aria-hidden="true"></span>待审核</span>
```

```css
.status { display: inline-flex; align-items: center; gap: 6px; color: var(--text-secondary); font-size: var(--fs-md); white-space: nowrap; }
.status__dot { width: 6px; height: 6px; border-radius: 50%; background: var(--status-neutral); flex: none; }
.status[data-state="done"]    .status__dot { background: var(--status-success); }
.status[data-state="review"]  .status__dot { background: var(--status-warning); }
.status[data-state="running"] .status__dot { background: var(--status-info); }
.status[data-state="failed"]  .status__dot { background: var(--status-danger); }
/* 只有失败这类需要立即处理的状态，文字才跟着变色 */
.status[data-state="failed"] { color: var(--status-danger); }
```

### 2.5 字体排印规则

| 用途 | 字号 / 行高 | 字重 | 颜色 |
|---|---|---|---|
| 页面标题 | 20 / 28 | 600 | 主文字 |
| 面板 / 抽屉标题 | 16 / 24 | 600 | 主文字 |
| 表格正文、控件 | 13 / 20 | 400 | 主文字 |
| 表头 | 12 / 16 | 500 | 次级文字 |
| 辅助信息、计数、时间戳 | 12 / 16 | 400 | 弱化文字 |
| 画布刻度 | 11 / 16 | 400 | 弱化文字，等宽数字 |

- 字体栈优先系统字体：macOS 的苹方、Windows 的微软雅黑。零构建项目不必加载 Web 字体。如果一定要统一字形，自托管一个 Noto Sans SC 子集，并设置 `font-display: swap`。
- 中文字间距为 0；不要给中文加 `letter-spacing`。
- 标题和按钮文字末尾不加句号；完整句子保留句号。
- 数字统一格式：时长一律 `m:ss`，计数用千分位（`12,480`）。

### 2.6 间距与密度

- 所有 margin、padding、gap、固定高度都是 4 的倍数；小组件内部允许 2px 微调。
- 组内间距小于组间间距：同一组控件之间 8px，不同组之间 16px，区块之间 24–32px。
- 表格单元格左右内边距 12px；工具栏左右内边距 16px；页面内容左右内边距 16–24px。
- 控件高度：紧凑 28px，默认 32px。表格行高 36px（紧凑模式 32px）。

### 2.7 按钮与输入框基础样式

```css
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 6px;
  height: var(--control-h); padding: 0 12px;
  border: 1px solid var(--border-default); border-radius: var(--radius-md);
  background: var(--bg-surface); color: var(--text-primary);
  font: inherit; font-size: var(--fs-md); font-weight: 500; cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out), border-color var(--dur-fast) var(--ease-out);
}
.btn:hover { background: var(--bg-hover); border-color: var(--border-strong); }
.btn:active { background: var(--bg-pressed); }
.btn--primary { background: var(--btn-primary-bg); border-color: transparent; color: var(--btn-primary-text); }
.btn--primary:hover { background: var(--btn-primary-bg-hover); }
.btn--ghost { border-color: transparent; background: transparent; color: var(--text-secondary); }
.btn--ghost:hover { background: var(--bg-hover); color: var(--text-primary); }
.btn--danger { color: var(--status-danger); }
.btn--icon { width: var(--control-h); padding: 0; }
.btn svg { width: 16px; height: 16px; stroke-width: 1.5; }

.input, .select {
  height: var(--control-h); padding: 0 10px;
  border: 1px solid var(--border-default); border-radius: var(--radius-md);
  background: var(--bg-surface); color: var(--text-primary); font: inherit; font-size: var(--fs-md);
}
.input::placeholder { color: var(--text-placeholder); }
.input:hover { border-color: var(--border-strong); }
```

---

## 3. 复杂工具的渐进式披露布局

渐进式披露的定义（NN/g）：一开始只展示少数最重要的选项，其余专门选项在用户主动请求时再展开。对大型数据表来说，就是默认界面只露出大多数人每次都会用的控件，其余能力都在，但不抢位置。

### 3.1 搜索 + 大量筛选条件：四层结构

把筛选条件按使用频率分成四层。下面用「大约 17 个条件」举例：

| 层级 | 内容 | 位置 | 默认可见 |
|---|---|---|---|
| 第 1 层 | 全局搜索框（名称、作者、编号） | 工具栏左侧，宽 280–360px | 是 |
| 第 2 层 | 3–4 个最高频快捷筛选（例如：分类、标签、状态、负责人） | 搜索框右侧，做成下拉按钮 | 是 |
| 第 3 层 | 其余低频条件 | 「筛选」按钮打开的 Popover 或右侧抽屉 | 否 |
| 第 4 层 | 已生效条件 | 工具栏下方一行可移除标签，没有条件时整行不渲染 | 有条件时 |

另外提供「保存视图」：把当前搜索 + 筛选 + 排序 + 列配置存成一个命名视图，放在表格上方的视图切换里（例如「全部」「待审核」「我负责的」）。

**工具栏 HTML**

```html
<div class="toolbar" role="toolbar" aria-label="列表筛选">
  <label class="search">
    <svg class="icon" aria-hidden="true"><!-- 搜索线性图标 --></svg>
    <input type="search" id="q" placeholder="搜索名称、作者或编号" autocomplete="off">
    <kbd>⌘K</kbd>
  </label>

  <div class="quick-filters">
    <button class="chip" aria-haspopup="listbox" data-filter="category">分类<svg class="icon icon--caret" aria-hidden="true"></svg></button>
    <button class="chip" aria-haspopup="listbox" data-filter="tag">标签<svg class="icon icon--caret" aria-hidden="true"></svg></button>
    <button class="chip" aria-haspopup="listbox" data-filter="status">状态<svg class="icon icon--caret" aria-hidden="true"></svg></button>
    <button class="chip" aria-haspopup="listbox" data-filter="owner">负责人<svg class="icon icon--caret" aria-hidden="true"></svg></button>
  </div>

  <button class="btn btn--ghost" id="btn-more-filters" aria-expanded="false" aria-controls="filter-panel">
    <svg class="icon" aria-hidden="true"><!-- 漏斗图标 --></svg>筛选<span class="count" id="more-filter-count" hidden></span>
  </button>

  <div class="toolbar__spacer"></div>

  <button class="btn btn--ghost" id="btn-columns">显示列</button>
  <button class="btn btn--ghost" id="btn-sort">排序</button>
  <button class="btn btn--primary" id="btn-import">导入</button>
</div>

<div class="active-filters" id="active-filters" hidden>
  <!-- 由 JS 渲染：<span class="token">分类：文档 <button aria-label="移除分类筛选">×</button></span> -->
  <button class="btn btn--ghost btn--sm" id="clear-filters">清除全部</button>
  <button class="btn btn--ghost btn--sm" id="save-view">保存为视图</button>
</div>

<aside class="filter-panel" id="filter-panel" hidden aria-label="全部筛选条件">
  <header class="filter-panel__head"><h2>筛选</h2><button class="btn btn--icon btn--ghost" aria-label="关闭筛选">×</button></header>
  <div class="filter-panel__body">
    <details open><summary>基本信息</summary><!-- 类型、时间范围 --></details>
    <details><summary>属性</summary><!-- 标签、来源 --></details>
    <details><summary>协作</summary><!-- 负责人、审核状态、更新时间 --></details>
  </div>
  <footer class="filter-panel__foot">
    <button class="btn btn--ghost">重置</button>
    <button class="btn btn--primary">应用</button>
  </footer>
</aside>
```

**工具栏 CSS**

```css
.toolbar {
  display: flex; align-items: center; gap: 8px;
  height: var(--toolbar-h); padding: 0 16px;
  background: var(--bg-surface); border-bottom: 1px solid var(--border-subtle);
  flex-wrap: nowrap;              /* 永远只有一行，放不下的进「筛选」 */
}
.toolbar__spacer { flex: 1; }
.search { position: relative; display: flex; align-items: center; flex: 0 1 320px; min-width: 200px; }
.search input { width: 100%; height: var(--control-h-sm); padding: 0 40px 0 30px; border: 1px solid var(--border-default); border-radius: var(--radius-md); background: var(--bg-surface); font: inherit; }
.search .icon { position: absolute; left: 8px; width: 16px; height: 16px; color: var(--text-muted); }
.search kbd { position: absolute; right: 6px; font: 11px var(--font-sans); color: var(--text-muted); border: 1px solid var(--border-default); border-radius: 4px; padding: 0 4px; }

.quick-filters { display: flex; gap: 4px; }
.chip {
  display: inline-flex; align-items: center; gap: 4px; height: var(--control-h-sm); padding: 0 8px;
  border: 1px solid transparent; border-radius: var(--radius-md);
  background: transparent; color: var(--text-secondary); font: inherit; font-size: var(--fs-md); cursor: pointer;
}
.chip:hover { background: var(--bg-hover); color: var(--text-primary); }
.chip[aria-pressed="true"], .chip.is-active { background: var(--bg-surface-3); color: var(--text-primary); }

.active-filters { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; padding: 6px 16px; border-bottom: 1px solid var(--border-subtle); background: var(--bg-surface); }
.token { display: inline-flex; align-items: center; gap: 4px; height: 24px; padding: 0 4px 0 8px; border-radius: var(--radius-pill); background: var(--bg-surface-3); color: var(--text-primary); font-size: 12px; }
.token button { border: 0; background: none; color: var(--text-muted); cursor: pointer; width: 18px; height: 18px; border-radius: 50%; }
.token button:hover { background: var(--bg-pressed); color: var(--text-primary); }

/* 右侧筛选抽屉：覆盖在表格上方，不挤压布局；也可以改成锚定在按钮下方的 Popover */
.filter-panel {
  position: fixed; top: 0; right: 0; bottom: 0; width: 320px; z-index: var(--z-drawer);
  display: flex; flex-direction: column;
  background: var(--bg-elevated); border-left: 1px solid var(--border-default); box-shadow: var(--shadow-popover);
  overscroll-behavior: contain;
}
.filter-panel[hidden] { display: none; }
.filter-panel__head, .filter-panel__foot { display: flex; align-items: center; justify-content: space-between; padding: 12px 16px; }
.filter-panel__head { border-bottom: 1px solid var(--border-subtle); }
.filter-panel__foot { border-top: 1px solid var(--border-subtle); justify-content: flex-end; gap: 8px; }
.filter-panel__body { flex: 1; overflow: auto; padding: 8px 16px; }
.filter-panel details { border-bottom: 1px solid var(--border-subtle); padding: 8px 0; }
.filter-panel summary { cursor: pointer; font-weight: 500; padding: 6px 0; list-style: none; }
.filter-panel summary::-webkit-details-marker { display: none; }
```

**交互规则**

- 每个快捷筛选是一个按钮，点开后出现带搜索框的多选列表（原生 `popover` 属性或绝对定位菜单）。选中后按钮显示「分类：文档」或「分类 · 2」。
- 筛选条件变化后**立即更新结果**，并在工具栏右侧显示「共 3,482 条」，不用「查询」按钮。抽屉里的条件可以在点「应用」后生效，避免频繁刷新大列表。
- 筛选、排序、搜索词、当前视图写入 URL 查询参数（`history.replaceState`），刷新和分享链接都能还原。
- 键盘：`⌘/Ctrl + K` 聚焦搜索；`Esc` 关闭浮层并把焦点还给触发按钮；浮层内支持方向键移动。
- 响应式：宽度不足时，先把快捷筛选收进「筛选」按钮，搜索框保持可见；工具栏不允许折行。

### 3.2 主表 + 详情 + 可选画布：按需出现

**整体骨架**：左侧导航 + 中间主区 + 可收起的右侧详情。有预览或播放时，底部控制条横跨主区和详情。创作工作台还可以在底部停靠画布或时间轴。

```
┌────────┬──────────────────────────────────┬─────────────┐
│ 侧边栏 │ 顶栏 / 视图切换                  │             │
│ 232px  │ 工具栏（搜索 + 快捷筛选）        │  右侧详情   │
│        │ 已选条件行（按需）               │  0 或 360px │
│        │ 主表（大列表用虚拟滚动）         │  （可拖宽） │
│        │                                  │             │
│        ├──────────────────────────────────┴─────────────┤
│        │ 底部画布 / 时间轴（0 或 320px，可拖高）        │
│        ├────────────────────────────────────────────────┤
│        │ 预览条 60px（有对象载入时出现）                  │
└────────┴────────────────────────────────────────────────┘
```

三种详情模式：

1. **关闭**：没有选中对象，或当前页面是设置、权限等与当前对象无关的页面。右侧宽度 0，主表占满。
2. **右侧详情**（默认）：选中一条记录后从右侧展开，显示基本信息、版本或附件、标签和操作。宽度可在 320–520px 之间拖动，记住用户上次的宽度。
3. **底部画布**：需要看完整时间轴、波形或节点图时，在主表下方展开横向停靠区。再进入全宽画布模式时隐藏主表。

**应用骨架 CSS**

```css
.app {
  display: grid;
  grid-template-columns: var(--sidebar-w) minmax(0, 1fr) var(--inspector-cur, 0px);
  grid-template-rows: minmax(0, 1fr) auto var(--preview-cur, 0px);
  grid-template-areas:
    "nav main inspector"
    "nav dock dock"
    "nav preview preview";
  height: 100dvh;
  overflow: hidden;
}
.sidebar   { grid-area: nav; background: var(--bg-canvas); border-right: 1px solid var(--border-subtle); overflow: auto; }
.main      { grid-area: main; min-width: 0; display: flex; flex-direction: column; background: var(--bg-surface); }
.inspector { grid-area: inspector; min-width: 0; overflow: hidden; border-left: 1px solid var(--border-default); background: var(--bg-surface); position: relative; }
.dock      { grid-area: dock; min-height: 0; overflow: hidden; border-top: 1px solid var(--border-default); height: var(--dock-cur, 0px); }
.preview   { grid-area: preview; height: var(--preview-cur, 0px); overflow: hidden; }

.app[data-inspector="open"]  { --inspector-cur: var(--inspector-w); }
.app[data-dock="open"]       { --dock-cur: var(--dock-h); }
.app[data-preview="loaded"]  { --preview-cur: var(--preview-h); }

/* 全宽画布：隐藏主表和右侧详情 */
.app[data-dock="full"] { --inspector-cur: 0px; --dock-cur: auto; }
.app[data-dock="full"] .main,
.app[data-dock="full"] .inspector { display: none; }
.app[data-dock="full"] .dock { grid-row: 1 / 2; grid-column: 2 / 4; height: auto; }

/* 面板展开/收起直接切换，不做尺寸动画，避免大表格重排时卡顿 */

@media (max-width: 1100px) {
  .app[data-inspector="open"] { --inspector-cur: 0px; }
  .app[data-inspector="open"] .inspector {
    position: fixed; top: 0; right: 0; bottom: var(--preview-cur, 0px); width: min(400px, 90vw);
    z-index: var(--z-drawer); box-shadow: var(--shadow-popover);
  }
}
```

**拖拽调整尺寸（原生 JS，无依赖）**

```js
// 通用拖拽：handle 为拖拽条，axis 为 'x' 或 'y'，apply(px) 写入 CSS 变量
function makeResizable(handle, { axis, min, max, get, apply, invert = false, storageKey }) {
  let start = 0, startSize = 0;
  handle.addEventListener("pointerdown", (e) => {
    start = axis === "x" ? e.clientX : e.clientY;
    startSize = get();
    handle.setPointerCapture(e.pointerId);
    document.body.classList.add("is-resizing");
  });
  handle.addEventListener("pointermove", (e) => {
    if (!handle.hasPointerCapture(e.pointerId)) return;
    const now = axis === "x" ? e.clientX : e.clientY;
    let delta = now - start;
    if (invert) delta = -delta;
    const size = Math.min(max, Math.max(min, startSize + delta));
    apply(size);
  });
  const end = (e) => {
    if (!handle.hasPointerCapture(e.pointerId)) return;
    handle.releasePointerCapture(e.pointerId);
    document.body.classList.remove("is-resizing");
    if (storageKey) localStorage.setItem(storageKey, String(get()));
  };
  handle.addEventListener("pointerup", end);
  handle.addEventListener("pointercancel", end);

  handle.tabIndex = 0;
  handle.setAttribute("role", "separator");
  handle.addEventListener("keydown", (e) => {
    const keys = axis === "x" ? ["ArrowLeft", "ArrowRight"] : ["ArrowUp", "ArrowDown"];
    if (!keys.includes(e.key)) return;
    e.preventDefault();
    const dir = (e.key === keys[1] ? 1 : -1) * (invert ? -1 : 1);
    apply(Math.min(max, Math.max(min, get() + dir * 16)));
    if (storageKey) localStorage.setItem(storageKey, String(get()));
  });
}

const app = document.querySelector(".app");
const cssVar = (name) => parseFloat(getComputedStyle(app).getPropertyValue(name)) || 0;
const setVar = (name) => (px) => app.style.setProperty(name, px + "px");

makeResizable(document.getElementById("inspector-resizer"), {
  axis: "x", min: 320, max: 520, invert: true,
  get: () => cssVar("--inspector-w"), apply: setVar("--inspector-w"), storageKey: "ui.inspectorW",
});
makeResizable(document.getElementById("dock-resizer"), {
  axis: "y", min: 200, max: Math.round(innerHeight * 0.6), invert: true,
  get: () => cssVar("--dock-h"), apply: setVar("--dock-h"), storageKey: "ui.dockH",
});

for (const [key, name] of [["ui.inspectorW", "--inspector-w"], ["ui.dockH", "--dock-h"]]) {
  const v = localStorage.getItem(key);
  if (v) app.style.setProperty(name, v + "px");
}
```

```css
.resizer { position: absolute; z-index: var(--z-sticky); background: transparent; }
.resizer--x { left: -3px; top: 0; bottom: 0; width: 6px; cursor: col-resize; }
.resizer--y { top: -3px; left: 0; right: 0; height: 6px; cursor: row-resize; }
.resizer:hover, .resizer:focus-visible { background: var(--border-strong); }
body.is-resizing { user-select: none; cursor: inherit; }
```

**状态联动（原生 JS）**

```js
const inspectorPages = new Set(["library", "collections", "versions", "queue"]);
function syncPanels({ page, selectedId, dockOpen, fullCanvas, loadedId }) {
  const canInspect = inspectorPages.has(page) && !!selectedId;
  app.dataset.inspector = canInspect ? "open" : "closed";
  app.dataset.dock = dockOpen && inspectorPages.has(page) ? (fullCanvas ? "full" : "open") : "closed";
  app.dataset.preview = loadedId ? "loaded" : "empty";
}
```

规则：切换到设置或权限页时，详情和画布一律收起；预览条只取决于是否有对象载入，切页面不打断预览。

**高密度主表**

```html
<div class="table-wrap" id="table-wrap">
  <table class="records" role="grid" aria-rowcount="12480">
    <thead>
      <tr>
        <th class="col-check"><input type="checkbox" aria-label="全选"></th>
        <th class="col-title">名称</th>
        <th>作者</th>
        <th>分类</th>
        <th class="num">数量</th>
        <th>状态</th>
        <th class="num">更新时间</th>
        <th class="col-actions"></th>
      </tr>
    </thead>
    <tbody id="records-body"><!-- 虚拟滚动只渲染可视区 + 上下缓冲行 --></tbody>
  </table>
</div>
```

```css
.table-wrap { flex: 1; overflow: auto; position: relative; }
.records { width: 100%; border-collapse: separate; border-spacing: 0; font-size: var(--fs-md); }
.records thead th {
  position: sticky; top: 0; z-index: var(--z-sticky);
  height: 32px; padding: 0 12px; text-align: left; white-space: nowrap;
  font-size: var(--fs-sm); font-weight: 500; color: var(--text-secondary);
  background: var(--bg-surface-2); border-bottom: 1px solid var(--border-default);
}
.records td { height: var(--row-h); padding: 0 12px; border-bottom: 1px solid var(--border-subtle); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; max-width: 0; }
.records td.col-title { color: var(--text-primary); font-weight: 500; }
.records td:not(.col-title) { color: var(--text-secondary); }
.records tbody tr:hover td { background: var(--bg-hover); }
.records tbody tr[aria-selected="true"] td { background: var(--bg-selected); }
.records tbody tr[aria-selected="true"] td:first-child { box-shadow: inset 2px 0 0 var(--accent); }
.records .col-check, .records .col-actions { width: 36px; max-width: none; }

.row-actions { display: flex; gap: 2px; justify-content: flex-end; opacity: 0; }
tr:hover .row-actions, tr:focus-within .row-actions { opacity: 1; }
```

- 行数到几百以上就考虑虚拟滚动：用占位元素撑出总高度（`总行数 × 行高`），只渲染可视区上下各多 10 行。滚动时用 `requestAnimationFrame` 合并更新。上万行必须虚拟滚动。
- 默认显示 8–10 列，其余列放进「显示列」菜单，由用户决定。
- 多选后，工具栏下方出现一条批量操作栏（「已选 12 条 · 加入集合 · 导出」），替代每行常驻的一排按钮。
- 单击选中并打开右侧详情；上下方向键移动选中行。

**底部预览条**

有音频、视频或需要持续预览的对象时，用一条 56–64px 的底栏。深色条与浅色表格形成清楚的分区，也和深色画布连成一个整体。

```html
<footer class="preview" data-theme="dark-canvas" aria-label="预览">
  <div class="preview__item">
    <div class="preview__title">示例条目</div>
    <div class="preview__meta">当前版本 · 草稿</div>
  </div>
  <div class="preview__controls">
    <button class="btn btn--icon btn--ghost" aria-label="上一条"></button>
    <button class="btn btn--icon preview__play" aria-label="播放"></button>
    <button class="btn btn--icon btn--ghost" aria-label="下一条"></button>
    <span class="timecode"><span id="t-cur">0:42</span> / <span id="t-all">3:58</span></span>
  </div>
  <div class="preview__progress"><!-- 波形或进度条 --></div>
  <div class="preview__right">
    <button class="btn btn--ghost" id="btn-toggle-dock">打开画布</button>
  </div>
</footer>
```

```css
.preview {
  display: grid; grid-template-columns: minmax(160px, 240px) auto minmax(200px, 1fr) auto;
  align-items: center; gap: 16px; padding: 0 16px;
  background: var(--bg-preview); color: var(--text-primary);
  border-top: 1px solid var(--border-default);
}
.preview__title { font-weight: 500; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.preview__meta { font-size: 12px; color: var(--text-muted); }
.preview__controls { display: flex; align-items: center; gap: 4px; }
.preview__play { width: 36px; height: 36px; border-radius: 50%; background: var(--text-primary); color: var(--bg-canvas); border: 0; }
```

**画布停靠区**

- 顶部一条 36px 工具条：版本或图层切换、缩放、吸附、「全宽」、「关闭」。
- 下方 Canvas 占满剩余空间。颜色从 CSS 变量读取，主题切换时重新读取并重绘。
- Canvas 按 `devicePixelRatio` 缩放，保证网格线和边缘清晰。
- 多版本对照时，当前编辑层用 `--canvas-item`，其他层用 `--canvas-item-ghost`。不要给每个版本分配一种高饱和颜色。

```js
function canvasPalette(el) {
  const cs = getComputedStyle(el);
  const v = (n) => cs.getPropertyValue(n).trim();
  return {
    bg: v("--canvas-bg"),
    rowA: v("--canvas-row-a"),
    rowB: v("--canvas-row-b"),
    minor: v("--canvas-grid-minor"),
    major: v("--canvas-grid-major"),
    item: v("--canvas-item"),
    itemSelected: v("--canvas-item-selected"),
    ghost: v("--canvas-item-ghost"),
    playhead: v("--canvas-playhead"),
  };
}
```

### 3.3 大量权限开关：角色预设 + 分组折叠 + 差异提示

目标：管理员打开页面时，先看到「这个人是什么角色」，再按需展开细节，而不是面对几十上百个复选框。

结构从上到下：

1. **成员信息行**：头像、姓名、当前角色、最近修改人和时间、「查看变更记录」。
2. **角色预设**：几张可选卡片，单选。
3. **权限搜索框**：输入关键词过滤权限项。
4. **若干能力分组**：用原生 `<details>` 折叠，每组标题右侧显示「已开启 12/16」。默认只展开第一组或含有自定义改动的组。
5. **底部保存栏**：有改动时出现，「已修改 3 项 · 放弃修改 · 保存」。

```html
<section class="roles" role="radiogroup" aria-label="角色">
  <label class="role"><input type="radio" name="role" value="admin"><b>管理员</b><span>管理成员、权限和全部数据</span></label>
  <label class="role"><input type="radio" name="role" value="editor" checked><b>编辑</b><span>编辑内容和版本，提交审核</span></label>
  <label class="role"><input type="radio" name="role" value="reviewer"><b>审核</b><span>审核、通过或退回提交的版本</span></label>
  <label class="role"><input type="radio" name="role" value="viewer"><b>只读</b><span>查看，不能修改</span></label>
</section>

<label class="perm-search"><input type="search" placeholder="搜索权限" aria-label="搜索权限"></label>

<div class="perm-groups">
  <details class="perm-group" open>
    <summary>
      <span class="perm-group__name">内容</span>
      <span class="perm-group__count">已开启 12/16</span>
    </summary>
    <ul class="perm-list">
      <li class="perm">
        <label><input type="checkbox" checked> 查看条目</label>
      </li>
      <li class="perm" data-override="added">
        <label><input type="checkbox" checked> 导出条目</label>
        <span class="perm__diff">单独开启</span>
      </li>
      <li class="perm" data-override="removed">
        <label><input type="checkbox"> 删除条目</label>
        <span class="perm__diff">单独关闭</span>
      </li>
    </ul>
  </details>
</div>

<div class="save-bar" hidden>
  <span>已修改 3 项</span>
  <button class="btn btn--ghost">放弃修改</button>
  <button class="btn btn--primary">保存</button>
</div>
```

```css
.roles { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 8px; }
.role { display: grid; gap: 2px; padding: 12px; border: 1px solid var(--border-default); border-radius: var(--radius-lg); cursor: pointer; background: var(--bg-surface); }
.role input { position: absolute; opacity: 0; }
.role b { font-weight: 500; }
.role span { font-size: 12px; color: var(--text-secondary); }
.role:hover { background: var(--bg-hover); }
.role:has(input:checked) { border-color: var(--accent); box-shadow: inset 0 0 0 1px var(--accent); background: var(--accent-soft); }
.role:has(input:focus-visible) { outline: 2px solid var(--focus-ring); outline-offset: 1px; }

.perm-group { border-bottom: 1px solid var(--border-subtle); }
.perm-group > summary { display: flex; align-items: center; justify-content: space-between; height: 40px; cursor: pointer; font-weight: 500; list-style: none; }
.perm-group > summary::-webkit-details-marker { display: none; }
.perm-group__count { font-size: 12px; color: var(--text-muted); font-variant-numeric: tabular-nums; font-weight: 400; }
.perm-list { list-style: none; margin: 0; padding: 0 0 8px; display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 0 16px; }
.perm { display: flex; align-items: center; justify-content: space-between; height: 32px; }
.perm label { display: flex; align-items: center; gap: 8px; cursor: pointer; }
.perm__diff { font-size: 12px; color: var(--text-muted); }
.perm[data-override] label { color: var(--text-primary); }

.save-bar { position: sticky; bottom: 0; display: flex; align-items: center; justify-content: flex-end; gap: 8px; padding: 12px 16px; background: var(--bg-surface); border-top: 1px solid var(--border-default); }
.save-bar span { margin-right: auto; color: var(--text-secondary); }
```

规则：

- 切换角色预设时，所有权限回到该角色的默认值；之后单独改动的项标记为「单独开启」或「单独关闭」，并在角色卡片旁显示「已自定义 2 项」。
- 每组标题可以放一个「全部开启」开关，但只作用于本组。
- 危险权限（删除数据、管理成员、恢复历史）在名称后加一行 12px 弱化说明，例如「删除后可在操作记录中恢复」，不用红色警告框。
- 多个成员的权限对比放到单独的「权限总览」页，用紧凑矩阵（行 = 权限，列 = 角色，单元格 = 勾或横线），不放在单个成员的编辑页里。

---

## 4. 微文案去工程黑话

依据：Anthropic frontend-design skill 的写作部分（用用户能懂的话命名，而不是按系统怎么实现来命名）、Apple HIG Writing、NN/g Technical Jargon、Vercel Web Interface Guidelines（错误信息要给出解决办法或下一步）。

### 4.1 六条改写原则

1. **界面只说用户要做的事，不说系统怎么实现。** 分片、断点、网关、解码、延迟、并发、缓存、队列都属于实现细节。只有当用户需要据此做决定时才出现（例如「单个文件最大 200 MB」），而且放在辅助说明里，不放在标题和按钮上。
2. **禁止内部代号和比喻。** 只有开发团队懂的词，一律换成功能本身的名字。判断方法：把这个词拿给一位实际使用者看，他能不能立刻知道点下去会发生什么。
3. **数据库枚举和字段名永远不直接显示。** 所有枚举值通过一张映射表转成界面标签（见 4.3）。映射不到的值显示「未分类」，并把原始值写进控制台日志，不写到界面上。
4. **按钮以动词开头，说明点击后会发生什么。** 「导入文件」「保存修改」「导出选中项」，不用「提交」「确定」「执行」。同一个动作在整个流程中保持同一个名字：按钮叫「发布」，成功提示就叫「已发布」。
5. **空状态告诉用户下一步做什么，错误提示说明发生了什么以及怎么解决。** 空状态 = 一句现状 + 一个主要操作。错误 = 原因 + 解决办法。不道歉、不卖萌、不放性能参数。
6. **删掉多余的修饰和说明。** 不用感叹号，不用「强大」「快速上手」「一键」「智能」这类宣传词，不在标题下重复一遍标题的意思。标签和按钮末尾不加句号。

### 4.2 正反对比词表

| 位置 | 工程化写法 | 改写 | 问题类型 |
|---|---|---|---|
| 导入按钮 / 页面标题 | 分片断点上传，绕过网关大小限制 | **导入文件**；辅助说明写清格式和大小上限 | 实现细节、性能参数当标题 |
| 空状态 | `<5ms` 即时扫描问题雷达 | **还没有发现问题**；说明检查完成后会出现在这里 | 性能参数 + 内部比喻 |
| 功能名 | 只有团队懂的比喻词 | 按实际功能命名，例如 **访问限制**、**操作确认**、**发布前检查** | 内部比喻 |
| 功能名 | 时光机 | **版本历史**；恢复动作叫 **恢复到此版本** | 内部比喻 |
| 页面标题 | 原子权限矩阵 | **成员权限** | 架构术语 |
| 表格单元格 / 筛选项 | `status_pending_review` | **待审核** | 裸数据库枚举 |
| 侧边栏 | ① 总览 … ⑧ 设置，外加术语胶囊 | 去掉编号和胶囊，按业务分组 | 装饰性编号 + 开发术语 |
| 按钮 | 提交 / 执行 / OK | 保存 / 导入 / 导出（写明具体动作） | 动词空泛 |
| 按钮 | 一键智能分析 | 分析 | 宣传词 |
| 导航 | 资产中心 / 资源池 | 用对象本身的名字，例如「文件」「项目」 | 空泛黑话 |
| 导航 | 审计日志 / Audit Trail | 操作记录 | 英文术语直接上屏 |
| 表头 | `item_id` / `updated_at` / `owner_uid` | 编号 / 更新时间 / 负责人 | 字段名上屏 |
| 状态 | `PENDING_REVIEW` / `FAILED` | 待审核 / 失败 | 裸枚举 |
| 空状态 | 暂无数据 | 没有符合条件的条目 · [清除筛选] | 没给出下一步 |
| 加载 | Loading... / 数据拉取中 | 正在加载… | 实现口吻 |
| 成功提示 | 操作成功！ | 已导入 24 个文件 | 没说清结果 |
| 错误提示 | Error 413: Payload Too Large | 文件超过 200 MB，请压缩后再上传 | 只报错因，不给办法 |
| 错误提示 | 网络异常 Exception | 网络连接中断，请检查网络后重试 | 实现细节 |
| 确认框 | 确认执行删除操作？ | 删除这 5 条？删除后可在操作记录中恢复 | 公文腔 |
| 权限 | RBAC 策略 / ACL | 权限 | 架构术语 |
| 单位 | `240000 ms` | `4:00` | 机器单位 |
| 数字 | `12480` | `12,480` | 缺少千分位 |

内部代号的确切含义如果吃不准，先向熟悉业务的人确认，不要猜。无论原意如何，界面上都不能保留原词。

### 4.3 枚举映射表（原生 JS）

```js
// labels.js —— 所有界面展示都经过这里，禁止直接渲染原始枚举
const LABELS = {
  category: {
    docs: "文档",
    media: "媒体",
    // 按实际枚举补全
  },
  status: {
    draft: "草稿",
    pending_review: "待审核",
    approved: "已通过",
    rejected: "已退回",
    processing: "处理中",
    failed: "失败",
  },
};

function label(group, value) {
  const text = LABELS[group]?.[value];
  if (text) return text;
  console.warn("[labels] 未映射的枚举值", group, value);
  return "未分类";
}
```

### 4.4 文案检查方法

重构完成后，在代码里全文搜索以下模式，逐个处理：

- 下划线枚举：`\b[a-z]+_[a-z0-9_]+\b` 出现在 HTML 文本、按钮文字、表格渲染里。
- Emoji：`[\u{1F300}-\u{1FAFF}\u{2600}-\u{27BF}]`。
- 圈号：`[①-⑳]`。
- 性能参数：`\d+\s?(ms|MB|KB|fps)` 出现在标题、按钮、空状态里。
- 内部比喻和架构词：引擎、矩阵、全模态、原子、雷达，以及团队自造的代号。
- 宣传词：一键、智能、极速、强大、赋能。

---

## 5. Prompt / Checklist 片段

以下片段于 2026-12-21 从公开来源摘录，保留英文原文。

### 5.1 Anthropic frontend-design skill

来源：https://github.com/anthropics/skills/tree/main/skills/frontend-design

关于结构元素要表达信息而不是装饰：

> Visual structure is information. Structural devices like outlines, borders, numbering, eyebrows, dividers, labels, etc., encode useful information about the content rather than decorate it. Many generic designs use numbered markers (01 / 02 / 03), but that's only appropriate if the content actually is a sequence — like a stepped process or a timeline. Before adding numbered markers, check the content really is a sequence.

关于生成页面的常见默认特征：

> 4. the SaaS-card kit: content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (rgba(0,0,0,.1)) under each, and gradient washes as decoration;
> 5. template chrome that appears whatever the subject: a tracked-out ALL-CAPS eyebrow label above every heading; meta strings joined with middle dots ('A · B · C'); labels built as 'WORD — fragment' with a spaced em dash; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small data labels; a '→' appended to link and button text.

关于克制：

> Spend your boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief.

关于界面文案：

> Write from the end user's perspective. Name things by what users will understand in simple language, not by how the system is built. A user manages notifications, not webhook config. Describe what something is or does in plain terms rather than selling it. Being specific and legible to new users is always better than being clever.

> Treat failure and emptiness as moments for direction, not mood. Explain what went wrong and how to fix it, in the interface's voice rather than a person's. Errors don't apologize, and they are never vague about what happened. An empty screen is an invitation to act.

### 5.2 unslop skill

来源：https://github.com/heydamir/unslop（Damir Sokolovsky，CC BY 4.0）  
评测：daily.dev《How to make your website not look AI-generated》，2026-12-17，https://daily.dev/blog/how-to-make-website-not-look-ai-generated/

核心理念：

> The difference between slop and craft is where the richness goes. Slop spreads color and effects over the chrome, the backgrounds, buttons, borders and labels. Craft keeps the chrome quiet and puts the richness into one or two moments of content that people remember, like a rendered object, a beautiful chart or an image from the product's world.

颜色：

> In apps and dashboards the backgrounds, surfaces, borders and text stay neutral, the graphite ramp or something just as grey. People look at them for hours and the content has to carry the color.
> Borders are quiet hairlines, the text color of the ramp at 6 to 10% opacity.
> On dark themes depth comes from surface steps and hairlines, not from shadows.

图标：

> Every emoji used as an icon or as decoration in a label becomes a line icon from one set.
> One size and one stroke everywhere, 16 or 18px with a 1.5 stroke.
> Drop icons that add nothing, like an emoji in every card title or before every section label. Categories that need color get a small status dot.

细节：

> Nested radius. An inner radius equals the outer radius minus the padding between them, never less than 4. Controls 8 to 10, cards 12 to 16, panels 14 to 20. Not everything is a pill.
> Counts and meta become quiet text, often mono and muted, instead of glowing pills.

中文界面：

> No italic. CJK fonts have no real italic, so the browser slants the glyphs. Use weight or color.
> Body line height 1.5 to 1.7, a little looser than Latin, because the glyphs fill the whole em box.
> Letter spacing 0 for body and small text.

说明：unslop 给营销页的圆角区间比本手册工具界面更大。后台和数据表按第 2 节的 4/6/8/10 执行；落地页可以略放大，但仍按层级区分，不要全部做成胶囊。

### 5.3 Vercel Web Interface Guidelines 中常用的几条

来源：https://github.com/vercel-labs/web-interface-guidelines

> - `font-variant-numeric: tabular-nums` for number columns/comparisons
> - Large lists (>50 items): virtualize (`virtua`, `content-visibility: auto`)
> - Never `transition: all`—list properties explicitly
> - URL reflects state—filters, tabs, pagination, expanded panels in query params
> - Destructive actions need confirmation modal or undo window—never immediate
> - Specific button labels: "Save API Key" not "Continue"
> - Error messages include fix/next step, not just problem

### 5.4 可直接粘贴给编程 AI 的重构约束头

把方括号换成当前项目的实际情况。

```text
你正在重构一个 [数据表 / 管理后台 / 创作工作台]。界面包含 [筛选、表格、详情、权限，以及可选的画布或预览]。严格遵守以下约束：

【技术栈】
- 按项目现有栈实现。若无现成框架，只用原生 HTML、CSS Variables、Vanilla JS 和 Canvas。不要为了好看引入新的 UI 组件库。
- 所有颜色、间距、字号、圆角、阴影、层级、动效时长都引用 tokens.css 中的 CSS 变量，禁止在组件样式里写一次性的色值或魔法数字。
- 图标使用同一套内联线性 SVG（16px，描边 1.5px，stroke: currentColor）。

【审美方向】
- 浅色工作台用于列表、筛选、权限等管理页面；深色画布（[data-theme="dark-canvas"]）用于预览、波形、时间轴或节点图。
- 中性色为略带暖意的灰阶。强调色只用于品牌标记、当前选中态指示和键盘焦点环，面积控制在界面的几个百分点以内，不做大面积填充。
- 界面的丰富度集中在画布或那一张关键内容上，其余部分保持安静。

【禁止出现的 AI 味特征】
- 任何 Emoji 作为图标或装饰。
- 导航编号（①~⑧、01/02/03）和开发术语胶囊。
- 高饱和彩色药丸 Badge；状态用 6–8px 低饱和圆点加文字表示。
- 跨色相渐变、渐变文字、彩色光晕、彩色阴影、玻璃模糊。
- 同一元素同时使用明显边框和大阴影；阴影只用于浮层。
- 胶囊形按钮和输入框；所有元素同一个圆角；卡片套卡片。
- 标题下方重复标题意思的灰色副标题，全大写加宽字距的小标签，A · B · C 中点串接的元信息。
- 多个色系混用。
- hover 时位移或阴影加深，页面加载时逐块淡入。

【布局】
- 筛选：一行工具栏 = 搜索框 + 3–4 个高频快捷筛选 + 「筛选」按钮；其余条件放入右侧筛选抽屉；已生效条件显示为工具栏下方一行可移除标签；工具栏禁止折行。
- 表格：铺满主区，表头固定，行高 36px，数字列右对齐并使用 tabular-nums，大列表使用虚拟滚动，行内操作 hover 时出现。
- 右侧详情：未选中对象或处于设置、权限等无关页面时宽度为 0；打开后可在 320–520px 间拖拽并记住宽度。
- 画布或时间轴：按需在底部停靠（高度可拖拽），可切换为全宽模式。
- 预览条：需要时放在底部，有对象载入时出现，切换页面不打断预览。
- 权限：角色预设卡片 + 可折叠能力分组 + 每组「已开启 n/m」计数 + 与角色默认值不同的项标注「单独开启 / 单独关闭」+ 权限搜索。

【文案】
- 界面文字面向使用者，描述用户要做的事，不出现实现方式、性能参数、内部代号和比喻。
- 数据库枚举值一律通过映射表转换为界面标签，禁止直接显示原始值。
- 按钮以动词开头并写明动作：「导入文件」「保存修改」「导出选中项」。
- 空状态说明现状并给出下一步操作；错误提示说明原因和解决办法。
- 不用感叹号，不用「一键」「智能」等宣传词，标签和按钮末尾不加句号。

【质量底线】
- 正文和辅助文字对比度不低于 4.5:1；键盘焦点使用 :focus-visible 显示 2px 焦点环；遵守 prefers-reduced-motion。
- 筛选、排序、视图和面板开关状态写入 URL 查询参数。
- 删除等不可逆操作需要确认或提供撤销。

【工作方式】
- 按顺序处理：文案 → 间距 → 颜色 → 图标 → 字体 → 布局 → 细节。
- 不改变现有功能和数据，只改呈现方式、布局和文案。拿不准的内部术语含义先列出来询问，不要猜。
- 每完成一个页面，对照手册第 6 节的自检清单逐项检查，并截图对比修改前后。
```

---

## 6. 附录

### 6.1 交付前自检清单

- [ ] 界面中没有任何 Emoji、圈号编号、术语胶囊
- [ ] 所有图标来自同一套线性 SVG，16px，描边 1.5px
- [ ] 背景、表面、边框、文字全部来自同一条中性灰阶
- [ ] 强调色只出现在品牌标记、选中指示和焦点环
- [ ] 没有跨色相渐变、发光、彩色阴影
- [ ] 平面分区只用 1px 发丝线或表面色阶，阴影只用于浮层
- [ ] 圆角按层级：小控件 4px，按钮和输入框 6px，面板 8px，浮层 10px
- [ ] 没有卡片套卡片，表格直接铺在页面上
- [ ] 状态使用圆点加文字，没有高饱和药丸
- [ ] 所有数字列、计数、时长、时间码使用 tabular-nums
- [ ] 间距全部落在 4px 网格上
- [ ] 筛选工具栏只有一行，低频条件在抽屉里，已选条件以标签显示
- [ ] 未选中对象和无关页面上，右侧详情宽度为 0
- [ ] 画布或时间轴按需展开，可拖拽调整大小，可进入全宽模式
- [ ] 权限页先显示角色预设，权限按分组折叠
- [ ] 界面上没有实现细节、性能参数、内部比喻和原始枚举值
- [ ] 按钮以动词开头，空状态和错误提示给出下一步
- [ ] hover、选中、键盘焦点三种状态可以区分
- [ ] 大列表使用虚拟滚动，滚动流畅

### 6.2 参考来源

- Anthropic frontend-design skill：https://github.com/anthropics/skills/tree/main/skills/frontend-design
- unslop skill（Damir Sokolovsky，CC BY 4.0）：https://github.com/heydamir/unslop
- daily.dev：How to make your website not look AI-generated（2026-12-17）：https://daily.dev/blog/how-to-make-website-not-look-ai-generated/
- Design Slop Cop：https://github.com/AdrianKrebs/design-slop-cop
- Vercel Web Interface Guidelines：https://github.com/vercel-labs/web-interface-guidelines
- Impeccable：https://impeccable.style/ 与 https://github.com/pbakaus/impeccable
- Linear：How we redesigned the Linear UI：https://linear.app/now/how-we-redesigned-the-linear-ui
- Vercel Geist Colors：https://vercel.com/geist/colors
- Apple Human Interface Guidelines · Writing：https://developer.apple.com/design/human-interface-guidelines/writing
- NN/g · Technical Jargon：https://www.nngroup.com/articles/technical-jargon/
- NN/g · Progressive Disclosure：https://www.nngroup.com/articles/progressive-disclosure/
