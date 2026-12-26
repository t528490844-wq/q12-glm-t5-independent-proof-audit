# 独立复核过程、命令、输入与输出摘要（任务 13）

## 获取命令（设备端直连，全部只读）
```
# T5：index 168 href → 68 平铺件下载（urllib, UA=q12-t5-audit/1.0, timeout 25s）
python dl.py   # out: ~/.capy/work/t5-audit/snap/  每件+ .sha 记录
# G2：index 单引号 href → 2 件（GPT-READ-FIRST.txt 3606B, REVIEW-MANIFEST.json 96073B）
python dl_g2.py  # out: ~/.capy/work/t5-audit/g2snap/
# 校验：T5 19-manifest.json 166 条目按 basename 映射 → 48 条 sha-ok，~118 条目平面化不可取（F-T5A-01）
```
## 复核动作清单
1. T4 全量快照（上轮 185/186 SHA 校验）与 T5 冻结复检数值交叉：唯一失配件与 SHA 数值完全一致（02b11e6b…/1ce622d8…）——**两独立方（GLM 上轮 / T5 本轮）同一发现，互证 ✓**。
2. T5 各核心报告逐件深读（00–09）并与 T4/T3/T2 材料对表（01 追踪矩阵）。
3. T5 独立性声明的静态抽查：oracle/fixed imports 全标准库、def 名级检查（GLM 上轮）+ T5 AST 级零共享声明——两口径记录在案。
4. 216 矩阵逐格复数（L1=216/L2=60/L3=216/L4=0/L5=0）并生成 07-CSV。
5. EXECUTION-SUMMARY 19 runs 核对（失败保留+退出码如实）；14-automated-consistency-audit.json（T5 版 66/66，排除自指 4 件规则确认）。
6. G2 历史包仅读取 2 件并标注"历史证据，不覆盖 T4/T5"。
## 未运行项（禁止项）
- 未运行 T4/T5 任何脚本；未运行任何 Q-12 数学算法；未探测开发工作区；未修改任何文件（本任务目录与 scratch 除外）。
