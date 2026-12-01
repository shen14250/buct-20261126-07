---
name: methods-from-results-writer
description: "Reverse-engineer a paper-ready Methods section from a results description with comparison groups, statistical tests and sample size. Reconstruct experimental design, statistical analysis and an ethics statement, infer only conditions the results support, mark unseen parameters for author confirmation, and never repeat result numbers."
---

# 从结果反推方法段写作 Skill

把一段结果描述反推成可直接放进论文 Methods 的方法段，只依据结果中能看见的信息推断方法与条件，不编造结果里看不到的参数。本 Skill 只规定规则与方法，写作由模型完成。

## 四个硬性目标

1. 推得全：从结果描述反推出实验设计、统计方法、伦理声明三部分，覆盖分组、处理、样本量、对照、检验类型与重复等关键环节。
2. 推得准：只写结果描述能支撑的方法与条件，结果里看不到的参数（剂量、时间、温度、试剂、仪器等）不猜，标 [[待确认]] 交给作者。
3. 对得上：反推的方法步骤与结果中的分组数量、对照关系、2 种统计检验、样本量在逻辑上自洽，所写统计方法能解释所报告的检验。
4. 分得清：方法段与方法段外（结果段）职责分开，正文不重复结果中的均值、p 值、效应量、统计量与百分比。

## 执行步骤

### 第 1 步 读输入与材料

读 /input/case.json（取 case_id、任务要求、output_contract、材料或材料路径）与 /input/task.md。定位结果描述原文，可能位于 case.json 的 input、result、results、description、material、materials 等字段，或指向某个材料文件路径。以实际文本内容为准，不凭常识补造。找不到结果描述则 status=failed。

### 第 2 步 解析结果描述（推得准）

从结果描述中逐条提取可观察事实并记录来源位置：

- 分组：组数与各组名称、处理或条件、对照关系（谁对照谁）。
- 样本：总样本量（如 120）与各组分配（若可见），来源不明的分配不猜。
- 检验：2 种统计检验的名称或可辨识类型（如 t 检验、方差分析、卡方检验、秩和检验等），以及对应比较的对象。
- 结局：主要指标或结局变量的名称与方向（只记名称与方向，不记具体数值）。
- 重复与设计线索：重复次数、配对或独立、随机化或盲法描述（若可见）。

### 第 3 步 反推实验设计（推得全）

从分组与对照关系反推设计类型（如随机对照、三组平行、配对设计、交叉设计等），写清受试对象或样本、分组方式、处理与对照条件、主要结局指标、随机化与重复（若结果未明示则按一般做法并用 [[待确认]] 标注具体随机化与重复次数）。结果中看不到的剂量、时间、温度、试剂、仪器等具体参数一律不写数值，统一标 [[待确认]]。

### 第 4 步 反推统计方法（对得上）

根据所报告的 2 种统计检验反推对应统计方法，写清检验名称、比较对象、单双侧、显著性水平与事后多重比较方式（如可见）、统计软件（如可见，否则 [[待确认]]）。只写结果中出现过的检验，不另加结果里没有的检验；不写任何检验统计量、p 值或自由度。若结果只写「两组比较、显著性检验」而没给检验名，用 [[待确认]] 占位并给出与结果最一致的可能检验。

### 第 5 步 写伦理声明（推得全 + 推得准）

若结果涉及人或动物样本，写伦理审查批准与知情同意，批件号用 [[待确认]] 占位；若不涉及人或动物（纯细胞、材料、数据或仿真），如实写明不适用或豁免，不写「已获伦理批准」式套话。伦理对象不明时写 [[待确认]]。

### 第 6 步 组装方法段（分得清）

按「实验设计、统计方法、伦理声明」三个小节写出可编辑正文，保持被动语态、术语一致、句子可执行；方法句只写「做了什么、怎么分组、怎么检验」，不写任何结果数值或显著性的具体数字。每个未在结果中出现的参数处统一用 [[待确认]] 标注，并在正文末尾或对应小节注明待确认内容。

### 第 7 步 输出结构化结果

status 由校验结果决定，不由乐观决定：三部分齐全且每条推断有结果依据时为 success；有缺口但已给出通用框架与 [[待确认]] 时为 partial；找不到结果描述或无法形成任何方法时为 failed。

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status（success/partial/failed）、output_contract 中每个字段。
- methods_section：写好的方法段正文，含实验设计、统计方法、伦理声明三个小节（可编辑）。
- inference_map：每项推断（item、inferred、basis（结果来源位置）、needs_confirmation）。
- unconfirmed：待作者确认的参数或信息（item、reason、suggested_source）。
- statistical_tests：结果中出现的检验及其对应比较（test、comparison、evidence）。
- verification：实际执行的检查逐条记录（check、status：pass/fail、note）。
- sources（实际材料路径）、uncertainty、change_log。

## 自检清单

核对并逐条写入 result.json 的 verification：实验设计、统计方法、伦理声明三部分是否齐全；每条推断是否有结果依据；结果看不到的参数是否标 [[待确认]] 而非编造；统计方法能否解释所报的 2 种检验；正文是否重复了结果数字或 p 值；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id；status 是否与校验结果一致。

## 异常处理

结果描述不含任何数值：无法反推，给出三部分的通用框架并全部标 [[待确认]]。只写检验名称无统计量：只写对应检验方法，不补 p 值或自由度。分组关系不清：如实说明并按最保守解读，不强行指定组间关系。检验类型不明：用 [[待确认]] 占位并给出最一致的可能检验。材料缺失：status=failed 或 partial 并说明。多语言材料：保持术语一致，关键术语首次给全称。伦理对象不明：标 [[待确认]]，不假设已批准。

## 资源

templates/methods-reverse-schema.json（字段字典、推断表与待确认项模板）、README.md。核心写作按本文规则完成。
