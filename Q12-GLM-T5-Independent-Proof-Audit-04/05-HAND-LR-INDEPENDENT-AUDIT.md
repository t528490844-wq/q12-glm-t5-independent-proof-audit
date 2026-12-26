# HAND_L/R 超越域与交线证明审计（任务 E）

对象：T5_hand_sym_v3（独立从冻结 regions.js L29–32/L132–140/L165–245 推导）。

## 逐项判定
1. **镜像等距：PROVEN（非默认假设）**——对精确 c=cos(21/100), s=sin(21/100)：L 掌心 q_L=rotY(lx,lz,-0.21)，R 在 (-x,y,z) 处 q_R=(-q_L[0], q_L[1])；椭球二次型关于 q0 为偶 ⟹ 掌心成员/距离精确不变；fingerSegs/thumb 带 s_hand 因子 ⟹ 20 段胶囊逐点镜像。**HAND_L(x,y,z)=HAND_R(-x,y,z) 在 K=ℚ(cos,sin) 上被证明 ✓（GLM 上轮 F-R4A-02 缺口被 T5 闭合）。**
2. **20/20 胶囊非凸见证：PROVEN**——每手 10 段（4 指×2+拇指×2）均有精确有理 P1,P2∈Ω_seg、中点∉Ω_seg；根因=taperedCapsuleContains 的 t-clamp+线性半径 ⟹ 内凹折痕（非凸截锥）——**凸性简化依赖被精确排除 ✓。**
3. **掌心超越域精确定义**：K=ℚ(cos(21/100),sin(21/100))；Lindemann–Weierstrass ⟹ cos(21/100) 超越；HL-1 结构零判定+HL-2 Taylor 区间符号判定保证四则/符号 oracle 有限终止（不再依赖未证的 η_rat 闭式下界）✓。
4. **胶囊×掌心交线求解：NOT-PROVEN**（一般次数≤4、系数在 K；全族根隔离未做）。
5. **Sturm/QE 合法性：PARTIAL**——K 上高次 Sturm 系数爆炸曾发生，主路径改为 HL-3 RCF QE/CAD（可判定性框架成立，程序未实现）。
6. **接缝/退化/切触/重合/多重交线：PARTIAL**（编目完成，全族算法证明未做）。
7. **路径 B：CONDITIONAL 维持（精确数值证据）**——binary64 Math.cos(0.21)/Math.sin(0.21) 精确十进制偏差 |Δcos|≈2.54E-17、|Δsin|≈1.50E-17、**c²+s²-1=4.3477…E-17≠0 ⟹ binary64 旋转不是精确等距**。除非 Owner 明确裁定"精确 SDF 按 binary64 谓词绑定"（属修改几何语义），生产须用超越区间认证；K_safe=59 保守回退被 OD-P2F-04=not_applicable 禁止 ✓。
8. **binary64 语义与数学实数精确的区别：已被 T5 显式量化 ✓**——极小偏差未被当作零，未用 epsilon 吞并 ✓。

## 结论
数学可判定性框架（HL-1/2/3/8）成立；镜像等距+非凸见证 **PROVEN（有据）**；palm 交线/QE/路径 B/精确等号 **NOT-PROVEN/CONDITIONAL**。**未以保守下界替代精确能力 ✓。**
