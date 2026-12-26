# Q12-GLM-T5-INDEPENDENT-PROOF-AUDIT-04 — T5 全链条证据复核与 T6 缺口基线冻结

任务编号：`Q12-GLM-T5-INDEPENDENT-PROOF-AUDIT-04`（GLM 独立审计；GPT 交叉复核；Owner 决策）。
与开发正在执行的 T6 完全隔离：只读六套 Owner 指定公开固定材料，未扫描/读取/监控开发工作区，未运行任何 Q-12 数学算法或测试。

## 六套材料获取与核验状态
| # | 材料 | 状态 |
|---|---|---|
| 1 | q12-glm-historical-evidence-trace-01（GLM 第一轮历史证据追踪，24 件） | PASS（本 GLM 交付的第一手基准，SHA 在手；站点逐字节一致性已于第二轮补充核验 24/24 MATCH） |
| 2 | q12-p2.1-second-round（第二轮） | PASS（第一手本地原件 SHA 基准 + 公开快照） |
| 3 | q12-p2.1-third-round（第三轮） | PASS（公开快照核心件；manifest/SHA 清单曾截断，本轮经设备直连确认 T3 基线副本在 T4 包内嵌（t3-baseline-data/，SHA 记录于 T4 清单），未混用） |
| 4 | q12-p2.1-fourth-round-proof-closure（T4） | PASS（362 manifest 条目全量下载，185/186 SHA 匹配；唯一失配 14-automated-consistency-audit.json=F-R4A-01，与 T5 复现一致） |
| 5 | q12-p2.1-fourth-round-evidence-verification-and-proof-closure（T5，68 件） | **PARTIAL（F-T5A-01）**：全部 68 平铺件已下载；按 manifest 166 条目路径核验仅 48 条可对（核心报告与脚本全在内）；T5 站点将子目录平面化，多 run 同名日志（12-execution-logs 下 ~118 条目）无法按路径独立获取，标注 UNVERIFIED（不以推定代替核验） |
| 6 | q12-p2.1-g2-readiness（G2 历史准备包，2 件） | PASS（GPT-READ-FIRST.txt + REVIEW-MANIFEST.json 仅作历史证据；其早期结论不覆盖 T4/T5，见 01 §A.4） |

## 结论摘要（详细见各件与 14-FINAL-GATE-VERDICT.md）
- T5 已独立证明的局部命题：HEAD 次数界（36 紧/II=6/统一 36，且修复了 T4 Bareiss 交叉核验非独立构造的缺陷）、HEAD 极点未除法分类与 Sturm 链（12 组特化）、TORSO 双实现 AST 级独立性与 15/15 证书级一致性、CLAV I₀ 双向一般闭集恒等式（10 状态机检）、HAND 镜像等距引理与 20/20 胶囊非凸见证、T4 冻结包自指漂移定位（T5-FROZEN-01，与 GLM 上轮 F-R4A-01 相互印证）。
- 四项数学缺口全部真实存在且仍为阻断项：UG-TORSO-01（全域候选完备+有限终止）、UG-HEAD-01（全参数族 QE）、UG-CLAV-01（Γ 可执行候选/根隔离/精确等号）、UG-HAND-01（palm 超越域/路径 B CONDITIONAL）。
- 216 义务：L1=216、L2=60、L3=216、L4=0、L5=0（GLM 逐格复数与 T4/T5 声明一致；07 CSV 逐项）。
- **G-P2F-PROOF：NOT PASS 维持（独立复核确认；无充分依据改 PASS）**。
- 新发现：F-T5A-01（T5 站点平面化致 118 条目不可按路径核验）、F-T5A-02（T4 本地冻结 364 件 vs T4 站点 362+2 清单的口径差，轻微，建议 Owner 关注）。

## 限制
- 未重放任何 T4/T5 运行（禁止运行）；执行真实性以 SHA 记录链 + EXECUTION-SUMMARY（19 runs 含失败保留）+ meta 双核验为限，记录一致性强、执行真实性剩余部分 UNVERIFIED。
- G2 早期包仅 2 件（READ FIRST + 96KB REVIEW-MANIFEST），其历史"18/18 PROVEN、0 OPEN"结论的证据强度不匹配已列入 01 §A.4。
