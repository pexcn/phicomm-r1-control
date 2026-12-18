# AGENTS.md

## 项目约定

- 使用中文沟通，说明结论、验证结果和实际限制。遇到 Review 先核对代码，再判断是否修复。
- 用户要求先讨论或先预览时，不修改代码。其他已授权工作持续完成，避免反复确认。
- 代码改动统一在 master 主分支进行；按用途拆分提交，验证后提交并 push。
- Git 作者使用 Codex <codex@openai.com>，提交人使用 pexcn <pexcn97@gmail.com>。提交标题简短，正文适当换行，每行不超过 72 字符。
- 优先最小改动，避免无关重构。删除代码、文件或依赖前检查引用和用途。
- 测试只在必要时添加，仅保留关键回归测试；文档只在行为、使用方式或维护信息变化时更新。

- 原作者参考版位于 upstream/；涉及它的改动先阅读 upstream/AGENTS.md 和 upstream/README.md，按快照与补丁流程同步，不做全量格式化或重命名。

## 按任务自动选用工具

- 跨文件追踪调用链、模块依赖或评估改动影响时，优先用 CodeGraph 定位，再阅读源码。简单改动直接读相关文件。
- 新增或调整页面、布局、交互、动效或视觉样式时，先读 UI UX Pro Max 的 `SKILL.md`，按需检索设计建议。沿用 Vue 3、Material Web 和现有主题，优先复用 `src/material.css` 与 `src/lib/color-schemes.ts`。用 Playwright 验证受影响的桌面和移动布局、深浅色、键盘与触控交互。
- 对比原作者公开网页时，用浏览器开发者工具或 Playwright 核对资源、交互与协议，结合 `upstream/` 快照和 `docs/` 记录说明版本差异，区分实测行为与推断。
- 分析用户提供的 APK 时，用 JADX 查看 Java 逻辑，用 Apktool 核对清单、资源和 smali。涉及原生库时，用 REA 和 Ghidra 追踪函数，用 Craft Anything 辅助识别文件或交叉验证。
- 优先调用已注册的 MCP。未注册时，使用本地 CLI 或技能文件。工具缺失时选用可用的替代方案，并说明未能验证的部分。
