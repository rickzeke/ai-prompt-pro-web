# AI提示词优化工具 - 垂直职业版

## 1. Project Overview

- **Project Name:** AI Prompt Pro - 职业提示词优化器
- **Type:** Single-page Web Application (纯前端单HTML)
- **Core Functionality:** 针对医生、教师、电商文案、程序员等专业用户，将原始需求智能优化为专业AI提示词
- **Target Users:** 医生、教师、电商文案、程序员等需要专业AI提示词的专业人士

## 2. UI/UX Specification

### Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│  Header: Logo + Title                                       │
├─────────────────────────────────────────────────────────────┤
│  Profession Selector (职业选择卡片)                         │
│  [医生] [教师] [电商] [程序员] [更多+]                       │
├──────────────────────────┬──────────────────────────────────┤
│  Input Panel             │  Output Panel                    │
│  ┌────────────────────┐  │  ┌────────────────────────────┐  │
│  │ 原始需求输入        │  │  │ 优化后提示词              │  │
│  │                    │  │  │                            │  │
│  │                    │  │  │                            │  │
│  └────────────────────┘  │  └────────────────────────────┘  │
│  [优化提示词]按钮        │  [复制] [导出] [清空]             │
├──────────────────────────┴──────────────────────────────────┤
│  Template Library (提示词模板库)                            │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                        │
│  │ 模板1   │ │ 模板2   │ │ 模板3   │                        │
│  └─────────┘ └─────────┘ └─────────┘                        │
├─────────────────────────────────────────────────────────────┤
│  Footer: Copyright + Version                                │
└─────────────────────────────────────────────────────────────┘
```

### Responsive Breakpoints
- **Desktop:** > 1024px (双栏布局)
- **Tablet:** 768px - 1024px (双栏紧凑)
- **Mobile:** < 768px (单栏堆叠)

### Visual Design

#### Color Palette (深色主题)
- **Background Primary:** #0d1117 (深空黑)
- **Background Secondary:** #161b22 (卡片背景)
- **Background Tertiary:** #21262d (输入区域)
- **Accent Primary:** #58a6ff (科技蓝 - 主按钮)
- **Accent Secondary:** #238636 (成功绿 - 复制成功)
- **Accent Tertiary:** #f78166 (珊瑚橙 - 强调)
- **Text Primary:** #e6edf3 (主文字)
- **Text Secondary:** #8b949e (次要文字)
- **Border:** #30363d (边框)
- **Gradient Accent:** linear-gradient(135deg, #667eea 0%, #764ba2 100%)

#### Typography
- **Font Family:** 'Noto Sans SC', 'SF Pro Display', -apple-system, sans-serif
- **Heading 1:** 28px, font-weight: 700
- **Heading 2:** 20px, font-weight: 600
- **Body:** 15px, font-weight: 400
- **Code/Prompt:** 'JetBrains Mono', 'Fira Code', monospace, 14px

#### Spacing System
- **Base unit:** 8px
- **Container padding:** 24px (desktop), 16px (mobile)
- **Card padding:** 20px
- **Element gap:** 16px
- **Section gap:** 32px

#### Visual Effects
- **Card shadow:** 0 8px 32px rgba(0, 0, 0, 0.4)
- **Glow effect:** 0 0 20px rgba(88, 166, 255, 0.3)
- **Border radius:** 12px (cards), 8px (buttons), 6px (inputs)
- **Transitions:** all 0.3s cubic-bezier(0.4, 0, 0.2, 1)

### Components

#### 1. Profession Selector (职业选择)
- 4个主要职业卡片 + 1个"更多"按钮
- 选中状态: 边框高亮 + 背景渐变
- Hover状态: 轻微上浮 + 发光效果
- 职业图标使用emoji

#### 2. Input Panel
- **Title:** "描述您的需求"
- **Textarea:** 多行输入框，带placeholder提示
- **Character counter:** 显示字符数
- **Optimize Button:** 主按钮，带loading状态

#### 3. Output Panel
- **Title:** "优化后的提示词"
- **Code block:** 带语法高亮风格的显示区域
- **Action buttons:** 复制(icon)、导出(icon)、清空(icon)
- **Copy feedback:** 按钮变为绿色，显示"已复制!"

#### 4. Template Library
- 可折叠面板
- 3列网格显示(桌面)，2列(平板)，1列(手机)
- 每个模板卡片: 标题 + 描述 + 使用按钮

## 3. Functionality Specification

### Core Features

#### F1: 职业选择
- **职业列表:**
  - 👨‍⚕️ 医生 - 医学术语、病历分析、诊疗建议
  - 👩‍🏫 教师 - 教案设计、作业批改、学习评估
  - 🛒 电商 - 商品文案、营销话术、店铺运营
  - 💻 程序员 - 代码注释、技术文档、Bug修复
  - 📊 金融 - 投资分析、风险评估、报告撰写
  - ✍️ 写作 - 文章创作、内容润色、灵感激发

#### F2: 需求输入
- 多行文本输入
- 最大字符数: 2000
- 实时字符计数
- localStorage自动保存草稿(每3秒)

#### F3: AI优化提示词
- **优化策略:**
  - 添加角色定义(Role)
  - 明确任务目标(Task)
  - 设定输出格式(Output Format)
  - 添加约束条件(Constraints)
  - 提供示例(Few-shot)
- **模拟API调用:** 展示优化过程(1.5秒延迟模拟)
- **优化结果:** 结构化专业提示词

#### F4: 一键复制/导出
- **复制:** Clipboard API，一键复制到剪贴板
- **导出:** 下载为 .txt 文件
- **清空:** 重置输出区域

#### F5: 提示词模板库
- 每个职业3-5个预设模板
- 点击模板自动填充输入框
- 模板可预览

### User Interactions

1. **选择职业** → 职业卡片高亮，显示职业说明
2. **输入需求** → 实时显示字符数，自动保存草稿
3. **点击优化** → 显示loading动画 → 输出优化结果
4. **复制提示词** → 复制成功提示(2秒后恢复)
5. **导出文件** → 触发文件下载
6. **使用模板** → 模板内容填充输入框

### Data Handling

- **localStorage keys:**
  - `promptpro_profession`: 当前选择职业
  - `promptpro_input`: 输入框草稿
  - `promptpro_output`: 上次输出(可选保存)

### Edge Cases

- 输入为空时禁用优化按钮
- 输入超2000字符时提示
- 复制失败时显示错误提示
- 页面刷新后恢复草稿

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] 深色主题正确应用(#0d1117背景)
- [ ] 职业卡片有选中/未选中状态区分
- [ ] 优化按钮有hover/active/loading状态
- [ ] 输出区域代码块样式清晰
- [ ] 响应式布局在3个断点正常工作

### Functional Checkpoints
- [ ] 选择职业后高亮显示
- [ ] 输入文字时字符计数更新
- [ ] 刷新页面后草稿自动恢复
- [ ] 点击优化显示加载动画并输出结果
- [ ] 复制功能正常工作并有反馈
- [ ] 导出功能下载.txt文件
- [ ] 模板点击后填充输入框

### Performance
- [ ] 首屏加载 < 2秒
- [ ] 无控制台错误
- [ ] 动画流畅(60fps)
