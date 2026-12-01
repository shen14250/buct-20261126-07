# 从结果反推方法段 Skill（methods-from-results-writer）

把一段结果描述（含 3 组对照、2 种统计检验、样本量 120）反推成可直接放进论文 Methods 的方法段，覆盖实验设计、统计方法、伦理声明三部分，且只依据结果可见信息推断、不重复结果数字。

## 解决的四个难点

| 难点 | 机制 |
|-|-|
| 推得全 | 实验设计、统计方法、伦理声明三部分齐全，覆盖分组、样本、检验、对照、重复 |
| 推得准 | 每条推断带结果来源，看不到的参数标 [[待确认]]，不编造剂量/时间/温度 |
| 对得上 | 统计方法能解释所报检验，分组与对照关系逻辑自洽 |
| 分得清 | 方法句不含结果数值、p 值、效应量，方法段与结果段职责分开 |

## 目录

```
SKILL.md                              Skill 本体（规则、工作流、异常处理）
templates/methods-reverse-schema.json 字段字典、推断表与待确认项模板
README.md                             本文档
```

## 使用流程

1. 读 /input/case.json（case_id + output_contract + 结果描述）与 /input/task.md。
2. 解析结果描述：分组、样本量、2 种统计检验、对照关系、结局指标。
3. 反推实验设计与统计方法，看不到的参数标 [[待确认]]。
4. 写伦理声明，按样本对象如实给批准/豁免。
5. 组装三小节方法段，不重复结果数字。
6. 写 /app/output/result.json，按自检清单核对。

## 输出约定

result.json 必含 case_id、status、output_contract 全部字段、methods_section（含实验设计/统计方法/伦理声明三小节）、inference_map、unconfirmed、statistical_tests、sources、uncertainty、change_log。

## 限制

- 只看结果可见信息，不编造看不到的参数。
- 结果中没写的检验、剂量、时间、温度一律 [[待确认]]，不硬填。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
