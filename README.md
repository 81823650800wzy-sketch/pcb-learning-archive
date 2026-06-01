# PCB Designer — AI 辅助 PCB 设计学习归档

> 实验日期: 2026-06-01 | 状态: 已归档 | 结论: 未达生产级预期

## 这是什么

一次关于"用 AI Agent 自动完成 PCB 设计全流程"的实验记录。

从自然语言（中文）输入 `"基于 STM32F103C8T6，自动绘制桌面控制系统原理图"` 开始，
经历 5 级 Agent Pipeline (规划→原理图→审查→布局→制造)，最终完成了：
- ✅ 模块化设计规格生成
- ✅ KiCad 原理图自动生成 (26 个元件)
- ✅ 8 规则设计审查
- ⚠️ 部分 LCSC 元件导入
- ❌ PCB 布局布线 (未执行)
- ❌ 制造文件导出 (未执行)

## 核心发现

AI 在"模板化原理图拼装"这一步可行，但离生产级设计差距很大。
详见 [LEARNING_SUMMARY.md](LEARNING_SUMMARY.md)。

## 文件说明

| 文件 | 说明 |
|------|------|
| LEARNING_SUMMARY.md | 完整学习总结 |
| SKILL_pcb-designer.md | pcb-designer 技能定义 |
| SKILL_kicad.md | kicad IPC 技能定义 |
| spec.json | 桌面控制系统设计规格 |
| task.yaml | 项目组件清单 |
| design_review.md | 8 规则审查报告 |
| desktop-control-system.kicad_sch | 生成的 KiCad 原理图 |
| habits_config.yaml | 设计习惯配置 |
| CLAUDE_before_cleanup.md | 清理前的 CLAUDE.md |

## 关键教训

1. 工具链碎片化 (kicad-sch-api ≠ kipy ≠ kcaa MCP)
2. 符号库/模板库覆盖面不足
3. MCP 稳定性依赖 KiCad GUI
4. 设计审查仅表面检查，无电气验证
5. easyeda2kicad API 不稳定

## 后续建议

等 KiCad 11 headless API 成熟后重启此方向。
