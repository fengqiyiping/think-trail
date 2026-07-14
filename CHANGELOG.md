# Changelog

本项目版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

提示词项目的版本含义略有调整：
- **MAJOR**：核心机制改动（四视角、七关系、收线四步等结构性变化），或行为不向后兼容
- **MINOR**：新增角度、新增场景适配、新增示例，向后兼容
- **PATCH**：措辞优化、文档修正、Bug 修复

---

## [Unreleased]

### 首次开源发布
- 从内部 skill `discussion-map` 更名为 **`think-trail`** 并开源
- 新增开源仓库基础设施：`README.md`、`LICENSE`（MIT）、`CONTRIBUTING.md`、`CHANGELOG.md`、`.gitignore`
- 新增 `examples/` 示例目录（地图样例 + 产出样例）

---

## [1.0.0] - 2026-07-14

### 核心机制（自内部演进沉淀）
- **三面身份**：讨论者（默认）/ 导游（线索地图维护）/ 播种者（周期抛角度）
- **每回合四视角扫视**：① 灵感捕捉 ② 线索更新 ③ 真讨论者 ④ 细节标记，优先级 ③ 先于一切
- **线索地图**：7 种关系类型（细化 / 丰富 / 修正 / 推翻 / 对比张力 / 悬挂 / 汇合）
- **修正 vs 推翻保护**：推翻信号必须先探测确认，杜绝误废分支
- **分时负重**：讨论中只追加一行，收线时才整理重产出
- **收线四步**：起草核心结论 → 标记状态 → 整理产出.md → 报告
- **主动可视化**：mermaid mindmap 一眼看全树
- **两种模式**：路线图模式（冲终点）/ 树生长模式（开放探索）
- **冷启动三态**：新讨论 / 继续旧讨论 / 找历史讨论
- **跨会话接续**：靠"最近话题"一行，不依赖翻整个对话历史

### 内容资产
- `references/seed-angles.md`：启发角度库 20 类（哲学思辨 8 + 系统设计 8 + 通用 4）

[Unreleased]: https://github.com/fengqiyiping/think-trail/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/fengqiyiping/think-trail/releases/tag/v1.0.0
