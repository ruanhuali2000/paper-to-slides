# Paper-to-Slides Skill 问题清单

> 评分：**95 / 100**  
> 上次审查：2026-03-29（第三轮，补充引用格式规范）

---

## ✅ 已修复

| # | 严重度 | 问题概述 | 修复位置 |
|---|--------|----------|----------|
| P1 | 🔴 | Step 2 风格选项展示不完整 | Workflow Step 2 已改为"推断+4推荐+提示可查全部" |
| P2 | 🔴 | 内容密度规则与视觉设计幻灯片冲突 | Content quality standards 已加豁免说明 |
| P3 | 🔴 | qa-box 数量要求矛盾（2 vs 3+） | Content mapping B.8 和 checklist 均统一为 3+ |
| P4 | 🟡 | storageKey slug 无生成规则 | Pre-delivery checklist 已补充 slug 生成规则 |
| P5 | 🟡 | SVG 模型图缺尺寸/字号规范 | Model diagram 节已加 viewBox / font-size 规范（原则 0） |
| P6 | 🟡 | marker id 警告位置太靠后 | Model diagram 节顶部已加 ⚠️ 提醒 |
| P7 | 🟡 | C 模式只能选一次风格 | Step 1 C 描述已改为两轮询问（先汇报版，再速读版） |
| P8 | 🟢 | Reading guide 行号过时 | 已改为 section 名称引用 |
| N1 | 🔴 | 英文文献作者名被翻译为中文 | System prompt 已加 Author names 规则；Common mistakes #10 |
| N2 | 🔴 | 数据表页内容溢出页面边界 | Content quality standards 已加"Slide overflow prevention"规则；Common mistakes #12 |
| N3 | 🔴 | `.qa-q`/`.qa-a` flex 布局遇 `<strong>` 跑版 | Common mistakes #11（正确做法：position:relative + padding-left + ::before） |
| N4 | 🔴 | 引用格式错误（叙述式 vs 括号式混用） | Content mapping A Citations 已加叙述/括号式说明；Common mistakes #13 |

---

## 🟢 轻微问题（未修复，低优先级）

### P9｜`.quote-box` 保留了 `font-style: italic` 斜体

**现状**  
`.quote-box` CSS 中有 `font-style: italic`，引用框内文字全部斜体。对中文来说斜体可读性差，且与"手绘字不倾斜"的审美取向不一致。

**建议的解决方案**  
将 `.quote-box` 的 `font-style: italic` 改为 `font-style: normal`，用 `border-left` 颜色和背景色本身区分引用，不依赖倾斜表达语气。

---

## 汇总

| # | 严重度 | 问题概述 | 状态 |
|---|--------|----------|------|
| P1 | 🔴 | Step 2 风格选项展示不完整 | ✅ 已修复 |
| P2 | 🔴 | 内容密度规则与视觉设计幻灯片冲突 | ✅ 已修复 |
| P3 | 🔴 | qa-box 数量要求矛盾（2 vs 3+） | ✅ 已修复 |
| P4 | 🟡 | storageKey slug 无生成规则 | ✅ 已修复 |
| P5 | 🟡 | SVG 模型图缺尺寸/字号规范 | ✅ 已修复 |
| P6 | 🟡 | marker id 警告位置太靠后 | ✅ 已修复 |
| P7 | 🟡 | C 模式只能选一次风格 | ✅ 已修复 |
| P8 | 🟢 | Reading guide 行号过时 | ✅ 已修复 |
| P9 | 🟢 | quote-box 中文斜体可读性差 | ⏳ 待修复 |
| N1 | 🔴 | 英文作者名被译为中文 | ✅ 已修复 |
| N2 | 🔴 | 数据表页内容溢出页面 | ✅ 已修复 |
| N3 | 🔴 | qa-box flex 布局遇 strong 跑版 | ✅ 已修复 |
| N4 | 🔴 | 引用格式错误（叙述式 vs 括号式混用） | ✅ 已修复 |
