# 反例、失败与未解决问题登记（任务部分）

## A. 历史反例登记（现状）
| 反例 | 来源 | 现状 |
|---|---|---|
| TORSO 3 假阳性（certified_ref cmp=+1 vs 旧实现 -1） | T3 | **已修复**（T4 根因 R1+15/15 DEF-04..07、T5 证书级复核） |
| TORSO 2 分母零 AssertionError（vendor L1238/tau=1/3） | T3 | **已修复**（R2；DEF-03/06 通过） |
| TORSO phantom 接缝 Rs=28/125 vs 17/100 | T3 | **已修复**（R3） |
| 对称面 UNRESOLVED_SYMMETRY_BRANCH（3 例） | T3 | **已修复**（R5；DEF-00..02 通过） |
| AST Store=2/Load=0（point_roots） | T3 | **已修复路径性**（T4 oracle 弃用结式；AST 扫描证据保留） |
| 上游 144 证书硬编码/288 SHA 失配/计数错位 | T3 T-09 | **部分修复**（T4 矩阵 verbatim 分列；-03 v2 对账仍未完成 GAP-06） |
| runner 恒 exit 0（run_single_logged/chain） | T3 | **已复现并修复于 T4/T5 运行器**（上游原样保留作为证据） |
| -O 断言失效 47 处 | T3/T4 | CONFIRMED（实验在案）；生产端警示保留 |
| q₀=(0,577/1000,107/2000) I₀ 伪蕴含反例 | T3 | **恒等式层已闭合**（T5 10 状态机检；见证保留） |
| binary64 旋转非等距 c²+s²-1=4.35E-17 | T5 新增 | **量化在案**；路径 B CONDITIONAL 维持 |

## B. 失败运行登记（T5 EXECUTION-SUMMARY 抽取）
- T5_clav_strat_v1（exit 1）、T5_torso_independence_v1（缺 T5_TASK_OUT）、T5_torso_15cases_v1（错误要求 lb/ub 数值相等）等 v1 失败全部保留 ✓；成功版 v2/v3 对应修正。

## C. 未解决问题（T5 §9 UG 清单，GLM 确认全部真实存在）
UG-TORSO-01、UG-HEAD-01、UG-CLAV-01、UG-HAND-01（四项数学缺口）；UG-FROZEN-01（T5-FROZEN-01 已记录不修改）；UG-GATE-01（门禁收敛 NOT PASS）。
**GLM 新增登记：F-T5A-01（T5 站点平面化 118 条目不可按路径核验）、F-T5A-02（T4 本地冻结 364 件 vs 站点 362+2 口径差）、GAP-06（-03 v2 对账延续）。**
