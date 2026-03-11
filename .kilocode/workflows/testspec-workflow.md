TestSpec 完整测试工作流 - 从需求到归档的一站式测试流程。

**输入**：可选择指定变更名称（例如，`/testspec:workflow user-login`）。如果省略，将在第一步询问。

**流程概览**

```
1. 新建测试工作 → 创建变更目录和 proposal.md
   ↓ [确认继续]
2. 需求分析 → 生成 requirements-analysis.md
   ↓ [确认继续]
3. 编写测试点 → 生成 specs/testpoints.md
   ↓ [确认继续]
4. 生成测试用例 → 导出 Excel/XMind 到 artifacts/
   ↓ [用户执行测试并填写结果]
5. 生成测试报告 → 生成 report.md
   ↓ [确认继续]
6. 归档测试工作 → 移动到 archive/
```

---

## 步骤 1：新建测试工作

**目标**：创建测试变更目录并编写测试提案

### 执行

1. **确定变更名**
   - 如果用户已提供，使用该名称
   - 否则询问："您想要测试什么功能或模块？"
   - 将名称规范为 kebab-case（如：`user-login`）

2. **创建目录结构**
   ```bash
   mkdir -p testspec/changes/<name>/specs
   mkdir -p testspec/changes/<name>/artifacts
   ```

3. **编写 proposal.md**

   在 `testspec/changes/<name>/proposal.md` 创建：

   ```markdown
   # 测试提案：<标题>

   ## 被测对象
   - 功能/模块/版本：（简要描述）
   - 关联需求或 OpenSpec：（如有）路径或链接

   ## 测试目标
   - 为什么做这次测试（发布前验证、回归、新功能等）
   - 期望达成的结果（如：核心流程覆盖、接口契约验证）

   ## 范围概要
   - 在范围内：（一两句话）
   - 不在范围内：（如有）
   ```

### 输出

```
## ✓ 步骤 1 完成：测试工作已创建

**变更：** <name>
**位置：** testspec/changes/<name>/

### 已创建
- proposal.md（测试提案）
- specs/（测试点目录）
- artifacts/（产物目录）
```

### 确认继续

使用 **AskUserQuestion tool** 询问：

> **步骤 1 已完成。**
> 
> 已创建测试提案和目录结构。
> 
> **下一步：需求分析和梳理**
> 
> 选项：
> - `继续` - 进入步骤 2（需求分析）
> - `暂停` - 稍后继续
> - `修改` - 修改 proposal.md 后再继续

如果选择"继续"，进入步骤 2。否则停止并告知如何恢复。

---

## 步骤 2：需求分析和梳理

**目标**：生成需求分析文档，梳理可测项

### 执行

1. **读取上下文**
   - 读取 `testspec/changes/<name>/proposal.md`
   - 如果 proposal 中引用了需求文档，也读取该文档

2. **生成 requirements-analysis.md**

   在 `testspec/changes/<name>/requirements-analysis.md` 创建：

   ```markdown
   # 需求分析：<标题>

   ## 需求来源
   - 需求文档/PRD/用户故事：路径或摘要

   ## 功能与可测项拆解

   ### 功能模块 1
   - 可测项 1.1：描述
   - 可测项 1.2：描述

   ### 功能模块 2
   - 可测项 2.1：描述
   - 可测项 2.2：描述

   ## 边界与异常

   ### 边界值
   - 边界 1：最大值/最小值/空值等
   - 边界 2：...

   ### 异常场景
   - 异常 1：错误输入、网络异常等
   - 异常 2：...

   ### 依赖条件
   - 依赖 1：前置状态、外部服务等
   - 依赖 2：...

   ## 待澄清项
   - 问题 1：需与产品/开发确认的问题
   - 问题 2：...
   ```

### 输出

```
## ✓ 步骤 2 完成：需求分析已完成

**文件：** testspec/changes/<name>/requirements-analysis.md

### 分析内容
- 功能模块：X 个
- 可测项：Y 个
- 边界场景：Z 个
- 待澄清项：A 个
```

### 确认继续

使用 **AskUserQuestion tool** 询问：

> **步骤 2 已完成。**
> 
> 已完成需求分析，识别了 X 个功能模块和 Y 个可测项。
> 
> **下一步：编写测试点**
> 
> 选项：
> - `继续` - 进入步骤 3（编写测试点）
> - `暂停` - 稍后继续
> - `修改` - 修改 requirements-analysis.md 后再继续

如果选择"继续"，进入步骤 3。

---

## 步骤 3：编写测试点

**目标**：生成测试点清单（要测什么的要点列表）

### 执行

1. **读取上下文**
   - 读取 `testspec/changes/<name>/proposal.md`
   - 读取 `testspec/changes/<name>/requirements-analysis.md`

2. **生成 testpoints.md**

   在 `testspec/changes/<name>/specs/testpoints.md` 创建：

   ```markdown
   # 测试点：<标题>

   ## 概述
   本变更要验证的范围和目标（一两段话）

   ## 测试点列表

   ### 功能模块 1
   - 测试点 1：简短描述要验证什么
   - 测试点 2：验收方向
   - 测试点 3：覆盖要点

   ### 功能模块 2
   - 测试点 4：...
   - 测试点 5：...

   ### 边界与异常
   - 边界点 1：...
   - 边界点 2：...
   - 异常点 1：...
   - 异常点 2：...
   ```

   **注意**：每条测试点是简短要点（1 行），不写详细步骤、预期结果、优先级。

### 输出

```
## ✓ 步骤 3 完成：测试点已生成

**文件：** testspec/changes/<name>/specs/testpoints.md

### 覆盖范围
- 功能测试点：X 个
- 边界测试点：Y 个
- 异常测试点：Z 个
- 总计：N 个测试点
```

### 确认继续

使用 **AskUserQuestion tool** 询问：

> **步骤 3 已完成。**
> 
> 已生成 N 个测试点，覆盖功能、边界和异常场景。
> 
> **下一步：生成测试用例**
> 
> 选项：
> - `excel` - 生成 Excel 格式测试用例
> - `xmind` - 生成 XMind 格式测试用例
> - `both` - 同时生成两种格式
> - `暂停` - 稍后继续
> - `修改` - 修改 testpoints.md 后再继续

如果选择格式，进入步骤 4。

---

## 步骤 4：生成测试用例

**目标**：将测试点展开为完整测试用例并导出

### 执行

1. **读取上下文**
   - 读取 `testspec/changes/<name>/specs/testpoints.md`
   - 读取 `testspec/changes/<name>/requirements-analysis.md`（用于优先级）
   - 读取 `testspec/changes/<name>/proposal.md`（用于背景）

2. **从测试点提取测试用例**

   将每个测试点展开为结构化测试用例：
   - 功能/模块
   - 用例名称
   - 类型：正向 / 负向 / 边界 / 异常
   - 前置条件
   - 测试步骤（详细操作步骤）
   - 预期结果
   - 优先级：P0 / P1 / P2

3. **生成 testcases.json**

   在 `testspec/changes/<name>/testcases.json` 创建临时文件：

   ```json
   [
     {
       "feature": "用户登录",
       "name": "正常登录-有效账号密码",
       "type": "正向",
       "preconditions": "系统已启动，用户已注册",
       "steps": "1. 打开登录页\n2. 输入正确账号密码\n3. 点击登录",
       "expected_result": "登录成功，跳转首页",
       "priority": "P0"
     }
   ]
   ```

4. **调用生成脚本**

   根据用户选择的格式：

   **Excel：**
   ```bash
   python .kilocode/skills/testspec-generate/scripts/generate_excel.py \
     --input testspec/changes/<name>/testcases.json \
     --output testspec/changes/<name>/artifacts/<name>_cases.xlsx
   ```

   **XMind：**
   ```bash
   python .kilocode/skills/testspec-generate/scripts/generate_xmind.py \
     --input testspec/changes/<name>/testcases.json \
     --output testspec/changes/<name>/artifacts/<name>_cases.xmind \
     --title "测试用例"
   ```

### 输出

```
## ✓ 步骤 4 完成：测试用例已生成

**生成的文件：**
- testspec/changes/<name>/artifacts/<name>_cases.xlsx
- testspec/changes/<name>/artifacts/<name>_cases.xmind

### 用例统计
- 总用例数：X 个
- 正向用例：A 个
- 负向用例：B 个
- 边界用例：C 个
- 异常用例：D 个

### 优先级分布
- P0（核心）：E 个
- P1（重要）：F 个
- P2（一般）：G 个
```

### 确认继续

使用 **AskUserQuestion tool** 询问：

> **步骤 4 已完成。**
> 
> 已生成 X 个测试用例并导出为 Excel/XMind 格式。
> 
> **下一步：执行测试并生成报告**
> 
> 请先执行测试并在 Excel 文件的「执行结果」列中填写结果（通过/失败/阻塞）。
> 
> 选项：
> - `继续` - 我已完成测试执行，生成测试报告
> - `暂停` - 稍后继续（测试执行中）

如果选择"继续"，进入步骤 5。

---

## 步骤 5：生成测试报告

**目标**：汇总测试执行结果，生成测试报告

### 执行

1. **收集执行结果**

   **优先从 Excel 读取：**

   检查 `testspec/changes/<name>/artifacts/*_cases.xlsx` 是否存在

   如果存在，执行脚本读取「执行结果」列：
   ```bash
   python .kilocode/skills/testspec-report/scripts/read_execution_results.py \
     --change-dir testspec/changes/<name>
   ```

   脚本输出 JSON：
   ```json
   {
     "total": 50,
     "passed": 45,
     "failed": 3,
     "blocked": 1,
     "not_executed": 1,
     "by_module": {
       "用户登录": {"total": 20, "passed": 18, "failed": 2}
     }
   }
   ```

   **如果 Excel 不存在或脚本失败：**
   - 询问用户提供执行结果
   - 或搭好报告结构，留待用户补充

2. **生成 report.md**

   在 `testspec/changes/<name>/report.md` 创建：

   ```markdown
   # 测试报告：<标题>

   ## 执行概要
   - 执行时间：YYYY-MM-DD ~ YYYY-MM-DD
   - 测试环境：（开发/测试/预发布环境）
   - 总用例数：X 个
   - 通过：Y 个
   - 失败：Z 个
   - 阻塞：A 个
   - 未执行：B 个

   ## 通过率与覆盖率

   ### 整体通过率
   - 通过率：Y/X = XX%

   ### 按模块通过率
   | 模块 | 总数 | 通过 | 失败 | 阻塞 | 通过率 |
   |------|------|------|------|------|--------|
   | 模块1 | 20 | 18 | 2 | 0 | 90% |

   ### 需求覆盖情况
   - 已覆盖需求：X 个
   - 未覆盖需求：Y 个（如有）

   ## 缺陷摘要

   ### 按严重程度
   - 严重（P0）：X 个
   - 一般（P1）：Y 个
   - 轻微（P2）：Z 个

   ### 缺陷列表
   1. [P0] 缺陷描述 - 影响范围
   2. [P1] 缺陷描述 - 影响范围

   ## 结论与建议

   ### 测试结论
   - 是否达到通过标准：是/否
   - 整体质量评估：优秀/良好/一般/较差

   ### 遗留风险
   - 风险点 1：描述及影响

   ### 后续建议
   - 建议 1：...
   ```

### 输出

```
## ✓ 步骤 5 完成：测试报告已生成

**文件：** testspec/changes/<name>/report.md

### 执行结果
- 总用例：X 个
- 通过率：XX%
- 缺陷数：Y 个（P0: A, P1: B, P2: C）

### 测试结论
- 是否达到通过标准：是/否
- 整体质量评估：优秀/良好/一般/较差
```

### 确认继续

使用 **AskUserQuestion tool** 询问：

> **步骤 5 已完成。**
> 
> 测试报告已生成，通过率 XX%，发现 Y 个缺陷。
> 
> **下一步：归档测试工作**
> 
> 选项：
> - `继续` - 归档测试工作到 archive/
> - `暂停` - 稍后归档
> - `修改` - 修改 report.md 后再归档

如果选择"继续"，进入步骤 6。

---

## 步骤 6：归档测试工作

**目标**：将测试工作移动到归档目录

### 执行

1. **检查完成状态**

   检查以下文件是否存在：
   - `proposal.md` ✓
   - `requirements-analysis.md` ✓
   - `specs/testpoints.md` ✓
   - `artifacts/*_cases.xlsx` 或 `*_cases.xmind` ✓
   - `report.md` ✓

   如果有缺失，显示警告但允许继续。

2. **确定归档名称**

   使用当前日期：`YYYY-MM-DD-<name>`

   示例：`2025-02-11-user-login`

3. **检查目标是否已存在**

   如果 `testspec/changes/archive/YYYY-MM-DD-<name>/` 已存在：
   - 提示用户重命名或删除现有归档
   - 停止执行

4. **执行归档**

   ```bash
   mkdir -p testspec/changes/archive
   mv testspec/changes/<name> testspec/changes/archive/YYYY-MM-DD-<name>
   ```

### 输出

```
## ✓ 步骤 6 完成：测试工作已归档

**变更：** <name>
**归档至：** testspec/changes/archive/YYYY-MM-DD-<name>/

### 归档内容
- proposal.md
- requirements-analysis.md
- specs/testpoints.md
- artifacts/<name>_cases.xlsx
- artifacts/<name>_cases.xmind
- report.md
- testcases.json

---

## 🎉 TestSpec 工作流完成

**完整流程已完成：**
1. ✓ 新建测试工作
2. ✓ 需求分析和梳理
3. ✓ 编写测试点
4. ✓ 生成测试用例
5. ✓ 生成测试报告
6. ✓ 归档测试工作

测试工作已完成并归档。可以开始新的测试工作（使用 `/testspec:workflow`）。
```

---

## 恢复中断的工作流

如果工作流在某个步骤暂停，可以从该步骤恢复：

- **从步骤 2 开始**：`/testspec:workflow <name> --from analysis`
- **从步骤 3 开始**：`/testspec:workflow <name> --from points`
- **从步骤 4 开始**：`/testspec:workflow <name> --from generate`
- **从步骤 5 开始**：`/testspec:workflow <name> --from report`
- **从步骤 6 开始**：`/testspec:workflow <name> --from archive`

检测已完成的步骤：
- 如果 `proposal.md` 存在 → 步骤 1 已完成
- 如果 `requirements-analysis.md` 存在 → 步骤 2 已完成
- 如果 `specs/testpoints.md` 存在 → 步骤 3 已完成
- 如果 `artifacts/*_cases.*` 存在 → 步骤 4 已完成
- 如果 `report.md` 存在 → 步骤 5 已完成

---

## 依赖

- **Python 3.x**
- **openpyxl**（用于 Excel 生成和读取）：
  ```bash
  pip install openpyxl
  ```

---

## 护栏

- 每个步骤完成后必须等待用户确认才能继续
- 使用 **AskUserQuestion tool** 进行确认，提供明确的选项
- 允许用户在任何步骤暂停或修改
- 如果用户选择"修改"，等待用户完成修改后再询问是否继续
- 如果用户选择"暂停"，告知如何恢复工作流
- 自动检测已完成的步骤，避免重复执行
- 在归档前检查所有必需文件，如有缺失给出警告
- 每个步骤的输出应清晰显示进度和下一步选项
