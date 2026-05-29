# 实验 3：可靠性模型设计（lab3-design）

本仓库基于原有桥式起重机机械系统案例，作为 `lab3-design` 实验模板。
本次实验保持机械系统不变，重点转为“可靠性模型设计方法”的实现与对比。

实验的完整要求见 `description.md`。

---

## 1. 实验内容
### A) 机械系统背景不变
- 保留桥式起重机与 Pick / Lift / TravelLoaded / Place / ReturnEmpty 五阶段任务剖面
- 元件、任务剖面与系统边界沿用前一实验的数据口径

### B) 可靠性模型设计任务
- 各位同学自行设计并实现程序
- 按学号尾数与 `4` 相除的余数分配方法：
  - 余数 `1`：预计值法
  - 余数 `2`：阿林斯法
  - 余数 `3`：AGREE 法
  - 余数 `0`：按 AGREE 法执行（与余数 `3` 同组）
- 需要完成所分配方法的程序编写、运行并给出结果

### C) AI 与 Git 过程要求
- AI 使用规则：沿用前一实验口径，不新增特殊豁免
- Git 执行原则：最小修改、分步提交、每次修改先确认再提交
---

## 2. 一键运行
当前仓库可作为 `lab3-design` 的基础模板使用。

### 环境准备（首次运行建议先执行）

```bash
python --version
pip install -r requirements.txt
```

- 建议 Python 版本：`3.10+`
- 若提示 `pip` 不可用，可改用 `python -m pip install -r requirements.txt`

在仓库根目录执行（示例,姓名使用拼音或英文）：

```bash
python src/calc.py --student_id 2026XXXXXX --student_name zhangsan --N 60
```

- `--N`：循环次数（默认 60，需自行调整）
- 单循环时长 `t_cyc` 来自 `data/mission_profile.csv` 的五阶段时长之和
- 运行后生成：`output/lab2_general_report_<student_id>_<student_name>.md`（默认脚本名，允许按需改为 lab3 命名）
- 输出包括：一般网络可靠度、可修系统稳态可用度、单元件表和 sanity checks

---

## 3. 输入数据
- `data/components.csv`：元件参数，包含 `lambda_per_h` 和 `mu_per_h`
- `data/mission_profile.csv`：阶段时长 + 元件工作标记（0/1）
- `data/model.json`：系统结构模型，包含 `network_model` 和 `repairable_model`
- `network_model`：一般网络结构，采用 source 到 target 连通作为成功判据
- `repairable_model`：可修系统分析口径，当前采用稳态可用度

最小修改要求（学生版）：

- `mission_profile.csv`：至少检查并确认阶段时长、0/1 标记和你的任务假设一致
- `model.json`：必须确认 `source/target`、关键边和成功事件定义与报告一致
- `components.csv`：可沿用模板；若修改参数，需在报告自定义区说明原因

---

## 4. 预期输出
- 所分配方法（预计值法 / 阿林斯法 / AGREE 法）的程序实现
- 对应方法的运行结果与关键中间量
- 可靠性达标判定：默认目标为 `R_target = 0.95`，需在报告中明确给出是否满足 `R_sys >= R_target`
- 结果解释、薄弱环节判断与工程改进建议

---

## 5. 提交物 (submissions)

1. `lab3_design_report_<student_id>_<name>.md`（必须，要求见 `description.md`）
2. 你实现方法的主程序（必须提交，文件名不限，但必须可运行）
3. `data/components.csv`（如有修改，必须提交）
4. `data/mission_profile.csv`（必须提交）
5. `data/model.json`（系统网络结构文件，必须提交）
6. 一份转为 PDF 的报告（双面打印提交）
---

## 6. 学生必做任务

1. 任务1：按学号规则确认所属方法组（必做）
2. 任务2：完成所分配方法的程序设计与实现（必做）
3. 任务3：运行程序并输出结果（必做）
4. 任务4：结果解释与工程分析（必做）
---

## 7. 从零到提交（建议流程）

1. 完成环境准备并确认方法分组（按学号尾数 `mod 4`）
2. 设计并实现对应方法程序
3. 运行程序，保存结果与必要中间过程
4. 完成实验报告（含方法说明、结果分析）
5. 导出报告 PDF
6. 提交代码、数据文件、Markdown 报告和 PDF
---

## 8. 重要说明与常见问题

### 参数与数据自定义
- 默认所有同学的数据文件（components.csv、mission_profile.csv、model.json）一致，结果也一致。
- 本实验差异主要来自“分配方法不同 + 程序实现不同”。
- 如有参数与结构修改，需在报告中说明。
- 如需进行重要度分析，可按个人理解选择重要度定义，但必须说明定义依据与判定理由。

### 结果文件命名与归档
- 程序自动生成结果文件，命名为：`lab2_general_report_<student_id>_<student_name>.md`，请勿手动更改。
- 所有结果自动归档到 output/ 目录，便于批量收集和自动化检查。

### AI 使用规则
- 与前一实验完全一致执行，不新增额外口径。
- 任何 AI 参与内容必须可追溯、可解释、可复现。

### Git 过程要求
- 按最小修改原则推进，不做与当前任务无关的改动。
- 建议按逻辑拆分为多次 commit。
- 每次修改后先自检，再确认后提交。

### 批量自动运行与归档（教师/助教参考）
- 可用脚本批量运行所有学生的 calc.py，并自动归档结果。
- 示例：
  ```bash
  for d in submissions/*; do
    id=$(basename "$d" | cut -d_ -f1)
    name=$(basename "$d" | cut -d_ -f2)
    python src/calc.py --student_id "$id" --student_name "$name" --N 60
  done
  ```

### 结果一致性与个性化
- 机械系统不变，但方法不同、程序实现不同，结果与分析可存在差异。
- 若修改基础数据，须说明修改理由和影响方向。

### 提交物清单
- `lab3_design_report_<student_id>_<student_name>.md`
- 方法实现程序（必须提交）
- 数据文件（如有个性化修改需一并提交）

### 常见错误与解决方法
- 参数未填写或格式错误：请检查命令行参数和数据文件格式。
- 结果文件被覆盖：请只在自定义补充区填写手动内容。
- 自动化检查未通过：请检查网络结构、维修参数和任务剖面。

常见报错与定位：

- `JSONDecodeError`：`data/model.json` 语法错误（多逗号、缺引号等），先用 JSON 校验工具检查
- `components.csv 缺少列`：检查表头是否保留 `id,name,lambda_per_h,mu_per_h`
- `mission_profile.csv 缺少列`：检查是否包含 `phase,duration_h` 及全部元件列
- `network_model 引用了未知元件`：检查 `model.json` 的 `edge.component` 是否都存在于 `components.csv`

---

## 附录：Git 基础使用方法资源

- [Git 官方文档（简体中文）](https://git-scm.com/book/zh/v2)
- [Git 官方英文文档](https://git-scm.com/doc)
- [Git Cheat Sheet（官方速查表）](https://education.github.com/git-cheat-sheet-education.pdf)
- [廖雪峰的 Git 教程](https://www.liaoxuefeng.com/wiki/896043488029600)
- [菜鸟教程 Git](https://www.runoob.com/git/git-tutorial.html)
- [VS Code 官方 Git 指南](https://code.visualstudio.com/docs/sourcecontrol/overview)

以上资源适合初学者快速学习 Git 的基本操作和常用命令。

---

## 讲义资料（可修系统）

- 中文讲义：`docs/repairable_markov_lecture_notes.md`
- English notes: `docs/repairable_markov_lecture_notes_en.md`
