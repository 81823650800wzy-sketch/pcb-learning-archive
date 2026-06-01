# PCB Designer — AI 辅助 PCB 设计学习阶段总结

> **日期**: 2026-06-01
> **阶段**: 实验性学习 (未达预期，归档后清理)
> **目的**: 记录 AI 辅助 PCB 设计的完整尝试过程，供后续重新录入或其它 AI 学习参考

---

## 一、背景与目标

尝试使用 Claude Code 的 Agent + Skill 体系，基于自然语言描述自动生成 PCB 原理图和完整设计。

### 初始设想
- 用户用中文描述需求（如 "基于 STM32F103C8T6 的桌面控制系统"）
- AI 自动规划电路模块 → 生成原理图 → 设计审查 → PCB 布局 → 制造文件导出

### 实际尝试
输入：`"基于 STM32F103C8T6，自动绘制桌面控制系统原理图"`

---

## 二、架构设计

### Agent Pipeline (5 级流水线)

```
用户自然语言需求
  │
  ▼
┌─────────────────────┐
│ 1. PlannerAgent      │  NL → spec JSON 模块识别
│    scripts/planner.py │  关键词匹配 + 模板生成
└──────────┬──────────┘
           │ spec.json
           ▼
┌─────────────────────┐
│ 2. SchematicAgent    │  spec → .kicad_sch 原理图
│    scripts/builder.py │  kicad-sch-api 组件放置+连线
│    + easyeda_import   │  easyeda2kicad LCSC 元件导入
└──────────┬──────────┘
           │ .kicad_sch + 符号库
           ▼
┌─────────────────────┐
│ 3. ReviewAgent       │  8条规则自动审查
│ design_review.py     │  退耦/复位/BOOT/USB/晶振/LDO/LED/SWD
└──────────┬──────────┘
           │ review 通过
           ▼
┌─────────────────────┐
│ 4. PCBLayoutAgent    │  PCB 布局布线
│    kcaa MCP + kipy   │  (未实际执行)
└──────────┬──────────┘
           │ .kicad_pcb
           ▼
┌─────────────────────┐
│ 5. ManufacturingAgent│  JLCPCB 制造文件导出
│    BOM + CPL + Gerber│  (未实际执行)
└─────────────────────┘
```

### 技能组织结构

```
~/.claude/skills/
├── pcb-designer/          → /d/pcb-designer/ (symlink, 53MB, 244 文件)
│   ├── SKILL.md            # 技能定义 + 工作流说明
│   ├── scripts/
│   │   ├── planner.py      # NL→spec 规划器
│   │   ├── builder.py      # spec→.kicad_sch 生成器
│   │   ├── easyeda_import.py # LCSC 元件导入
│   │   ├── design_review.py  # 8 规则设计审查
│   │   ├── validator.py      # 自检 (未用)
│   │   ├── fixer.py          # LCSC 修复 (未用)
│   │   ├── manufacturing_check.py # 制造检查 (未用)
│   │   ├── bom_exporter.py   # BOM 导出 (未用)
│   │   ├── lcsc_api.py       # LCSC API (未用)
│   │   └── detect_kicad.py   # KiCad 环境检测
│   ├── templates/
│   │   ├── power_supply.py   # LDO/USB 电源模板
│   │   └── mcu_minimal.py    # STM32/ESP32 最小系统模板
│   ├── symbols/              # 自定义符号库
│   │   ├── MCU_STM32.kicad_sym
│   │   ├── Connector.kicad_sym
│   │   ├── Regulator_Linear.kicad_sym
│   │   ├── Device.kicad_sym
│   │   └── Controller.kicad_sym
│   └── memory/
│       └── global.yaml       # 用户习惯/元件清单
│
├── kicad/                    # KiCad IPC API 技能 (7 文件, 88KB)
│   ├── SKILL.md              # kipy API 完整参考
│   └── scripts/
│       ├── kicad_connect.py
│       ├── pcb_create.py
│       ├── pcb_modify.py
│       ├── pcb_read.py
│       ├── project_ops.py
│       └── export_ops.py
```

---

## 三、实际执行结果

### ✅ 成功部分

| 步骤 | 状态 | 详情 |
|------|------|------|
| PlannerAgent | ✅ | 成功从中文需求识别 5 个模块 (power/mcu/comm/actuator/connector) |
| Spec 生成 | ✅ | spec.json 格式验证通过，26 个组件完整规划 |
| Builder 生成 | ✅ | 生成 .kicad_sch (KiCad V9 格式)，26 个元件 + 45 条连线 + 12 个标签 |
| LCSC 导入 | ⚠️ 部分 | 4+5 个关键元件导入成功，3 个失败 (API 不可用/料号过期) |
| Design Review | ⚠️ 需修复 | 解析器正则不匹配 KiCad V9 格式，修复后 5 PASS / 3 WARN / 0 ERR |
| KiCad 安装 | ✅ | winget 安装 10.0.3 成功 (需机器级安装) |
| eeschema 打开 | ✅ | 成功启动 KiCad 打开原理图 |

### ❌ 未完成部分

| 步骤 | 原因 |
|------|------|
| PCB Layout (Step 4) | 需要 kcaa MCP 服务运行 + KiCad GUI IPC |
| 制造导出 (Step 5) | 依赖 PCB Layout 完成 |
| 元件符号精确匹配 | easyeda2kicad API 不稳定，部分 LCSC 编号失效 |
| 完整连线验证 | builder.py 只做模块级放置，模块间互联需手动 |

### ⚠️ builder.py 的局限

1. **符号库不完整**: 只有 5 个自定义符号库，缺少大量常用元件
2. **连接器数量限制**: 仅支持 1x02/1x04 排针 (1x08 不存在)
3. **模块间不互联**: 各模块独立放置，MCU 到 USB、LED 到 MCU 的连线需手动
4. **无差分对/阻抗**: 不支持高速信号设计
5. **单页布局**: 无多页层次化原理图支持

### ⚠️ design_review.py 的局限

1. **解析器脆弱**: 简单正则解析 S-expression，KiCad 版本格式变化即失效
2. **无语义分析**: 只做文本匹配，不检查实际电路连接
3. **假阳性**: 电路存在但标签缺失时报 WARNING（实际功能正常）

---

## 四、关键技术发现

### 1. KiCad 自动化分层

```
Level 1: kicad-cli (命令行) — 无 GUI 也可用
  ├── 导出 Gerber/Drill/BOM
  └── DRC/ERC 检查

Level 2: kipy IPC (Python API) — 需要 KiCad GUI 运行
  ├── 读写 PCB 布局
  ├── 放置/移动元件
  └── 创建走线/过孔

Level 3: kicad-sch-api (第三方库) — 独立于 KiCad 进程
  └── 创建/编辑原理图 (纯 Python)

Level 4: kcaa MCP (MCP 服务器) — 封装 kipy + kicad-cli
  └── 高层抽象，适合 AI Agent 调用
```

### 2. KiCad 版本兼容性

- KiCad V9 格式与 V8/V7 的 S-expression 结构有差异
- `design_review.py` 的正则解析器需要适配不同版本的属性块格式
- kipy API 在 KiCad 10 和 11 之间有 breaking changes

### 3. LCSC/JLCPCB 生态

- easyeda2kicad 依赖 EasyEDA API，部分料号会失效
- JLCPCB 基础库 (Basic) vs 扩展库 (Extended) 影响贴片成本
- LCSC 料号需要定期验证有效性

### 4. 桌面控制系统项目 BOM (实际生成)

| 位号 | 元件 | 封装 | LCSC |
|------|------|------|------|
| U1 | AMS1117-3.3 | SOT-223 | C6186 |
| U2 | STM32F103C8T6 | LQFP-48 | C8304 |
| Y1 | 8MHz Crystal | HC-49S | C12674 |
| J3 | USB-C Receptacle | USB-C-16 | C165678 |
| C1,C2,C20 | 10µF | 0805 | C15850 |
| C3,C10-C13,C40 | 100nF | 0603 | C307331 |
| C30,C31 | 22pF NP0 | 0603 | C16576 |
| R1,R2 | 10kΩ | 0603 | C17497 |
| R50-R52 | 1kΩ | 0603 | C17480 |
| D1-D3 | LED Red | 0603 | C72038 |
| SW1 | Tactile Switch | 3×6×2.5mm | C14507 |
| J2,J4 | Pin Header 1×4 | 2.54mm | C16054 |

---

## 五、为何"未达预期"

### 根本原因分析

1. **AI Agent 无法替代硬件工程师的判断**
   - 电路设计需要权衡数模混合、EMC、热管理、成本等多维因素
   - 当前 pipeline 只能做模板化拼装，无真正的设计智能

2. **工具链碎片化严重**
   - kicad-sch-api (第三方) ≠ kipy (官方) ≠ kcaa MCP (封装层)
   - 每层有各自的兼容性问题和版本要求
   - 三个 Python 包之间无统一抽象

3. **MCP 依赖高但稳定性差**
   - kcaa MCP 需要 KiCad GUI 运行 + IPC 连接
   - 无头环境不可用 (KiCad 11 才能 headless API server)
   - 连接失败时无优雅降级

4. **模板库覆盖面太窄**
   - 仅 2 个 MCU 模板 (stm32f103_minimal, esp32c3_minimal)
   - 仅 1 个电源模板 (ldo_3v3)
   - 无传感器/执行器/通信芯片的模板

5. **设计审查是玩具级别**
   - 8 条规则只能做存在性检查
   - 无法验证电气连接正确性
   - 无 ERC/DRC 集成

### 如果重新设计

1. **用 kicad-cli + ERC/DRC 代替自建审查**
2. **模板系统改为可组合的电路片段 (snippets)**
3. **优先保证 kicad-cli 无头路径，MCP/GUI 作为增强**
4. **LCSC 元件库预缓存到本地数据库，避免 API 依赖**
5. **分阶段交付**: 先保证最小可用原理图，再逐步增强

---

## 六、清理清单

执行以下清理操作后，本学习包即为完整归档：

- [ ] 删除 `~/.claude/skills/pcb-designer` symlink
- [ ] 删除 `~/.claude/skills/kicad/` 目录
- [ ] 删除 `/d/pcb-designer/` 完整目录 (53MB)
- [ ] 清理 `~/CLAUDE.md` 中的 PCB/KiCad 相关条目
- [ ] 清理 `~/.claude/projects/C--Users-37682/memory/` 中的 PCB 相关记忆
- [ ] 卸载 KiCad (可选) 或保留 `C:\Program Files\KiCad\10.0\`

---

## 七、文件清单 (归档)

```
LEARNING_SUMMARY.md          ← 本文件
spec.json                    ← 设计规格 (桌面控制系统)
task.yaml                    ← 项目清单 + 完整组件列表
design_review.md             ← 8 规则审查报告
desktop-control-system.kicad_sch  ← 生成的原理图 (KiCad V9)
SKILL_pcb-designer.md        ← pcb-designer 技能定义 (原 SKILL.md)
SKILL_kicad.md               ← kicad 技能定义 (原 SKILL.md)
scripts/                     ← 完整脚本目录
templates/                   ← 电路模板
symbols/                     ← 自定义符号库
```

---

> **结论**: 当前 AI 辅助 PCB 设计在"自然语言→模板化原理图"这一步是可行的，但离"生产级 PCB 设计"差距巨大。Pipeline 架构思路正确，但实现需要更扎实的工具链基础和更丰富的模板库。建议等 KiCad 11 headless API 成熟后再重启此方向。
