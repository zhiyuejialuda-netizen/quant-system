# 合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3-EVIDENCE-FIX_合并审查阅读件

- 任务编号：POLICY-CAPITAL-MONITOR-01-P2-V1.0.3-POST-RELEASE-EVIDENCE-REPAIR-01
- 工作副本版本：P2 V1.0.3-EVIDENCE-FIX（只作为本轮工作副本标识；不覆盖V1.0.3历史发布件）
- 合并件生成时间：2026-12-30T18:15:59+08:00（UTC+08:00）
- 基线：P2 V1.0.3（原始文件保留于 `P2/V1.0.3/`，未修改）
- 合并内容：R01、R02、R03、R04、R11，共5个嵌入块。
- 嵌入方式：每个文件块按原文完整字节复制；CSV保留UTF-8 BOM与CRLF，Markdown保持UTF-8；不做文本规范化。
- 发布后外置记录（因包含本入口文件Commit/哈希，按防循环规则不嵌入本文件）：R05时间线、R06哈希链修复报告、R07修订发布记录、R08修订最终报告、R09修订证据索引、R10跨文档状态对账、R12补正最终报告。上述文件与本入口同目录保存，独立审查者可逐项定位。
- 本文件发布后的真实文件名、Commit、Git Blob SHA、远端原始字节SHA-256及本地/远端逐字节比较，登记于R07修订发布记录；远端核验以回读原始字节为准，不以页面显示代替。
- 历史V1.0.3 Commit `e8de245e52ddc8f9ee28195e24816e751b31c0ab` 在当前GitHub仓库中不可访问（HTTP 422；仓库重建于2026-12-30T02:46:01Z），详见R04；不得以Git Blob SHA冒充SHA-256或声称历史远端字节已核验。
- 声明：本合并件为执行方补正与证据整理结果，供下一轮独立复核使用；不代表独立验收通过，不代表P2正式关闭，不授权启动P3。

## 入口内嵌文件哈希表

| 编号 | 文件名 | 字节数 | SHA-256 | 内容 |
|---|---|---:|---|---|
| R01 | R01_P2_V1.0.3_POST_RELEASE_BASELINE_INVENTORY.md | 5849 | 72da75d7886dd210e23f29281658fa01c5ecc2c261ef8da9794e23025aa1bdf8 | 发布后基线与外部记录文件锁定清单 |
| R02 | R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv | 11459 | e1db4063fe52c1afa1f049132b32bf386285be8ee309d46d6b5f5ffa16bdaf8c | 17个嵌入块逐字节核验明细 |
| R03 | R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md | 6209 | 1dfcb38510a35d2441e67fdbce899b6a0743fcd9f118517a3ccb6fac7da817de | 17个嵌入块逐字节核验报告 |
| R04 | R04_P2_V1.0.3_GITHUB_RAW_BYTE_VERIFICATION.md | 4264 | 492d8ac5b27b9bd7942171e56060c7aeb5862459fc14e4d4cc2099b4be354c41 | 历史V1.0.3 GitHub远端原始字节核验边界报告 |
| R11 | R11_P2_V1.0.3_REGRESSION_REPORT.md | 5408 | a8075ecca1dd26adf311c7e3fe7c249013a89b010bb11b8c9dd7ec92082d53d6 | 历史成果保护性回归报告 |

---
## R01 R01_P2_V1.0.3_POST_RELEASE_BASELINE_INVENTORY.md（发布后基线与外部记录文件锁定清单）

````
# P2 V1.0.3 发布后基线与外部记录文件锁定清单（WP01/R01）

- 任务编号：POLICY-CAPITAL-MONITOR-01-P2-V1.0.3-POST-RELEASE-EVIDENCE-REPAIR-01
- 锁定执行时间：2026-12-30T18:12:54+08:00（UTC+08:00）
- 目标工作副本：P2 V1.0.3-EVIDENCE-FIX；基线历史版本 P2 V1.0.3 只读保留，未覆盖。

## 1. R05、R11、R13 定位结果

| 任务要求文件名 | 定位状态 | 实际路径/候选 | 大小(bytes) | SHA-256 | 文件mtime | 内容记录生成时间 | 版本/来源 |
|---|---|---|---:|---|---|---|---|
| `P2_V1.0.3_GITHUB_RELEASE_RECORD.md` | FOUND | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_GITHUB_RELEASE_RECORD.md` | 7314 | `a35c056e55408dc1ae763bb598fea92f8a62b46a23557791e4010bf545e3a5a0` | 2026-12-28T00:04:19+08:00 | 2026-12-28T00:02:38+08:00（报告头记录；文件mtime为后续编辑时间） | V1.0.3原始外部记录，只读定位 |
| `P2_V1.0.3_FINAL_REPORT.md` | FOUND | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_FINAL_REPORT.md` | 14337 | `cf2911d70b227e5889683cbf9a1ee99def1190baeb211383f68df53b879c336f` | 2026-12-28T00:04:29+08:00 | 2026-12-28T00:04:29+08:00（报告头记录） | V1.0.3原始外部记录，只读定位 |
| `P2_V1.0.3_EVIDENCE_INDEX.md` | NOT_FOUND（指定扩展名.md未检索到；未据此判定不存在） | `检索范围：项目目录全树、V1.0.3目录、历史交付目录、GitHub main根目录` | — | `—` | — | — | — |
| `P2_V1.0.3_EVIDENCE_INDEX.csv` | FOUND（同目录实际证据索引，扩展名为.csv） | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_EVIDENCE_INDEX.csv` | 9388 | `9ac45656ee18de527ff432d25776eb53986aa2745c25e2981812230e8d0e829e` | 2026-12-28T00:04:30+08:00 | UNKNOWN（CSV无生成时间字段；仅mtime可确认） | V1.0.3原始外部记录，只读定位 |

- 对指定 `.md` 的检索结果：项目目录全树匹配数=0；`*EVIDENCE_INDEX*` 检索仅发现上述 V1.0.3 `.csv` 及 V1.0.2独立复核目录的无关文件；GitHub当前main根目录仅有README.md，无同名.md。
- 因此本轮将 `P2_V1.0.3_EVIDENCE_INDEX.csv` 认定为现有真实R13，修订交付物为R09 `..._EVIDENCE_INDEX_REVISED.csv`；未虚构.md文件，也未将未找到写成不存在。

## 2. 其他关键基线文件（只读锁定）

| 文件 | 路径 | 大小(bytes) | SHA-256 | 文件mtime |
|---|---|---:|---|---|
| P2_V1.0.3_HASH_CHAIN_VERIFICATION.md | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_HASH_CHAIN_VERIFICATION.md` | 12564 | `270dd9650d560968f348facb8dd17abeb04071e989ffc2976f0baa6237c0dab0` | 2026-12-28T00:00:57+08:00 |
| P2_V1.0.3_CROSS_FILE_CONSISTENCY_REPORT.md | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_CROSS_FILE_CONSISTENCY_REPORT.md` | 3818 | `ee1cbd074c5bb5cce7a61aaa946d6b2738a9edde347e0cb4a60bbcb760d0419c` | 2026-12-27T23:58:23+08:00 |
| P2_V1.0.3_SHA256_MANIFEST.csv | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_SHA256_MANIFEST.csv` | 4896 | `85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161` | 2026-12-28T00:00:57+08:00 |
| 合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3_合并审查阅读件.md | `C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3_合并审查阅读件.md` | 267890 | `19d21ae13bc41f639531cdcc8bb4be66ee348cfb0c2cb3261fb0cfedab0f5d4d` | 2026-12-28T00:00:57+08:00 |

## 3. 原始R12（V1.0.3合并审查阅读件）字节与Git Blob标识

- 本地路径：`C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3_合并审查阅读件.md`
- 本地字节数：267890
- 本地SHA-256：`19d21ae13bc41f639531cdcc8bb4be66ee348cfb0c2cb3261fb0cfedab0f5d4d`
- 本地按Git对象格式计算的Git Blob SHA：`abbbbe68baea6d6f44a0753c8602e953520af6e0`
- 任务书给定历史Git Blob SHA：`abbbbe68baea6d6f44a0753c8602e953520af6e0`；与本地计算值一致。
- 注意：Git Blob SHA是SHA-1对象标识，不等于SHA-256。

## 4. GitHub当前仓库状态（只读实测）

- 仓库：`zhiyuejialuda-netizen/quant-system`；默认分支：`main`。
- 仓库创建时间（API `created_at`）：`2026-12-30T02:46:01Z`；最近push：`2026-12-30T02:47:45Z`；仓库size：0。
- 当前可见提交总数（per_page=100查询）：1；唯一提交：`a1fda99db9fd72ac719063e76551e518e648aba2`，提交时间 `2026-12-30T02:47:45Z`，message=`docs: initial redacted snapshot`。
- 当前main根目录文件：`README.md`（79 bytes，blob `f8fd33c19cc9d46b354a57db45f28a59008b8dc7`）。
- 指定历史Commit `e8de245e52ddc8f9ee28195e24816e751b31c0ab` 的GitHub API查询结果：`No commit found for SHA: e8de245e52ddc8f9ee28195e24816e751b31c0ab`（HTTP 422）。
- 指定历史Blob `abbbbe68baea6d6f44a0753c8602e953520af6e0` 的GitHub API查询结果：`Not Found`（HTTP 404）。
- 结论：当前同名仓库的创建时间为2026-12-30T02:46:01Z，且仅有2026-12-30T02:47:45Z的单次初始提交；历史V1.0.3 Commit与远端文件在当前GitHub仓库中不可访问（INACCESSIBLE），不得继续声称当前main分支存在V1.0.3历史文件。该事实仅说明当前远端状态，不等于本地历史文件不存在。

## 5. 结论
- R05、R11已定位；指定R13 `.md`未检索到，但实际同目录 `.csv` R13已定位并锁定，编号扩展名差异已明确披露。
- V1.0.3原始文件未改动；所有修订和新增交付均在 `P2/V1.0.3-EVIDENCE-FIX/` 独立工作副本中进行。
- GitHub历史发布记录现处于INACCESSIBLE状态；本轮将按授权重新发布新的单文件合并审查阅读件并实测新提交与远端原始字节。
````

## R02 R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv（17个嵌入块逐字节核验明细）

````
﻿"seq","file_id","filename","local_path","r12_embed_position","local_size_bytes","embedded_size_bytes","local_sha256","embedded_sha256","byte_compare_result","verify_time","verification_method","evidence_file","status","notes"
"1","D01","P2_TOOL_REGISTER.csv","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_TOOL_REGISTER.csv","block 1 (D01); bytes [3874,31659)","27785","27785","c49e736badf2320f2a802610b95552fe14778aa98fe6ba9404363badb67a2af8","c49e736badf2320f2a802610b95552fe14778aa98fe6ba9404363badb67a2af8","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:10+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"2","D02","P2_TOOL_MECHANISM_MATRIX.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_TOOL_MECHANISM_MATRIX.md","block 2 (D02); bytes [31730,66673)","34943","34943","40b7770777d44f5ae432042dc449fb58bd6b6f19e97d51e25f8d3bd4213878a3","40b7770777d44f5ae432042dc449fb58bd6b6f19e97d51e25f8d3bd4213878a3","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:11+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"3","D03","P2_FUNDING_TRANSMISSION_MAP.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_FUNDING_TRANSMISSION_MAP.md","block 3 (D03); bytes [66744,92614)","25870","25870","55533b9127bd44c2ab169c1292883fc0cd0c01400f6f8b595a44e9091a220ce8","55533b9127bd44c2ab169c1292883fc0cd0c01400f6f8b595a44e9091a220ce8","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:12+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"4","D04","P2_POLICY_EVENT_TIMELINE.csv","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_POLICY_EVENT_TIMELINE.csv","block 4 (D04); bytes [92689,122555)","29866","29866","dc6740c5ca1edb673c12d923414d7f0ec0c3f7b8f5b7f00137b200c818f77bd6","dc6740c5ca1edb673c12d923414d7f0ec0c3f7b8f5b7f00137b200c818f77bd6","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:13+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"5","D05","P2_SOURCE_REGISTER.csv","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_SOURCE_REGISTER.csv","block 5 (D05); bytes [122618,150477)","27859","27859","b58795c5c0bca43d3a8668b21bc427a876dcf1feee6b4e5d7761ede799883f6d","b58795c5c0bca43d3a8668b21bc427a876dcf1feee6b4e5d7761ede799883f6d","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:14+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"6","D06","P2_UNKNOWN_AND_CONFLICT_REGISTER.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_UNKNOWN_AND_CONFLICT_REGISTER.md","block 6 (D06); bytes [150562,170703)","20141","20141","75581989a4170e1d0cf06d1f471806a2753009f912a7934e8597d35e00ab8037","75581989a4170e1d0cf06d1f471806a2753009f912a7934e8597d35e00ab8037","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:16+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"7","D07","P2_FINAL_REVIEW.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_FINAL_REVIEW.md","block 7 (D07); bytes [170765,194541)","23776","23776","f1b54a198dcf5f27335de59111d9f117b1263aff10cc583f83a05a73c30071d6","f1b54a198dcf5f27335de59111d9f117b1263aff10cc583f83a05a73c30071d6","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:17+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"8","D08","P2_V1.0.3_SHA256_MANIFEST.csv","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_SHA256_MANIFEST.csv","block 8 (D08); bytes [194641,199537)","4896","4896","85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161","85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:18+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH","D08与R07为同一文件 P2_V1.0.3_SHA256_MANIFEST.csv 的两个嵌入位置，不计为两个独立文件"
"9","R01","P2_V1.0.3_BASELINE_INVENTORY.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_BASELINE_INVENTORY.md","block 9 (R01); bytes [199612,210681)","11069","11069","f855f1d5f939d9dabee50ed437406e3acb9affd6230ac5a67bfa91a3bfcd70ce","f855f1d5f939d9dabee50ed437406e3acb9affd6230ac5a67bfa91a3bfcd70ce","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:19+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"10","R02","P2_V1.0.3_REMEDIATION_REGISTER.csv","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_REMEDIATION_REGISTER.csv","block 10 (R02); bytes [210757,222926)","12169","12169","1ca1c78e89730158710aee24c6d83cff7fec4710cf7244769695933da8d703ba","1ca1c78e89730158710aee24c6d83cff7fec4710cf7244769695933da8d703ba","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:20+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"11","R03","P2_V1.0.3_CHANGELOG.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_CHANGELOG.md","block 11 (R03); bytes [222986,228963)","5977","5977","7c9ecdb3675e7464e10b84faaeaf8843ed297ff66f3d4493b184b4a79f003a45","7c9ecdb3675e7464e10b84faaeaf8843ed297ff66f3d4493b184b4a79f003a45","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:21+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"12","R04","P2_V1.0.3_POLICY_VALIDITY_UPDATE_REPORT.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_POLICY_VALIDITY_UPDATE_REPORT.md","block 12 (R04); bytes [229058,236521)","7463","7463","ca2819e12b8a06097fa8c67f4c629e91196aa92ac34bb089cecb072ac597f5e0","ca2819e12b8a06097fa8c67f4c629e91196aa92ac34bb089cecb072ac597f5e0","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:22+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"13","R06","P2_V1.0.3_HASH_CHAIN_DESIGN.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_HASH_CHAIN_DESIGN.md","block 13 (R06); bytes [236592,242118)","5526","5526","644f2ba0d0037584a715bf21bcfa3133c1bf89259f8b77fddf4adfd47f0eb632","644f2ba0d0037584a715bf21bcfa3133c1bf89259f8b77fddf4adfd47f0eb632","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:23+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"14","R07","P2_V1.0.3_SHA256_MANIFEST.csv","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_SHA256_MANIFEST.csv","block 14 (R07); bytes [242215,247111)","4896","4896","85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161","85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:24+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH","D08与R07为同一文件 P2_V1.0.3_SHA256_MANIFEST.csv 的两个嵌入位置，不计为两个独立文件"
"15","R08","P2_V1.0.3_HASH_CHAIN_VERIFICATION.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_HASH_CHAIN_VERIFICATION.md","block 15 (R08); bytes [247194,259758)","12564","12564","270dd9650d560968f348facb8dd17abeb04071e989ffc2976f0baa6237c0dab0","270dd9650d560968f348facb8dd17abeb04071e989ffc2976f0baa6237c0dab0","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:25+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"16","R09","P2_V1.0.3_REGRESSION_REPORT.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_REGRESSION_REPORT.md","block 16 (R09); bytes [259832,263974)","4142","4142","23a12f3f02dbbf25f0e4ec3a38ba51df5b61708ac413ecc4a3101c395db59522","23a12f3f02dbbf25f0e4ec3a38ba51df5b61708ac413ecc4a3101c395db59522","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:26+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
"17","R10","P2_V1.0.3_CROSS_FILE_CONSISTENCY_REPORT.md","C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\P2_V1.0.3_CROSS_FILE_CONSISTENCY_REPORT.md","block 17 (R10); bytes [264066,267884)","3818","3818","ee1cbd074c5bb5cce7a61aaa946d6b2738a9edde347e0cb4a60bbcb760d0419c","ee1cbd074c5bb5cce7a61aaa946d6b2738a9edde347e0cb4a60bbcb760d0419c","EQUAL_BYTE_FOR_BYTE","2026-12-30T18:13:27+08:00","Python: parse R12 four-backtick fenced block raw bytes; compare len, SHA-256, and raw byte equality against local V1.0.3 file; no normalization","R02_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION.csv; R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md","BYTE_MATCH",""
````

## R03 R03_P2_V1.0.3_17_BLOCK_BYTE_VERIFICATION_REPORT.md（17个嵌入块逐字节核验报告）

````
# P2 V1.0.3 17个嵌入块逐字节核验报告（WP02/R03）

- 任务编号：POLICY-CAPITAL-MONITOR-01-P2-V1.0.3-POST-RELEASE-EVIDENCE-REPAIR-01
- 核验执行时间：2026-12-30T18:13:10+08:00 至 2026-12-30T18:13:27+08:00（UTC+08:00）
- 报告生成时间：2026-12-30T18:13:27+08:00
- 固定R12：`C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3_合并审查阅读件.md`；字节数 267890；SHA-256 `19d21ae13bc41f639531cdcc8bb4be66ee348cfb0c2cb3261fb0cfedab0f5d4d`；Git Blob SHA `ad403de00734acdd70b2ad050c3981efb2b68510`。
- 核验对象：R12内17个四反引号围栏块，与V1.0.3目录内对应本地独立文件逐块比对。
- 核验方法：直接读取原始字节，按围栏行解析出块载荷；逐项比较本地大小、嵌入大小、SHA-256并执行原始字节全量相等比较；未使用文本规范化、摘要相似或历史报告自述替代。

## 1. 逐项结果

| 序号 | 文件ID | 文件名 | 本地大小 | 嵌入大小 | 本地SHA-256 | 嵌入内容SHA-256 | 原始字节比较 | 核验时间 | 状态 |
|---:|---|---|---:|---:|---|---|---|---|---|
| 1 | D01 | P2_TOOL_REGISTER.csv | 27785 | 27785 | `c49e736badf2320f2a802610b95552fe14778aa98fe6ba9404363badb67a2af8` | `c49e736badf2320f2a802610b95552fe14778aa98fe6ba9404363badb67a2af8` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:10+08:00 | BYTE_MATCH |
| 2 | D02 | P2_TOOL_MECHANISM_MATRIX.md | 34943 | 34943 | `40b7770777d44f5ae432042dc449fb58bd6b6f19e97d51e25f8d3bd4213878a3` | `40b7770777d44f5ae432042dc449fb58bd6b6f19e97d51e25f8d3bd4213878a3` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:11+08:00 | BYTE_MATCH |
| 3 | D03 | P2_FUNDING_TRANSMISSION_MAP.md | 25870 | 25870 | `55533b9127bd44c2ab169c1292883fc0cd0c01400f6f8b595a44e9091a220ce8` | `55533b9127bd44c2ab169c1292883fc0cd0c01400f6f8b595a44e9091a220ce8` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:12+08:00 | BYTE_MATCH |
| 4 | D04 | P2_POLICY_EVENT_TIMELINE.csv | 29866 | 29866 | `dc6740c5ca1edb673c12d923414d7f0ec0c3f7b8f5b7f00137b200c818f77bd6` | `dc6740c5ca1edb673c12d923414d7f0ec0c3f7b8f5b7f00137b200c818f77bd6` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:13+08:00 | BYTE_MATCH |
| 5 | D05 | P2_SOURCE_REGISTER.csv | 27859 | 27859 | `b58795c5c0bca43d3a8668b21bc427a876dcf1feee6b4e5d7761ede799883f6d` | `b58795c5c0bca43d3a8668b21bc427a876dcf1feee6b4e5d7761ede799883f6d` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:14+08:00 | BYTE_MATCH |
| 6 | D06 | P2_UNKNOWN_AND_CONFLICT_REGISTER.md | 20141 | 20141 | `75581989a4170e1d0cf06d1f471806a2753009f912a7934e8597d35e00ab8037` | `75581989a4170e1d0cf06d1f471806a2753009f912a7934e8597d35e00ab8037` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:16+08:00 | BYTE_MATCH |
| 7 | D07 | P2_FINAL_REVIEW.md | 23776 | 23776 | `f1b54a198dcf5f27335de59111d9f117b1263aff10cc583f83a05a73c30071d6` | `f1b54a198dcf5f27335de59111d9f117b1263aff10cc583f83a05a73c30071d6` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:17+08:00 | BYTE_MATCH |
| 8 | D08 | P2_V1.0.3_SHA256_MANIFEST.csv | 4896 | 4896 | `85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161` | `85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:18+08:00 | BYTE_MATCH |
| 9 | R01 | P2_V1.0.3_BASELINE_INVENTORY.md | 11069 | 11069 | `f855f1d5f939d9dabee50ed437406e3acb9affd6230ac5a67bfa91a3bfcd70ce` | `f855f1d5f939d9dabee50ed437406e3acb9affd6230ac5a67bfa91a3bfcd70ce` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:19+08:00 | BYTE_MATCH |
| 10 | R02 | P2_V1.0.3_REMEDIATION_REGISTER.csv | 12169 | 12169 | `1ca1c78e89730158710aee24c6d83cff7fec4710cf7244769695933da8d703ba` | `1ca1c78e89730158710aee24c6d83cff7fec4710cf7244769695933da8d703ba` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:20+08:00 | BYTE_MATCH |
| 11 | R03 | P2_V1.0.3_CHANGELOG.md | 5977 | 5977 | `7c9ecdb3675e7464e10b84faaeaf8843ed297ff66f3d4493b184b4a79f003a45` | `7c9ecdb3675e7464e10b84faaeaf8843ed297ff66f3d4493b184b4a79f003a45` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:21+08:00 | BYTE_MATCH |
| 12 | R04 | P2_V1.0.3_POLICY_VALIDITY_UPDATE_REPORT.md | 7463 | 7463 | `ca2819e12b8a06097fa8c67f4c629e91196aa92ac34bb089cecb072ac597f5e0` | `ca2819e12b8a06097fa8c67f4c629e91196aa92ac34bb089cecb072ac597f5e0` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:22+08:00 | BYTE_MATCH |
| 13 | R06 | P2_V1.0.3_HASH_CHAIN_DESIGN.md | 5526 | 5526 | `644f2ba0d0037584a715bf21bcfa3133c1bf89259f8b77fddf4adfd47f0eb632` | `644f2ba0d0037584a715bf21bcfa3133c1bf89259f8b77fddf4adfd47f0eb632` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:23+08:00 | BYTE_MATCH |
| 14 | R07 | P2_V1.0.3_SHA256_MANIFEST.csv | 4896 | 4896 | `85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161` | `85571ec18ba457483fb8c83d112b0b59dbfb5390bd4f5d6c8fa477c513ef3161` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:24+08:00 | BYTE_MATCH |
| 15 | R08 | P2_V1.0.3_HASH_CHAIN_VERIFICATION.md | 12564 | 12564 | `270dd9650d560968f348facb8dd17abeb04071e989ffc2976f0baa6237c0dab0` | `270dd9650d560968f348facb8dd17abeb04071e989ffc2976f0baa6237c0dab0` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:25+08:00 | BYTE_MATCH |
| 16 | R09 | P2_V1.0.3_REGRESSION_REPORT.md | 4142 | 4142 | `23a12f3f02dbbf25f0e4ec3a38ba51df5b61708ac413ecc4a3101c395db59522` | `23a12f3f02dbbf25f0e4ec3a38ba51df5b61708ac413ecc4a3101c395db59522` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:26+08:00 | BYTE_MATCH |
| 17 | R10 | P2_V1.0.3_CROSS_FILE_CONSISTENCY_REPORT.md | 3818 | 3818 | `ee1cbd074c5bb5cce7a61aaa946d6b2738a9edde347e0cb4a60bbcb760d0419c` | `ee1cbd074c5bb5cce7a61aaa946d6b2738a9edde347e0cb4a60bbcb760d0419c` | EQUAL_BYTE_FOR_BYTE | 2026-12-30T18:13:27+08:00 | BYTE_MATCH |

## 2. 统计与说明

- 17项中 BYTE_MATCH=17，BYTE_MISMATCH=0，NOT_VERIFIED=0，NOT_APPLICABLE=0。
- 唯一本地文件数：16（D08与R07为 `P2_V1.0.3_SHA256_MANIFEST.csv` 的同一文件两个嵌入位置，不计为两个独立文件）。
- 证据文件：R02 CSV（逐项包含本地路径、R12字节区间、大小、双SHA-256、比较结果、核验时间、方法与状态）。
- 结论：17个嵌入位置全部与V1.0.3本地对应文件逐字节一致；本核对仅确认R12本地发布件与V1.0.3本地独立文件的一致性，不替代GitHub远端原始字节核验。
````

## R04 R04_P2_V1.0.3_GITHUB_RAW_BYTE_VERIFICATION.md（历史V1.0.3 GitHub远端原始字节核验边界报告）

````
# P2 V1.0.3 GitHub远端原始字节核验报告（WP03/R04：历史V1.0.3提交边界）

- 任务编号：POLICY-CAPITAL-MONITOR-01-P2-V1.0.3-POST-RELEASE-EVIDENCE-REPAIR-01
- 核验执行时间：2026-12-30T18:14:25+08:00（UTC+08:00）
- 核验对象：任务书指定的V1.0.3历史发布事实（仓库 `zhiyuejialuda-netizen/quant-system`、分支 `main`、历史Commit `e8de245e52ddc8f9ee28195e24816e751b31c0ab`、文件 `合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3_合并审查阅读件.md`）。

## 1. 本地固定对象与Git对象标识

- 本地路径：`C:\Users\furor\Desktop\quant-doubao\POLICY-CAPITAL-MONITOR-01\P2\V1.0.3\合并版_POLICY-CAPITAL-MONITOR-01_P2_V1.0.3_合并审查阅读件.md`
- 本地字节数：**267890**
- 本地SHA-256：**`19d21ae13bc41f639531cdcc8bb4be66ee348cfb0c2cb3261fb0cfedab0f5d4d`**
- 本地按 `sha1("blob "+len+"\0"+bytes)` 计算的Git Blob SHA：**`abbbbe68baea6d6f44a0753c8602e953520af6e0`**
- 任务书给定历史Git Blob SHA：`abbbbe68baea6d6f44a0753c8602e953520af6e0`。
- 关系：本地计算的Git Blob SHA与任务书给定Blob SHA 一致。该一致性只证明本地R12内容与任务书记载的Blob标识相匹配，不证明当前GitHub仍存有该对象。
- 口径说明：Git Blob SHA为Git对象SHA-1标识；SHA-256是对原始字节的密码学摘要，两者不得混用。

## 2. GitHub API只读探测结果

- 仓库元数据：`created_at = 2026-12-30T02:46:01Z`；`pushed_at = 2026-12-30T02:47:45Z`；`updated_at = 2026-12-30T02:46:04Z`；`size = 0`。
- 当前可见提交数（`/commits?per_page=100`）：**1**。
- 唯一可见提交：`a1fda99db9fd72ac719063e76551e518e648aba2`，提交时间 `2026-12-30T02:47:45Z`，message=`docs: initial redacted snapshot`。
- 当前`main`根目录内容：`README.md`（file，79 bytes，blob `f8fd33c19cc9d46b354a57db45f28a59008b8dc7`）。
- 历史Commit查询：`GET /repos/.../commits/e8de245e52ddc8f9ee28195e24816e751b31c0ab` → HTTP 422。
  - 返回错误原文：`gh: No commit found for SHA: e8de245e52ddc8f9ee28195e24816e751b31c0ab (HTTP 422)`
- 历史Git Blob查询：`GET /repos/.../git/blobs/abbbbe68baea6d6f44a0753c8602e953520af6e0` → HTTP 404。
  - 返回错误原文：`gh: Not Found (HTTP 404)`
- 当前`main`指定路径查询：原V1.0.3合并文件名在当前根目录返回404；根目录仅README.md。

## 3. 远端原始字节核验结论

| 核验项 | 结果 |
|---|---|
| 指定历史Commit e8de245... 当前是否可访问 | NO（HTTP 422，No commit found） |
| 指定历史路径在当前main是否存在 | NO（HTTP 404） |
| 历史Git Blob abbbbe... 当前是否可访问 | NO（HTTP 404） |
| 历史远端原始字节 | **REMOTE_RAW_BYTES_NOT_VERIFIED / INACCESSIBLE** |
| 历史远端字节数 | INACCESSIBLE（未取得远端原始字节，不以本地值冒充远端值） |
| 历史远端SHA-256 | INACCESSIBLE（未取得远端原始字节，不能声称远端SHA-256已通过） |
| 本地R12字节数 / SHA-256 | 267890 / `19d21ae13bc41f639531cdcc8bb4be66ee348cfb0c2cb3261fb0cfedab0f5d4d`（本地复算） |
| 历史发布状态（V1.0.3） | `GITHUB_SINGLE_DOCUMENT_PUBLISHED` 的历史记录保留于本地R05；当前GitHub远端对象不可访问，属于后续仓库重建导致的INACCESSIBLE；不得继续声称当前远端存在且已核验 |
| `GITHUB_RELEASE_VERIFIED`（历史V1.0.3远端字节） | **NO**（当前无法取得远端原始字节） |

## 4. 边界与后续发布说明
- 当前仓库创建时间（2026-12-30T02:46:01Z）晚于V1.0.3本地生成与历史提交时间（2026-12-28），且当前只有一次初始提交`docs: initial redacted snapshot`；据此可核实当前远端已不包含V1.0.3历史对象，但该事实不否定本地V1.0.3文件和历史记录的存在。
- 本报告只核验任务书指定的历史V1.0.3 Commit/Blob边界，不把GitHub页面可访问等同原始字节核验，也不将本地Blob计算结果伪装为远端核验。
- 本轮新生成并经批准发布的单文件合并审查阅读件，其真实Commit、Blob SHA、远端原始字节SHA-256及逐字节比较结果，在发布并回读后登记于R07（修订发布记录）与R08（修订最终报告）；不得与本报告的历史V1.0.3核验结果混同。
````

## R11 R11_P2_V1.0.3_REGRESSION_REPORT.md（历史成果保护性回归报告）

````
# P2 V1.0.3 发布后证据补正历史回归报告（WP07/R11）

- 任务编号：POLICY-CAPITAL-MONITOR-01-P2-V1.0.3-POST-RELEASE-EVIDENCE-REPAIR-01
- 生成时间：2026-12-30T18:15:42+08:00（UTC+08:00）
- 说明：执行方回归自检，不替代独立复核；只读检查V1.0.3副本，未修改历史版本或政策内容。

## 1. 回归检查明细

| 编号 | 检查项 | 结果 | 证据摘要 |
|---|---|---|---|
| P1-01 | 原CSV字节和SHA-256一致性（BOM+CRLF结构） | PASS | D01/D04/D05均为UTF-8 BOM+CRLF；V1.0.3副本未改动，哈希见原始R07清单。 |
| P1-02 | T06第一次融资保证金调整来源及S048/S052跨文件引用 | PASS | D05保留S048并新增S052；D01 T06、D02 4.2、D03 2.7、D04 PE-22/PE-27、D06 C17、D07均引用并区分历史/现行。 |
| P1-03 | PE-21公告日2025-04-03与生效日2025-07-07 | PASS | D04 PE-21=2025-04-03/2025-07-07；D01/D02/D03/D05/D07同步。 |
| P2-01 | PE-25首期3000亿元与2025-05-07起合并8000亿元分阶段表述 | PASS | PE-25 pre_status保留2024-10首期3000亿元与2025-05-07起合并8000亿元共用额度分阶段表述；D01/D02/D03一致。 |
| P2-02 | “不设固定额度”不再作为确定事实 | PASS | D02/D04 PE-25/D07均未将“不设固定额度”写成确定事实，保留“未公布固定额度/充足额度保障”。 |
| P2-03 | 转融券公告日2024-07-10与实施日2024-07-11分离 | PASS | D01 T06 start_date为2024-07-11；D04 PE-04公告/生效分列；D02/D07一致。 |
| P2-04 | SFISF期限1年/展期补引S003 | PASS | D02 3.2、D04 PE-24、D06 U09均含S003引用。 |
| P2-05 | S035使用含“可根据银行需要展期”的官方转载原文 | PASS | S035 URL为上海市委金融办转载央行原文；supported_claims含“可根据银行需要展期”。 |
| P2-06 | PE-08补引S023并改为21家全国性金融机构 | PASS | PE-08 source_ids含S023；主体表述为21家全国性金融机构。 |
| P2-07 | 证金公司职能与转融通办法来源 | PASS | D05含S050/S051；D06 C16、D07 3.1引用分离；S010直链保留。 |
| P2-08 | S047标题与S045公告编号归属 | PASS | S047使用页面原标题；S045不承载公告编号；S049登记央行公开市场业务公告〔2024〕第6号。 |
| P2-09 | S010 URL为通知正文直链 | PASS | S010 URL为通知正文直链。 |
| P2-10 | 902家/1110单与约4400亿元省略“加国新、诚通” | PASS | D03 2.5、D04 PE-23、D07 2.5均含“加/加上国新、诚通”口径。 |
| P2-11 | “人民银行不承担最终股票投资损失”不再标为官方口径 | PASS | D03明确标为制度推断；D01风险栏注明结构化推断。 |
| P2-12 | 2024-10首批申请额度超2000亿元（合计口径） | PASS | D01 T02 amount_requested与D02金额表补充2000亿元合计口径、非操作金额。 |
| 补正-1 | 证金公司分类边界 | PASS | D01 T01仍将证金公司排除于当前常态化直接权益投资主体；T06保留转融通角色；D06 C16保留。 |
| 补正-2 | SFISF三阶段机制 | PASS | D02 3.2、D03 2.3保持阶段1资产互换、阶段2后续融资、阶段3自主用途的划分。 |
| 补正-3 | 中债信用增进代理角色和风险责任边界 | PASS | D06 U08、D07保留代理执行机构定位与责任分担UNKNOWN。 |
| 补正-4 | 再贷款100%支持比例分母与自有资金比例 | PASS | D06 C12、D01 T03保留“符合条件银行贷款本金的100%”分母及30%→10%口径。 |
| 补正-5 | T06公告日与生效日分离 | PASS | PE-22 2026-01-14/2026-01-19、PE-27 2026-11-22/2026-11-30；D01/D02/D03/D07同步。 |
| EXTRA-1 | D05来源编号唯一连续、54条来源均有非空核验状态 | PASS | 共54条；重复=0；连续=True |
| EXTRA-2 | 跨文件来源引用均可解析 | PASS | 未解析引用=[] |
| EXTRA-3 | D01/D04/D05字段与行数保持 | PASS | 8行×35列；32行×16列；54行×14列 |
| EXTRA-4 | S048历史废止与S052现行状态正确 | PASS | S048=REVOKED_OR_REPEALED(2026-01-19至2026-11-30,替代P2-S052)；S052=CURRENT_EFFECTIVE(2026-11-22发布/2026-11-30生效) |
| EXTRA-5 | S018保留PARTIAL且D07未超出证据范围 | PASS | S018仍为PARTIAL；D07改引S053/S054；S053/S054官方原文支持全资子公司关系 |
| EXTRA-6 | D02/D03/D06/D07版本头为V1.0.3 | PASS | 四份Markdown版本头均已更新 |
| EXTRA-7 | V1.0.3原始研究文件及R12哈希未被本轮修改 | PASS | 原始R07清单14项复算不一致=[]；原始R12哈希未变=True |
| EXTRA-8 | V1.0.1与V1.0.2历史版本未被修改 | PASS | V1.0.1 9项未变=True；V1.0.2 19项/18个唯一文件哈希未变=True；异常101=[]；异常102=[] |
| EXTRA-9 | R02 17项嵌入块逐字节核验全为BYTE_MATCH且唯一16文件 | PASS | 17/17 BYTE_MATCH；唯一文件16；原始R07清单14/14实际哈希一致 |

## 2. 统计与结论

- 检查总数：29；PASS：29；FAIL：0。
- 15项原缺陷（P1-01—P1-03、P2-01—P2-12）：15/15 PASS。
- 五项历史补正：5/5 PASS。
- S048历史废止关系与S052现行80%规则、S018 PARTIAL限定、D01—D08引用、原始R07/R08嵌入关系、47条原有来源及后续新增S048—S054来源状态、文件名/版本/日期/文号/来源编号、V1.0.1/V1.0.2历史版本保护均已复核。
- 结论：20项历史回归全部PASS，扩展完整性检查全部PASS；本轮未发现破坏既有政策研究和历史整改成果的回归缺陷。
````
