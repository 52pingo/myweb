# CLAUDE.md — 个人网站开发工作流

## 项目信息

- **项目名称**: 52p 个人网站
- **技术栈**: 纯前端静态站点 (HTML + CSS + JS)
- **部署目标**: 待定 (Nginx / GitHub Pages / Vercel)
- **设计定位**: 个人品牌展示，创意交互体验

## 项目结构

```
myweb/
├── index.html          # 主页面
├── css/                # 样式文件
├── js/                 # 脚本文件
├── assets/             # 图片/字体/静态资源
├── codepen/            # 组件库（归档复用组件）
└── CLAUDE.md           # 项目指令
```

## 技能自动调用规则

处理前端/设计/UI 任务时，**必须**按工作流顺序检查并调用匹配的 Skill。

### 工作流阶段

```
需求理解 → 设计策略 → 参考检索 → 构建实现 → 微交互打磨 → 去AI化 → 组件归档
```

### 阶段 → Skill 映射表

| 阶段 | 触发条件 | 必须调用的 Skill |
|------|---------|-----------------|
| **1. 需求理解** | 用户描述模糊（"好看""高级""大气""丝滑"） | `creative-direction` |
| **2. 设计策略** | 需要配色/字体/布局/动画风格决策 | `creative-direction` |
| **3. 参考检索** | 需要外部灵感、对标竞品、找参考 | `inspiration-scout` |
| **4. 构建实现** | 任何网页/组件/页面构建任务 | `frontend-design-cocoloop` |
| **4b. 3D/WebGL** | Three.js、Shader、WebGL、Canvas 3D | `algorithmic-art` |
| **4c. 滚动动画** | GSAP、ScrollTrigger、Lenis 滚动 | `gsap-scroll-master` |
| **4d. 静态视觉** | 海报、Banner、封面图、品牌 VI | `canvas-design` |
| **5. 微交互** | hover、点击、过渡、加载态、光标 | `micro-interactions` |
| **6. 去AI化** | 组件完成后检查、或用户要求"去AI味" | `anti-ai-design` |
| **7. 组件归档** | 新组件完成、或用户提及 codepen/组件库 | `my-codepen` |

### 强制规则

1. **阶段 1-2 必须最先执行**：任何设计任务开始前，先调用 `creative-direction` 将用户意图转化为具体设计指令
2. **阶段 4 是核心构建**：`frontend-design-cocoloop` 是 production-grade 前端构建的主 skill
3. **阶段 4b-4d 按技术栈选择**：3D/WebGL 用 `algorithmic-art`，滚动动效用 `gsap-scroll-master`，静态视觉用 `canvas-design`
4. **阶段 5 不能省略**：组件功能完成后必须调用 `micro-interactions` 打磨细节
5. **阶段 6 默认执行**：UI 完成后调用 `anti-ai-design` 检查并消除 AI 痕迹
6. **阶段 7 在任务结束时执行**：新组件完成后归档到 `myweb/codepen/`

### 个人网站特有规则

- 所有组件归档到 `myweb/codepen/` 下
- 图片资源优先放到 `myweb/assets/` 本地管理
- 国内网络环境，避免使用 Unsplash/Google Fonts 等被墙 CDN
- 字体方案优先考虑：系统字体栈 或 本地托管的中文字体
- 组件文档同步更新到 `.claude/skills/my_codepen.md`（全局组件库）
- 网站整体风格需统一，新组件需与已有效果协调

### 设计原则

- **性能优先**：静态站点，无框架依赖，首屏加载 < 2s
- **渐进增强**：核心内容不依赖 JS，交互层用 JS 增强
- **响应式**：Desktop-first，但确保 Mobile 可用
- **可访问性**：语义化 HTML，合理的 focus 样式
