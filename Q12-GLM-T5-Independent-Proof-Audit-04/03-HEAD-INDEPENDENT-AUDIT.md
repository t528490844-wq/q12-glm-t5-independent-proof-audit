# HEAD 全参数族证明审计（任务 C）

对象：T4 符号复算 + T5 独立构造复算（t5_head_independent/poles/sturm）。

## 关键进步（T4→T5）
- **T4 缺陷（T5 发现）**：冻结 `head_symbolic_recompute.py` 的 Bareiss 交叉核验**重用同一 MPoly C/L 推导，仅在结果层换 Bareiss——不是从原始几何独立构造**。T5 以 `t5_head_independent.py`（不导入 T4 三脚本）从冻结几何常量直接构造一元系数形式 C/L 并复算——**独立构造缺陷已修复 ✓（T5 对 T4 的实质性纠正，历史演进链合理）。**
- 次数界：Piece I deg_v R=36（最高项非零常数，与冻结符号常数比值精确 1）、Piece II=6（比值精确 1）、统一 36 ✓。6 组参数×2 段 = 12 组特化全一致。
- 极点/退化（未除法系统）：rx²=2401/160000≠rz²=961/62500 ⟹ 双极点不可能；λ=-rx²/-rz² 分支的可行条件（E_x/E_z+H≥0）精确分类；12 组中仅 Piece I axis_py_at_center 两极点可行（与 T4 lambda_pole 分类一致）✓。
- 分段端点：v=1/4 处 G,G' 连续而 G'' 跳变（-86/25≠-2）——C¹ 非 C² 无间断 ✓；v=±1 端点极点由曲面退化分支覆盖 ✓。
- Sturm 链（12 组特化 PROVEN）：精确 Fraction、端点根完全因式除尽计数、重根 gcd/Yun 分层一致（I generic 36→sf 33/gcd 3 与 T4/第三轮一致 ✓）、80bit 精确二分隔离、候选回代 C(λ,v)∋0+表面残差∋0+极点区间不含 0、常规根 CERTIFIED/极点根 POLE_INTERVAL_UNRESOLVED。

## 证明范围四层区分
- **次数界已证明（研究层 PROVEN，T5 独立构造）** ✓。
- **12 组有理参数特化已验证（PROVEN 限定于该 12 组）** ✓。
- **全参数族候选完备：NOT-PROVEN**——从 12 组特化到全参数族 (pu,pv,py_off) 的推广**不存在合法自动推导**（符号 Sturm 链的符号条件分支随参数连续变化，需符号 QE/临界条件分析，T5 如实标注 UG-HEAD-01）。
- **全参数族根数与符号行为已证明：NOT-PROVEN**。
**12 组特化≠全参数族证明 ✓（T4/T5 均未越界）。**

## 结论
HEAD 次数界与有限特化证明链：**PARTIAL→研究层 PROVEN（有据）**；全域：**NOT-PROVEN**。门禁第 1 项中 HEAD 贡献维持 NOT PASS 合理。
