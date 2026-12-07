# Mandatory Rules

These rules override other workbook files.

## 1. Weekly Report Is Required

Every code, script, or documentation change must update the relevant
`周报/*.md` before closing the task.

Record:
- what changed;
- impact scope;
- validation method;
- affected paths;
- result directory, if an experiment was run.

## 2. Bug Fixes Need Two Records

Every bug fix must be recorded in:

1. the relevant weekly report;
2. `workbook/troubleshooting-history.md`.

Troubleshooting entry format:

```markdown
### [编号]. [问题标题]
- **问题**：
- **触发场景**：
- **解决办法**：
- **相关文件**：
- **日期**：YYYY-MM-DD
```

## 3. MATLAB Run Permission

Long-running or high-compute MATLAB simulations must be run locally by the user
unless explicitly authorized.

If such a run is performed, record the command, context/path, time, and output
directory in the weekly report.

## 4. Stop On Rule Failure

If a mandatory rule cannot be satisfied:

1. stop the current action;
2. record the reason in the weekly report;
3. propose an alternative;
4. wait for confirmation.

## 5. Run Rule Reflection Before Closeout

Before closing any non-trivial task, run `workbook/rule-reflection-hook.md`.

The weekly report must record either:

- `Rule reflection: no new durable rule`
- `Rule reflection: added/updated [workbook/file.md] because ...`

## 6. Explain Clearly

When explaining theory, code, formulas, or results:

- start with plain-language intuition;
- then give technical details;
- include a simple analogy when useful;
- end with a check that the explanation is actionable.

## 7. Check System Limits First

Before judging polar-code or block-transmission results, check the rate ceiling
from `N`, `K`, shaping bits, and frozen bits. Do not mistake a designed rate
limit for an algorithm failure.

## 8. BER Anomalies Need A Waterfall Window

Before explaining a theory-vs-simulation BER gap:

- first locate an informative SNR window where simulated BER is roughly
  `1e-4 ~ 1e-1`;
- if Monte Carlo errors are all zero, move to lower SNR instead of explaining
  the point as an anomaly;
- do not infer mechanisms from a single high-SNR point;
- for same口径 validation, do not change theory formula, simulation chain, and
  SNR definition at the same time.

## Change Log

- **2026-05-20**: Added mandatory task-end rule reflection hook.
- **2026-05-20**: Simplified mandatory rules and retained BER waterfall rule.
- **2026-05-20**: Added BER waterfall rule.
- **2026-03-04**: Added explanation style and rate-ceiling rules.
- **2026-02-25**: v2.0 modular workbook created.


## Append-only文档维护规则（2026-10-09）

- `学习文档/` 下已有Markdown一律只在文件末尾追加；禁止删除、替换、重排已有文字或原位勾选。修正采用有日期的补充章节，指出被更新的旧结论及新证据。
- 新建Markdown作为首版写入；其后也只追加。
- 每轮任务状态以文件末尾最新的完整清单快照为准，快照保留固定编号、未完成项和证据链接；旧快照不可改写。
- 历史数据和图片不覆盖。新版本另存时间戳目录，再追加索引。
- 源码不受此规则限制；代码修改仍须保留历史结果的可复现性。

## Append-only scope clarification (2026-10-09)

This clause supersedes the narrower `学习文档/` scope above: append-only applies to every repository Markdown document, including `AGENTS.md`, learning documents, weekly reports, stage documents, project plans, workbook rules, and L1/L2/L3 contracts. Existing text is not edited in place. Corrections and status changes are dated appendices; checklists use new complete snapshots. Code and generated non-Markdown data remain governed by their own reproducibility rules.


## 2026-11-06 科研执行防空转规则索引

遵循项目AGENTS.md末尾“科研执行防空转规则（实验与证据优先）”：科研进度以可分析数据和研究问题的证据为判据；默认30分钟准备时间盒，连续两个仅外围准备的工作段须收敛。此项不放松本文件的科学正确性、实验授权及历史记录保护要求。详细规则仅在AGENTS维护。

## 2026-12-07 研究 loop 启动、对账与 Git 同步

- 用户确认完整 loop 设计后立即启动首个工作单元，按进度表连续推进。已约定范围内的常规取舍、验证、修复和接续无需逐项确认。遇到必须由用户决定的研究取舍、正式长跑预算或权限边界时，先完成仍可推进的工作，再集中交接。
- 每完成一个工作单元，在进度表末尾追加完整状态快照，对账该单元的预定交付、实际结果、验证证据、失败或未决项以及下一单元，同时更新问题记录和 `next_plan.md`。按交付证据勾选，科学结果另记为支持、无改善或证据不足。
- 每个单元对账后提交并以非强制方式推送该单元及台账到已确定的项目 Git 远端。用户确认执行此类 loop 包含上述正常同步授权。只提交本 loop 范围内的改动，保护工作区中其他未提交内容。记录已核验的提交及远端状态，遇到权限、认证或分歧时保留进度并登记具体阻塞。
