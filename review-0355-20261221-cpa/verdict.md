# 交叉验证记录（2026-12-21 03:55轮 · CPA仓）
- 验证方式：DeepSeek（deepseek-chat）异模型审，prompt 见 prompt.txt，原始返回见 review-raw.txt，逐条结论见 review.txt。
- 首轮结论：C1–C5、C7–C12 共 11 条 CONFIRMED；C6 一条 FLAG，VERDICT: FAIL。
- 回源裁定：C6 驳回（审方误报／语义过度求精）——Cornell LII 第 6091 条编纂注 1970 年条逐字载明「Subsec. (b)(4). Pub. L. 91-614, § 101(i)(2) permitted the executor, who desires to file an estate tax return in person, to do so by hand carrying it to the appropriate internal revenue district office」，即 (b)(4) 正是手递款、1970 年修正明定执行人手递遗产税表，稿件「(b)(4) 留手递通道、1970 年修正明定执行人可手递」与一手源逐项一致，无改稿。
- 一手源：26 U.S.C. § 6091（Cornell LII 现行文本＋编纂注：1954 制定、1966 年 Pub. L. 89-713 增服务中心、1970 年 Pub. L. 91-614 改 (b)(3)(b)(4)、2018 年 Pub. L. 115-141 技术清理）、Treas. Reg. § 1.6091-1。
- 算例本地复算：12＋5＋1＝18；1＋1＋2＋0＝4。
- 补译纯增核对：git diff 两篇各 +14 行、0 删除。
- 终局：PASS（C6 驳回后无未决 FLAG）。
