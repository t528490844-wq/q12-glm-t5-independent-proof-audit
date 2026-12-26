# 14 项门禁独立复核（任务 I）

基准：T4 冻结门禁（{PASS 1, NOT PASS 6, NOT PROVEN 3, NOT RUN 1, BLOCKED 3}）+ T5 收敛结论（维持 NOT PASS，7 条理由）。

| # | 门禁项 | 当前状态 | GLM 独立复核 | 最小缺失条件 |
|---|---|---|---|---|
| 1 | 18/18 数学证明 | NOT PASS | 维持（有据：0/18 全域 PROVEN） | UG-TORSO/CLAV/HAND/HEAD 四缺口闭合 |
| 2 | 六个复杂部件 | NOT PASS | 维持 | 同上 |
| 3 | 144 项软件证书义务 | NOT PROVEN | 维持（L4=0/216 复数一致） | L4>0 须生产实现+正式测试 |
| 4 | 严格 iff | NOT PASS | 维持（生产未实现） | 3 个精确接口实现+全域证明 |
| 5 | 精确等号 | NOT PROVEN | 维持（引理仅结点族） | 全域精确等号判定 |
| 6 | 根隔离与候选完整性 | NOT PASS | 维持 | CLAV/HAND 候选完备 |
| 7 | binary64 与超越函数 | NOT PROVEN | 维持（T5 量化偏差 4.35E-17 支持该状态） | 全域误差传播证明或 Owner 语义裁定 |
| 8 | 研究证据真实性 | NOT PASS | 维持（上游 8 类 CONFIRMED；T5-FROZEN-01/F-T5A-01 记录在案） | 上游弱断言清零+发布管道一致性 |
| 9 | 正式测试 | NOT RUN | 维持 | Owner 授权 G2 后执行 |
| 10 | 基线完整性 | PASS | **维持 PASS（本审计核对冻结 SHA 与第一手基准一致）** | — |
| 11 | 规则版本一致性 | BLOCKED | 维持 | G1 规格锁签批 |
| 12 | 生产接口一致性 | BLOCKED | 维持（regions.js 导出数仍 34——T5 引证） | DOC-11 裁定+接口实现 |
| 13 | 变更授权 | BLOCKED | 维持 | Owner 签署 |
| 14 | 未解决问题 | NOT PASS | 维持 | 技术未完成+授权阻断清零 |

**无错误放行风险识别：全部 14 项状态与底层证据一致，无降门槛换绿 ✓。G-P2F-PROOF 独立结论=NOT PASS（14-FINAL-GATE-VERDICT.md 详述）。**
