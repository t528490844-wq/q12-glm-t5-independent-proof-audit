# 运行器与测试真实性审计（任务 H）

对象：T4/T5 运行器与执行记录（T5 EXECUTION-SUMMARY.json 19 runs、isolation_runner.py、14-automated-consistency-audit.py v1（66 checks））。

1. **runner 真实执行目标逻辑**：T5 与 T4 同构 isolation_runner（独立 work/tmp/out/logs/home、输入 SHA 前后双核验、拒绝覆盖 run dir 退出码 97、非零退出 iff 失败）——静态读设计正确；本审计未运行（禁止）⟹ 运行级验证 UNVERIFIED（与上轮口径一致，如实保留）。
2. **失败暴露机制**：EXECUTION-SUMMARY 19 runs 含 exit_code=1 失败例（T5_clav_strat_v1、T5_torso_independence_v1、T5_torso_15cases_v1 等 v1 全部保留且 runner_all_ok=false/result_all_ok=false 字段如实）✓。
3. **恒 0/吞异常/硬编码 PASS/跳过执行**：上游 8 类问题已在 T3/T4 CONFIRMED 并被 T4/T5 运行器设计根除（静态）；T5 自动审计 66/66 checks all_ok（含镜像逐件、manifest 排除自指 4 件规则）✓。
4. **失败记录与原始输出保留**：T4 history-failed-runs + T5 v1 失败 runs 完整保留 ✓。
5. **仅凭报告声称**：未发现 T5 新增"仅文本声称"结论（每项有 run 记录+SHA）✓。
6. **测试覆盖对应数学义务**：T5 各 run 与 UG 缺口的映射明确（15/15↔TORSO 案例、12 组↔HEAD 特化、10 状态↔CLAV 恒等式、20/20↔HAND 非凸）——**覆盖的是"特化/案例/结构层"，未覆盖全域义务（与 NOT PROVEN 口径一致 ✓）。**
7. **结果绑定输入/代码版本**：meta.json 记录 private_script_sha256、输入 SHA、PYTHONHASHSEED=20261226 ✓；T5_torso_15cases 输入 SHA 与 T4 crosscheck 同源（4de0e8a3…）✓。
8. **时间/动态字段 SHA 漂移**：T5-FROZEN-01 即 T4 包审计 JSON 自指漂移（磁盘 22/22 final vs 清单 20/22 早期快照）——T5 以"先内容后清单+审计 JSON 不自含自身 SHA+排除规则"消除 ✓；**冻结包自指漂移被准确识别与隔离 ✓（未修改冻结包本身，遵守不可变要求）。**
9. **本审计对 T5 站点的核验面**：68 平铺件全下载；按 manifest 166 条目仅 48 条可路径对核（F-T5A-01：平面化致 ~118 条目不可获取——如实标记，不推定为已核验）。

**结论：上游问题 CONFIRMED；T4/T5 体系 PARTIAL（设计正确+记录链完整；运行级与 118 条目取件面 UNVERIFIED）；脚本运行成功≠数学证明 ✓（全体系未发生该混淆）。**
