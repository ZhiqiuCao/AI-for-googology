# AI for Googology · 大数数学

**简体中文** · [English](./README.md)

本仓库收录 **2,932 篇** AI 生成的大数数学研究稿，每篇均有中文版和英文版，第 1209 篇另有一份英译，共 **5,865 份 PDF**。论文分为四类，中英文版本按同一主题归档。

## 按主题浏览

| 主题 | 论文对数 | 中文目录 | 英文目录 |
| --- | ---: | --- | --- |
| 大数函数增长率 | 679 | [growth-rate-zh](./growth-rate-zh/) | [growth-rate-en](./growth-rate-en/) |
| 计算复杂度 | 237 | [computational-complexity-zh](./computational-complexity-zh/) | [computational-complexity-en](./computational-complexity-en/) |
| 记号良序性 | 1,784 | [well-orderness-zh](./well-orderness-zh/) | [well-orderness-en](./well-orderness-en/) |
| 大数相关研究 | 232 | [googology-related-zh](./googology-related-zh/) | [googology-related-en](./googology-related-en/) |

[递归序数记号研究](#递归序数记号研究)按原清单序号列出 597 对论文。[递归序数记号新研究](#递归序数记号新研究)按 13 个批次列出另 651 对论文的中英文目录。[历史序数记号研究](#历史序数记号研究)收录 85 对论文。[跨语言与社区记号研究](#跨语言与社区记号研究)收录六组共 387 对论文。

[程序与形式化材料](./program/) 收录展开器、互译工具、Lean 4 和 Agda 文件等。[其他读物](./others/) 收录《大数入门》等中文资料。

## 从哪里读起

- **比较函数增长速度**　从[增长率的定义](./growth-rate-zh/FGH增长率严格定义.pdf)出发，阅读[TREE 与 tree 的增长率](./growth-rate-zh/TREE和tree序列的增长率.pdf)，再看[864 个图子式相关函数的增长分类](./growth-rate-zh/基于图子式定理的864个大数函数.pdf)。
- **研究计算复杂度**　对比[压缩连续匹配](./computational-complexity-zh/压缩连续匹配问题.pdf)和[压缩子序列判定](./computational-complexity-zh/压缩子序列问题.pdf)，看看允许跳过字符会怎样改变求解难度。更多问题见[指数塔级及以上计算复杂度专题](./computational-complexity-zh/指数塔级及以上计算复杂度的数学问题.pdf)。
- **判断展开是否终止**　对照[BMS 的良序证明](./well-orderness-zh/用PoR方法证明BMS良序.pdf)与[ωMN 的无穷降链](./well-orderness-zh/ωMN的无穷降链.pdf)。[Sω²DBMS 的不总性反例](./well-orderness-zh/Sω平方DBMS原码不总性的九列反例.pdf)和[成功展开的良基性](./well-orderness-zh/Sω平方DBMS原码所有成功轨迹的良基性.pdf)说明了为什么需要分别考察每一步能否执行、连续执行能否无限持续。
- **研究记号之间的关系**　可从[EBO 以下十一种记号的互译](./googology-related-zh/EBO以下十一种序数记号的互译.pdf)读到[IHSS 与三行 BMS 的序型比较](./googology-related-zh/IHSS与三行BMS的序型等式.pdf)，再查阅[KPM 在 BMS 中的表达](./googology-related-zh/KPM的证明论序数在BMS中的表达.pdf)。

## 怎样区分增长率与计算复杂度

以无限国际象棋为例，[有限杀函数的增长率](./growth-rate-zh/无限棋有限杀函数的增长率.pdf)研究随着棋子和坐标预算增加，必胜一方在最坏情况下需要多少步才能将杀。[有限步杀问题](./computational-complexity-zh/无限棋有限步杀问题.pdf)研究如何判定给定局面能否在指定步数内将杀，以及判定所需的计算资源。前者归入增长率，后者归入计算复杂度。

计算复杂度目录收录 207 对题名明确包含“计算复杂度”的论文，以及 30 对以算法资源、归约、可判定性或可计算性为主的相关论文。

> 这些文稿由 AI 生成，部分仍在研究中。引用具体结论前，请核对论文采用的定义、假设、证明和原始文献。

## 中英文论文对照表

展开下方主题即可打开同一篇论文的两种版本。编号 0001–1111 沿用英文文件名前缀，1112–1800 仅作索引编号。1801–2228 和 2238–2460 按批次和批内序号排列。2229–2237 按主题列在各节中。部分题名按正文补全。

### 大数函数增长率

<details>
<summary>增长层级与比较方法（27 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0005 | [78个指数塔增长率的数学问题](growth-rate-zh/78个指数塔增长率的数学问题.pdf) | [Which Mathematical Problems Require Exponential Towers of Arbitrary Height?](<growth-rate-en/0005 Which Mathematical Problems Require Exponential Towers of Arbitrary Height.pdf>) |
| 0021 | [BMS有限追平点的取值](growth-rate-zh/BMS有限追平点的取值.pdf) | [Finite Catch-Up Points for BM4 Fundamental Sequences](<growth-rate-en/0021 Finite Catch-Up Points for BM4 Fundamental Sequences.pdf>) |
| 0023 | [BMS追平函数的非递归取值](growth-rate-zh/BMS追平函数的非递归取值.pdf) | [Ω-Diagonalization of the BM4 Catching Function](<growth-rate-en/0023 -Diagonalization of the BM4 Catching Function.pdf>) |
| 0041 | [FGH增长率严格定义](growth-rate-zh/FGH增长率严格定义.pdf) | [Exact Levels and Least Upper-Bound Levels in the Fast-Growing Hierarchy](<growth-rate-en/0041 Exact Levels and Least Upper-Bound Levels in the Fast-Growing Hierarchy.pdf>) |
| 0073 | [omega至ε0增长率的数学问题](growth-rate-zh/omega至ε0增长率的数学问题.pdf) | [Mathematical Problems with Growth Rates between ω and ε₀](<growth-rate-en/0073 Mathematical Problems with Growth Rates between omega and varepsilon 0.pdf>) |
| 0119 | [ε0增长率的数学问题](growth-rate-zh/ε0增长率的数学问题.pdf) | [Mathematical Problems at the ε₀ Level](<growth-rate-en/0119 Mathematical Problems at the varepsilon 0 Level.pdf>) |
| 0159 | [不同的大数增长层次](growth-rate-zh/不同的大数增长层次.pdf) | [Large-Number Growth Hierarchies Beyond FGH, MGH, HH, and SGH](<growth-rate-en/0159 Large-Number Growth Hierarchies Beyond FGH MGH HH and SGH.pdf>) |
| 0199 | [从ε0到EBO增长率数学的问题](growth-rate-zh/从ε0到EBO增长率数学的问题.pdf) | [Fast-Growing Problems from ε₀ to EBO](<growth-rate-en/0199 Fast-Growing Problems from varepsilon 0 to EBO.pdf>) |
| 0258 | [几种超慢增长层次](growth-rate-zh/几种超慢增长层次.pdf) | [Catch-Up Ordinals for Super-Slow and Fast-Growing Hierarchies](<growth-rate-en/0258 Catch-Up Ordinals for Super-Slow and Fast-Growing Hierarchies.pdf>) |
| 0288 | [初等函数增长率可以超过任意函数](growth-rate-zh/初等函数增长率可以超过任意函数.pdf) | [Growth Bounds for Elementary Functions and the Fast-Growing Hierarchy](<growth-rate-en/0288 Growth Bounds for Elementary Functions and the Fast-Growing Hierarchy.pdf>) |
| 0363 | [可调增长率的数学问题](growth-rate-zh/可调增长率的数学问题.pdf) | [Mathematical Problems with Tunable Growth Rates](<growth-rate-en/0363 Mathematical Problems with Tunable Growth Rates.pdf>) |
| 0420 | [基本列层级互比问题](growth-rate-zh/基本列层级互比问题.pdf) | [Comparing Hierarchies with Different Fundamental Sequences](<growth-rate-en/0420 Comparing Hierarchies with Different Fundamental Sequences.pdf>) |
| 0423 | [增长任意快的解析函数](growth-rate-zh/增长任意快的解析函数.pdf) | [Computable Entire Functions Dominating a Given Fast-Growing Function](<growth-rate-en/0423 Computable Entire Functions Dominating a Given Fast-Growing Function.pdf>) |
| 0470 | [实数阶FGH](growth-rate-zh/实数阶FGH.pdf) | [Real-Order Interpolation of the Fast-Growing Hierarchy](<growth-rate-en/0470 Real-Order Interpolation of the Fast-Growing Hierarchy.pdf>) |
| 0583 | [指数塔与ε0之间的60个数学问题](growth-rate-zh/指数塔与ε0之间的60个数学问题.pdf) | [60 Mathematical Problems Between Power Towers and ε₀](<growth-rate-en/0583 60 Mathematical Problems Between Power Towers and varepsilon 0.pdf>) |
| 0993 | [超慢增长层次的追平](growth-rate-zh/超慢增长层次的追平.pdf) | [The Super-Slow-Growing Hierarchy and Its Comparison with the Fast-Growing Hierarchy](<growth-rate-en/0993 The Super-Slow-Growing Hierarchy and Its Comparison with the Fast-Growing Hierarchy.pdf>) |
| 0997 | [超现实数阶FGH的定义](growth-rate-zh/超现实数阶FGH的定义.pdf) | [Strong Surreal Fast-Growing Hierarchies](<growth-rate-en/0997 Strong Surreal Fast-Growing Hierarchies.pdf>) |
| 1000 | [超过所有递归函数的32个数学问题](growth-rate-zh/超过所有递归函数的32个数学问题.pdf) | [Mathematical Problems That Outgrow Every Recursive Function](<growth-rate-en/1000 Mathematical Problems That Outgrow Every Recursive Function.pdf>) |
| 1001 | [超限BMS追平点的取值](growth-rate-zh/超限BMS追平点的取值.pdf) | [Transfinite Catch-Up Points under BM4 Fundamental Sequences](<growth-rate-en/1001 Transfinite Catch-Up Points under BM4 Fundamental Sequences.pdf>) |
| 1033 | [追平坍缩函数](growth-rate-zh/追平坍缩函数.pdf) | [Catching Functions and Ordinal Collapsing](<growth-rate-en/1033 Catching Functions and Ordinal Collapsing.pdf>) |
| 1041 | [递归序数上的任意慢增长层次](growth-rate-zh/递归序数上的任意慢增长层次.pdf) | [Arbitrarily Slow Growth Hierarchies on the Recursive Ordinals](<growth-rate-en/1041 Arbitrarily Slow Growth Hierarchies on the Recursive Ordinals.pdf>) |
| 1042 | [递归序数增长层次的两种任意加速](growth-rate-zh/递归序数增长层次的两种任意加速.pdf) | [Two Ways to Arbitrarily Accelerate Recursive Ordinal Growth Hierarchies](<growth-rate-en/1042 Two Ways to Arbitrarily Accelerate Recursive Ordinal Growth Hierarchies.pdf>) |
| 1097 | [高于EBO增长率的数学问题](growth-rate-zh/高于EBO增长率的数学问题.pdf) | [Mathematical Problems with Growth Rates Beyond EBO](<growth-rate-en/1097 Mathematical Problems with Growth Rates Beyond EBO.pdf>) |
| 2229 | [高阶 Laver 表纱线函数的精确 Hardy 下标与分段迭代](growth-rate-zh/高阶Laver表纱线函数的精确Hardy下标与分段迭代.pdf) | [Exact Hardy Indices and Segment Iteration for Higher-Order Laver Table Yarn Functions](growth-rate-en/01_Exact_Hardy_Indices_and_Segment_Iteration.pdf) |
| 2232 | [Laver 表纱线函数 Fₘ(n) 的增长率与渐近界](growth-rate-zh/Laver表纱线函数F_m的快速增长层次与渐近界.pdf) | [Growth Rates of the Laver Table Yarn Functions Fₘ(n) and Asymptotic Bounds](growth-rate-en/05_Laver_Table_Yarn_Functions_Fm_and_Asymptotic_Bounds.pdf) |
| 2233 | [Laver 表首行周期阈值 q(n) 的快速增长层次上下界](growth-rate-zh/Laver表首行周期阈值的快速增长层次上下界.pdf) | [Fast-Growing Hierarchy Bounds for the First-Row Period Threshold q(n) of Laver Tables](growth-rate-en/06_First_Row_Period_Thresholds_in_Laver_Tables.pdf) |
| 2235 | [高阶 Laver 纱线函数与独立快速增长层次的比较](growth-rate-zh/LTY-Fn函数的增长率.pdf) | [Comparing Higher-Order Laver Yarn Functions with Independently Defined Fast-Growing Hierarchies](growth-rate-en/08_Higher_Order_Yarn_Functions_and_Fast_Growing_Hierarchies.pdf) |

</details>

<details>
<summary>Busy Beaver、极大输出与游戏中的下界（53 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0010 | [BBCT-tag函数的下界](growth-rate-zh/BBCT-tag函数的下界.pdf) | [The Busy Beaver Function for Cyclic Tag Systems](<growth-rate-en/0010 The Busy Beaver Function for Cyclic Tag Systems.pdf>) |
| 0011 | [BBdio函数的下界](growth-rate-zh/BBdio函数的下界.pdf) | [The Busy Beaver Function for Diophantine Equations](<growth-rate-en/0011 The Busy Beaver Function for Diophantine Equations.pdf>) |
| 0012 | [BBLambda的下界更新](growth-rate-zh/BBLambda的下界更新.pdf) | [The Busy Beaver Function of Binary Lambda Calculus](<growth-rate-en/0012 The Busy Beaver Function of Binary Lambda Calculus.pdf>) |
| 0013 | [BBrev函数的下界](growth-rate-zh/BBrev函数的下界.pdf) | [The Busy Beaver Function for Reversible Turing Machines](<growth-rate-en/0013 The Busy Beaver Function for Reversible Turing Machines.pdf>) |
| 0014 | [BB_Collatz函数的下界](growth-rate-zh/BB_Collatz函数的下界.pdf) | [A Busy Beaver Function for Generalized Collatz Systems](<growth-rate-en/0014 A Busy Beaver Function for Generalized Collatz Systems.pdf>) |
| 0015 | [BB_WT函数的下界](growth-rate-zh/BB_WT函数的下界.pdf) | [The Busy Beaver Function for Wang Tiles](<growth-rate-en/0015 The Busy Beaver Function for Wang Tiles.pdf>) |
| 0016 | [BCKW函数的下界](growth-rate-zh/BCKW函数的下界.pdf) | [The Busy Beaver Function for BCKW Combinatory Logic](<growth-rate-en/0016 The Busy Beaver Function for BCKW Combinatory Logic.pdf>) |
| 0026 | [Boolfuck函数的下界](growth-rate-zh/Boolfuck函数的下界.pdf) | [The Boolfuck Busy Beaver Function](<growth-rate-en/0026 The Boolfuck Busy Beaver Function.pdf>) |
| 0028 | [Brainfuck函数的下界](growth-rate-zh/Brainfuck函数的下界.pdf) | [The Busy Beaver Function for Brainfuck](<growth-rate-en/0028 The Busy Beaver Function for Brainfuck.pdf>) |
| 0031 | [busy beaver型函数的数学问题](<growth-rate-zh/busy beaver型函数的数学问题.pdf>) | [A Research Catalogue of Busy Beaver–Type Functions and Their Lower Bounds](<growth-rate-en/0031 A Research Catalogue of Busy Beaver Type Functions and Their Lower Bounds.pdf>) |
| 0032 | [BusyAgent函数的下界](growth-rate-zh/BusyAgent函数的下界.pdf) | [The Busy Agent Function on a Line](<growth-rate-en/0032 The Busy Agent Function on a Line.pdf>) |
| 0033 | [BusyBeaver相邻项的增长问题](growth-rate-zh/BusyBeaver相邻项的增长问题.pdf) | [Growth Between Consecutive Busy Beaver Values](<growth-rate-en/0033 Growth Between Consecutive Busy Beaver Values.pdf>) |
| 0035 | [CounterScript函数的下界](growth-rate-zh/CounterScript函数的下界.pdf) | [The Busy Beaver Function for CounterScript](<growth-rate-en/0035 The Busy Beaver Function for CounterScript.pdf>) |
| 0036 | [CyclicTree函数的下界](growth-rate-zh/CyclicTree函数的下界.pdf) | [The Busy Beaver Function for Cyclic Tree Rewriting](<growth-rate-en/0036 The Busy Beaver Function for Cyclic Tree Rewriting.pdf>) |
| 0038 | [Doodle函数的下界](growth-rate-zh/Doodle函数的下界.pdf) | [Finite-Program Lower Bounds for the Doodle Function](<growth-rate-en/0038 Finite-Program Lower Bounds for the Doodle Function.pdf>) |
| 0043 | [FRACTRAN函数的下界](growth-rate-zh/FRACTRAN函数的下界.pdf) | [The Busy Beaver Functions of FRACTRAN](<growth-rate-en/0043 The Busy Beaver Functions of FRACTRAN.pdf>) |
| 0050 | [Iota函数的下界](growth-rate-zh/Iota函数的下界.pdf) | [The Busy Beaver Function for the Iota Calculus](<growth-rate-en/0050 The Busy Beaver Function for the Iota Calculus.pdf>) |
| 0051 | [JavaScript大数高尔夫-主表](growth-rate-zh/JavaScript大数高尔夫-主表.pdf) | [JavaScript Large-Number Golf — An Abridged Master Table by Character Count](<growth-rate-en/0051 JavaScript Large-Number Golf An Abridged Master Table by Character Count.pdf>) |
| 0052 | [JavaScript大数高尔夫-完整论文](growth-rate-zh/JavaScript大数高尔夫-完整论文.pdf) | [JavaScript Large-Number Golf](<growth-rate-en/0052 JavaScript Large-Number Golf.pdf>) |
| 0053 | [Jot函数的下界](growth-rate-zh/Jot函数的下界.pdf) | [The Busy Beaver Function for Jot](<growth-rate-en/0053 The Busy Beaver Function for Jot.pdf>) |
| 0058 | [loader函数扩展](growth-rate-zh/loader函数扩展.pdf) | [Type-Theoretic Generalizations of Loader's Function](<growth-rate-en/0058 Type-Theoretic Generalizations of Loader s Function.pdf>) |
| 0059 | [Loader函数的上下界与增长率](growth-rate-zh/Loader函数的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds and Proof-Theoretic Growth of Loader's Function](<growth-rate-en/0059 Exact Values Asymptotic Bounds and Proof-Theoretic Growth of Loader s Function.pdf>) |
| 0066 | [MBB函数的下界](growth-rate-zh/MBB函数的下界.pdf) | [The Busy Beaver Function for Register Machines](<growth-rate-en/0066 The Busy Beaver Function for Register Machines.pdf>) |
| 0067 | [MetaRocq 中的 Loader 函数](<growth-rate-zh/MetaRocq 中的 Loader 函数.pdf>) | [The Loader Function in MetaRocq](<growth-rate-en/0067 The Loader Function in MetaRocq.pdf>) |
| 0070 | [MSigma函数的下界](growth-rate-zh/MSigma函数的下界.pdf) | [The Register-Machine MΣ Function](<growth-rate-en/0070 The Register-Machine M Sigma Function.pdf>) |
| 0079 | [peBBle函数的下界](growth-rate-zh/peBBle函数的下界.pdf) | [The Busy Beaver Function of Pebble Automata](<growth-rate-en/0079 The Busy Beaver Function of Pebble Automata.pdf>) |
| 0080 | [PostTag函数的下界](growth-rate-zh/PostTag函数的下界.pdf) | [The Busy Beaver Function for Post Tag Systems](<growth-rate-en/0080 The Busy Beaver Function for Post Tag Systems.pdf>) |
| 0083 | [Rayo函数的显式下界](growth-rate-zh/Rayo函数的显式下界.pdf) | [Explicit Lower Bounds for the Rayo Function](<growth-rate-en/0083 Explicit Lower Bounds for the Rayo Function.pdf>) |
| 0090 | [SEEQ与MEEQ函数的下界](growth-rate-zh/SEEQ与MEEQ函数的下界.pdf) | [The SEEQ and MEEQ Functions](<growth-rate-en/0090 The SEEQ and MEEQ Functions.pdf>) |
| 0094 | [SK函数的下界](growth-rate-zh/SK函数的下界.pdf) | [The Busy Beaver Function of Pure SK Calculus](<growth-rate-en/0094 The Busy Beaver Function of Pure SK Calculus.pdf>) |
| 0107 | [TT2D函数的下界](growth-rate-zh/TT2D函数的下界.pdf) | [The Busy Beaver Function for Two-Dimensional Turmites](<growth-rate-en/0107 The Busy Beaver Function for Two-Dimensional Turmites.pdf>) |
| 0108 | [TT函数的下界](growth-rate-zh/TT函数的下界.pdf) | [The Busy Beaver Function for Relative-Direction Turing Machines](<growth-rate-en/0108 The Busy Beaver Function for Relative-Direction Turing Machines.pdf>) |
| 0109 | [Unlambda函数的下界](growth-rate-zh/Unlambda函数的下界.pdf) | [The Busy Beaver Functions of Unlambda](<growth-rate-en/0109 The Busy Beaver Functions of Unlambda.pdf>) |
| 0115 | [Xi函数的上下界与增长率](growth-rate-zh/Xi函数的上下界与增长率.pdf) | [Lower Bounds and Asymptotic Growth of the Xi Function](<growth-rate-en/0115 Lower Bounds and Asymptotic Growth of the Xi Function.pdf>) |
| 0116 | [Xi函数的扩展](growth-rate-zh/Xi函数的扩展.pdf) | [Two Extensions of the Ξ Function](<growth-rate-en/0116 Two Extensions of the Xi Function.pdf>) |
| 0137 | [万智牌首回合伤害](growth-rate-zh/万智牌首回合伤害.pdf) | [A Busy Beaver Lower Bound on First-Turn Damage in Magic — The Gathering](<growth-rate-en/0137 A Busy Beaver Lower Bound on First-Turn Damage in Magic The Gathering.pdf>) |
| 0160 | [丢番图字符预算札记](growth-rate-zh/丢番图字符预算札记.pdf) | [Notes on Diophantine Character Budgets](<growth-rate-en/0160 Notes on Diophantine Character Budgets.pdf>) |
| 0208 | [任意有限阶的 Rayo 函数](<growth-rate-zh/任意有限阶的 Rayo 函数.pdf>) | [Rayo Functions of Arbitrary Finite Order](<growth-rate-en/0208 Rayo Functions of Arbitrary Finite Order.pdf>) |
| 0210 | [任意超限阶的 Rayo 函数](<growth-rate-zh/任意超限阶的 Rayo 函数.pdf>) | [Rayo Functions of Arbitrary Ordinal Order](<growth-rate-en/0210 Rayo Functions of Arbitrary Ordinal Order.pdf>) |
| 0248 | [几何冲刺是图灵完备的](growth-rate-zh/几何冲刺是图灵完备的.pdf) | [Turing Machines in Geometry Dash](<growth-rate-en/0248 Turing Machines in Geometry Dash.pdf>) |
| 0249 | [几何冲刺计算BMS](growth-rate-zh/几何冲刺计算BMS.pdf) | [The Bashicu Matrix System in Geometry Dash](<growth-rate-en/0249 The Bashicu Matrix System in Geometry Dash.pdf>) |
| 0250 | [几何冲刺计算BTBMS](growth-rate-zh/几何冲刺计算BTBMS.pdf) | [BTBMS in Geometry Dash](<growth-rate-en/0250 BTBMS in Geometry Dash.pdf>) |
| 0251 | [几何冲刺计算iblp](growth-rate-zh/几何冲刺计算iblp.pdf) | [iBLP in Geometry Dash](<growth-rate-en/0251 iBLP in Geometry Dash.pdf>) |
| 0252 | [几何冲刺计算Laver Table Yarn](<growth-rate-zh/几何冲刺计算Laver Table Yarn.pdf>) | [Laver Table Yarn in Geometry Dash](<growth-rate-en/0252 Laver Table Yarn in Geometry Dash.pdf>) |
| 0253 | [几何冲刺计算Laver Table](<growth-rate-zh/几何冲刺计算Laver Table.pdf>) | [Computing q(n) in Geometry Dash](<growth-rate-en/0253 Computing q n in Geometry Dash.pdf>) |
| 0254 | [几何冲刺计算PrSS](growth-rate-zh/几何冲刺计算PrSS.pdf) | [The Primitive Sequence System (PrSS) in Geometry Dash](<growth-rate-en/0254 The Primitive Sequence System PrSS in Geometry Dash.pdf>) |
| 0255 | [几何冲刺计算Y序列](growth-rate-zh/几何冲刺计算Y序列.pdf) | [1-Y in Geometry Dash](<growth-rate-en/0255 1 -Y in Geometry Dash.pdf>) |
| 0256 | [几何冲刺计算ω-Y序列](growth-rate-zh/几何冲刺计算ω-Y序列.pdf) | [Implementing ω-Y Sequences in Geometry Dash](<growth-rate-en/0256 Implementing omega -Y Sequences in Geometry Dash.pdf>) |
| 0569 | [扩展组合子集合函数的下界](growth-rate-zh/扩展组合子集合函数的下界.pdf) | [The Busy Beaver Function for an Extended Combinator Basis](<growth-rate-en/0569 The Busy Beaver Function for an Extended Combinator Basis.pdf>) |
| 0571 | [扩张集合论语言的 Rayo 函数](<growth-rate-zh/扩张集合论语言的 Rayo 函数.pdf>) | [Rayo Functions for Expanded Set-Theoretic Languages and Hierarchies of Truth](<growth-rate-en/0571 Rayo Functions for Expanded Set-Theoretic Languages and Hierarchies of Truth.pdf>) |
| 0814 | [理想Python高尔夫的下界](growth-rate-zh/理想Python高尔夫的下界.pdf) | [The Busy Beaver Function of Ideal Python](<growth-rate-en/0814 The Busy Beaver Function of Ideal Python.pdf>) |
| 0818 | [生命游戏最大有限终局人口的下界更新](growth-rate-zh/生命游戏最大有限终局人口的下界更新.pdf) | [Updated Lower Bounds for the Maximum Finite Final Population in Conway's Game of Life](<growth-rate-en/0818 Updated Lower Bounds for the Maximum Finite Final Population in Conway s Game of Life.pdf>) |
| 0819 | [生命游戏的长寿图案](growth-rate-zh/生命游戏的长寿图案.pdf) | [Area-Constrained Engineered Long-Lived Patterns in Conway's Game of Life](<growth-rate-en/0819 Area-Constrained Engineered Long-Lived Patterns in Conway s Game of Life.pdf>) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0001–0234（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0001 | [(2,2)稠密的上下界和增长率](growth-rate-zh/%282,2%29稠密的上下界和增长率.pdf) | [Small Values and Explicit Bounds for the (2,2)-Density Function D22(n,a)](<growth-rate-en/0001 Small Values and Explicit Bounds for the 2 2 -Density Function D22 n a.pdf>) |
| 0008 | [Arai omega1 Hydra的上下界与增长率](<growth-rate-zh/Arai omega1 Hydra的上下界与增长率.pdf>) | [Arai’s ω₁ Hydra — Exact Lifetimes, Asymptotic Bounds, and the Fast-Growing Hierarchy](<growth-rate-en/0008 Arai s omega 1 Hydra Exact Lifetimes Asymptotic Bounds and the Fast-Growing Hierarchy.pdf>) |
| 0018 | [Betti函数的上下界与增长率](growth-rate-zh/Betti函数的上下界与增长率.pdf) | [Extremal Betti Numbers of Finitely Presented Groups](<growth-rate-en/0018 Extremal Betti Numbers of Finitely Presented Groups.pdf>) |
| 0025 | [Bolzano–Weierstrass 函数的上下界与增长率](<growth-rate-zh/Bolzano–Weierstrass 函数的上下界与增长率.pdf>) | [Quantitative Bounds for the Bolzano–Weierstrass Large-Number Function](<growth-rate-en/0025 Quantitative Bounds for the Bolzano Weierstrass Large-Number Function.pdf>) |
| 0030 | [Buchholz's Hydra的上下界与增长率](<growth-rate-zh/Buchholz%27s Hydra的上下界与增长率.pdf>) | [Numerical Bounds and Fast-Growing Hierarchies for the Buchholz Hydra Function](<growth-rate-en/0030 Numerical Bounds and Fast-Growing Hierarchies for the Buchholz Hydra Function.pdf>) |
| 0034 | [Circle函数的上下界与增长率](growth-rate-zh/Circle函数的上下界与增长率.pdf) | [Friedman's Circle Function — Exact Small Values, Controlled Bad Sequences of Forests, and the Fast-Growing Hierarchy](<growth-rate-en/0034 Friedman s Circle Function Exact Small Values Controlled Bad Sequences of Forests and th.pdf>) |
| 0039 | [Dropping Hydra的上下界与增长率](<growth-rate-zh/Dropping Hydra的上下界与增长率.pdf>) | [Numerical Values, Asymptotic Bounds and Fast-Growing Levels of Dropping Hydra](<growth-rate-en/0039 Numerical Values Asymptotic Bounds and Fast-Growing Levels of Dropping Hydra.pdf>) |
| 0042 | [FGH嵌入序列的上下界与增长率](growth-rate-zh/FGH嵌入序列的上下界与增长率.pdf) | [Extremal Values and Growth Rates for Sequences of FGH Terms under Embedding](<growth-rate-en/0042 Extremal Values and Growth Rates for Sequences of FGH Terms under Embedding.pdf>) |
| 0044 | [Friedman有限树函数的上下界与增长率](growth-rate-zh/Friedman有限树函数的上下界与增长率.pdf) | [Corrections and Growth Bounds for Friedman's Finite-Tree Functions](<growth-rate-en/0044 Corrections and Growth Bounds for Friedman s Finite-Tree Functions.pdf>) |
| 0054 | [Kanamori–McAloon 函数的上下界与增长率](<growth-rate-zh/Kanamori–McAloon 函数的上下界与增长率.pdf>) | [Exact Values, Asymptotic Bounds, and Fast-Growing Levels of the Kanamori–McAloon Functions](<growth-rate-en/0054 Exact Values Asymptotic Bounds and Fast-Growing Levels of the Kanamori McAloon Functions.pdf>) |
| 0055 | [Ketonen-Solovay函数的上下界与增长率](growth-rate-zh/Ketonen-Solovay函数的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Levels of Ketonen–Solovay Functions](<growth-rate-en/0055 Asymptotic Bounds and Fast-Growing Levels of Ketonen Solovay Functions.pdf>) |
| 0062 | [Mahlo Hydra的上下界与增长率](<growth-rate-zh/Mahlo Hydra的上下界与增长率.pdf>) | [Arai's Mahlo Hydra — Exact Initial Values, Quantitative Upper Bounds, and Proof-Theoretic Growth Levels](<growth-rate-en/0062 Arai s Mahlo Hydra Exact Initial Values Quantitative Upper Bounds and Proof-Theoretic Gr.pdf>) |
| 0063 | [MAH一致性III不是快速增长函数](growth-rate-zh/MAH一致性III不是快速增长函数.pdf) | [MAH Consistency III — A Boundary Counterexample and the Growth of Threshold Functions](<growth-rate-en/0063 MAH Consistency III A Boundary Counterexample and the Growth of Threshold Functions.pdf>) |
| 0064 | [MAH一致性II不是快速增长函数](growth-rate-zh/MAH一致性II不是快速增长函数.pdf) | [Friedman's MAH Consistency II — Finite Witness Extrema and the Fast-Growing Hierarchy](<growth-rate-en/0064 Friedman s MAH Consistency II Finite Witness Extrema and the Fast-Growing Hierarchy.pdf>) |
| 0065 | [MAH一致性I不是快速增长函数](growth-rate-zh/MAH一致性I不是快速增长函数.pdf) | [Friedman's MAH Consistency I](<growth-rate-en/0065 Friedman s MAH Consistency I.pdf>) |
| 0069 | [Montalbán嵌入函数的上下界与增长率](growth-rate-zh/Montalbán嵌入函数的上下界与增长率.pdf) | [Finite Values and the Veblen Fast-Growth Rate of the Montalbán Embedding Function](<growth-rate-en/0069 Finite Values and the Veblen Fast-Growth Rate of the Montalb n Embedding Function.pdf>) |
| 0071 | [n3 n4 的上下界](<growth-rate-zh/n3 n4 的上下界.pdf>) | [Explicit Fast-Growing Hierarchy Bounds for Friedman's Long Finite Sequences](<growth-rate-en/0071 Explicit Fast-Growing Hierarchy Bounds for Friedman s Long Finite Sequences.pdf>) |
| 0077 | [Papafilippou超限worm的上下界与增长率](growth-rate-zh/Papafilippou超限worm的上下界与增长率.pdf) | [Exact Values and Fast-Growing Levels of Papafilippou's Transfinite Worm Functions](<growth-rate-en/0077 Exact Values and Fast-Growing Levels of Papafilippou s Transfinite Worm Functions.pdf>) |
| 0078 | [Paris-Harrington函数的上下界与增长率](growth-rate-zh/Paris-Harrington函数的上下界与增长率.pdf) | [Finite Values, Explicit Bounds, and ε₀ Growth of the Paris–Harrington Function](<growth-rate-en/0078 Finite Values Explicit Bounds and varepsilon 0 Growth of the Paris Harrington Function.pdf>) |
| 0086 | [Regal函数的上下界与增长率](growth-rate-zh/Regal函数的上下界与增长率.pdf) | [The Regal Large-Number Function — Exact Initial Values, Quantitative Bounds, and Classification in the Fast-Growing Hierarchy](<growth-rate-en/0086 The Regal Large-Number Function Exact Initial Values Quantitative Bounds and Classificat.pdf>) |
| 0087 | [S2定理函数的上下界与增长率](growth-rate-zh/S2定理函数的上下界与增长率.pdf) | [An Eventual Γ₀-Level Lower Bound and an Exact Fast-Growth Classification for the S2 Function](<growth-rate-en/0087 An Eventual Gamma 0 -Level Lower Bound and an Exact Fast-Growth Classification for the S.pdf>) |
| 0088 | [SCG(1) 与 SCG(2) 的上下界](<growth-rate-zh/SCG%281%29 与 SCG%282%29 的上下界.pdf>) | [Pointwise Bounds on SCG(1) and SCG(2)](<growth-rate-en/0088 Pointwise Bounds on operatorname SCG 1 and operatorname SCG 2.pdf>) |
| 0089 | [SCG增长率大于BO](growth-rate-zh/SCG增长率大于BO.pdf) | [Estimates of the Fast-Growing Levels of the Subcubic Graph Functions](<growth-rate-en/0089 Estimates of the Fast-Growing Levels of the Subcubic Graph Functions.pdf>) |
| 0091 | [sgap与wgap的上下界与增长率](growth-rate-zh/sgap与wgap的上下界与增长率.pdf) | [Exact Small Values and Fast-Growing Bounds at ψ₀(Ω_ω) for Strong and Weak Gap Tree Functions](<growth-rate-en/0091 Exact Small Values and Fast-Growing Bounds at psi 0 Omega omega for Strong and Weak Gap .pdf>) |
| 0095 | [SMAH一致性II不是快速增长函数](growth-rate-zh/SMAH一致性II不是快速增长函数.pdf) | [SMAH Consistency II — Nonexistence of Kernel-Tower Thresholds and Fast-Growing Bounds for the Formal Exponential Tower](<growth-rate-en/0095 SMAH Consistency II Nonexistence of Kernel-Tower Thresholds and Fast-Growing Bounds for .pdf>) |
| 0096 | [SMAH一致性I不是快速增长函数](growth-rate-zh/SMAH一致性I不是快速增长函数.pdf) | [SMAH Consistency I — Definition Audit, Counterexamples to Thresholds, and Exact Finite-Truncation Growth](<growth-rate-en/0096 SMAH Consistency I Definition Audit Counterexamples to Thresholds and Exact Finite-Trunc.pdf>) |
| 0098 | [sqar(4) 的上下界](<growth-rate-zh/sqar%284%29 的上下界.pdf>) | [Upper and Lower Bounds on the Four-Letter Subsequence Function sqar(4)](<growth-rate-en/0098 Upper and Lower Bounds on the Four-Letter Subsequence Function operatorname sqar 4.pdf>) |
| 0099 | [sqar函数的增长率](growth-rate-zh/sqar函数的增长率.pdf) | [The sqar Function — Exact Values, a Four-Letter Lower Bound, and Hyper-Ackermannian Growth](<growth-rate-en/0099 The sqar Function Exact Values a Four-Letter Lower Bound and Hyper-Ackermannian Growth.pdf>) |
| 0100 | [SSCG(2) 的精确值](<growth-rate-zh/SSCG%282%29 的精确值.pdf>) | [The Exact Value of SSCG(2)](<growth-rate-en/0100 The Exact Value of operatorname SSCG 2.pdf>) |
| 0101 | [SSCG(3) 的上下界](<growth-rate-zh/SSCG%283%29 的上下界.pdf>) | [Fast-Growing Hierarchy Bounds for SSCG(3)](<growth-rate-en/0101 Fast-Growing Hierarchy Bounds for SSCG 3.pdf>) |
| 0102 | [Star Hydra的上下界与增长率](<growth-rate-zh/Star Hydra的上下界与增长率.pdf>) | [Controlled Star Hydra Battles and the Fast-Growing Hierarchy at φ_ω(0)](<growth-rate-en/0102 Controlled Star Hydra Battles and the Fast-Growing Hierarchy at varphi omega 0.pdf>) |
| 0103 | [tree(3) 的精确值](<growth-rate-zh/tree%283%29 的精确值.pdf>) | [The Exact Value of the Weak Tree Function tree(3)](<growth-rate-en/0103 The Exact Value of the Weak Tree Function mathrm tree 3.pdf>) |
| 0104 | [TREE(3)的上下界](growth-rate-zh/TREE%283%29的上下界.pdf) | [Two Quantitative Bounds on Bad Sequences of Three-Colored Finite Trees](<growth-rate-en/0104 Two Quantitative Bounds on Bad Sequences of Three-Colored Finite Trees.pdf>) |
| 0105 | [tree(4) 的上下界](<growth-rate-zh/tree%284%29 的上下界.pdf>) | [Fast-Growing-Hierarchy Bounds for the Weak Tree Function tree(4)](<growth-rate-en/0105 Fast-Growing-Hierarchy Bounds for the Weak Tree Function tree 4.pdf>) |
| 0106 | [TREE和tree序列的增长率](growth-rate-zh/TREE和tree序列的增长率.pdf) | [Fast-Growing Hierarchy Levels of Two Friedman Tree Functions](<growth-rate-en/0106 Fast-Growing Hierarchy Levels of Two Friedman Tree Functions.pdf>) |
| 0110 | [wbtree增长率与取值](growth-rate-zh/wbtree增长率与取值.pdf) | [The Weighted Binary Tree Function — Finiteness, Growth Rate, and Small-Parameter Bounds](<growth-rate-en/0110 The Weighted Binary Tree Function Finiteness Growth Rate and Small-Parameter Bounds.pdf>) |
| 0113 | [Weiermann-Goodstein函数的上下界与增长率](growth-rate-zh/Weiermann-Goodstein函数的上下界与增长率.pdf) | [Exact Initial Values, Explicit Lower Bounds, and the ψ₀(Ω_ω) Growth Rate of the Weiermann–Goodstein Function](<growth-rate-en/0113 Exact Initial Values Explicit Lower Bounds and the psi 0 Omega omega Growth Rate of the .pdf>) |
| 0124 | [”真“燃烧函数的取值](growth-rate-zh/”真“燃烧函数的取值.pdf) | [Two-Sided Bounds at Integer Arguments for the Fusible-Number Gap Recursion](<growth-rate-en/0124 Two-Sided Bounds at Integer Arguments for the Fusible-Number Gap Recursion.pdf>) |
| 0125 | [一一零星函数的增长率](growth-rate-zh/一一零星函数的增长率.pdf) | [The Growth Rate of the Rule 110 Glider Function](<growth-rate-en/0125 The Growth Rate of the Rule 110 Glider Function.pdf>) |
| 0127 | [一元机状态函数的增长率](growth-rate-zh/一元机状态函数的增长率.pdf) | [Growth of the Unary Automaton State-Count Function](<growth-rate-en/0127 Growth of the Unary Automaton State-Count Function.pdf>) |
| 0128 | [一元网态函数的增长率](growth-rate-zh/一元网态函数的增长率.pdf) | [The Growth Rate of the Unary Net State-Count Function](<growth-rate-en/0128 The Growth Rate of the Unary Net State-Count Function.pdf>) |
| 0129 | [一字自动机函数的增长率](growth-rate-zh/一字自动机函数的增长率.pdf) | [The Growth Rate of the Unary Automaton Function](<growth-rate-en/0129 The Growth Rate of the Unary Automaton Function.pdf>) |
| 0130 | [一维转移系统的上下界与增长率](growth-rate-zh/一维转移系统的上下界与增长率.pdf) | [Asymptotic Growth and Noncomputability of Stable Transition Systems in One and Higher Dimensions](<growth-rate-en/0130 Asymptotic Growth and Noncomputability of Stable Transition Systems in One and Higher Di.pdf>) |
| 0131 | [一般函数不完全性的上下界与增长率](growth-rate-zh/一般函数不完全性的上下界与增长率.pdf) | [Ten Classes of Large-Number Functions in Friedman's General Function Incompleteness](<growth-rate-en/0131 Ten Classes of Large-Number Functions in Friedman s General Function Incompleteness.pdf>) |
| 0132 | [一般树重写函数的增长率](growth-rate-zh/一般树重写函数的增长率.pdf) | [The Growth Rate of the General Tree Rewriting Function](<growth-rate-en/0132 The Growth Rate of the General Tree Rewriting Function.pdf>) |
| 0134 | [七类 Goodstein 函数的增长率](<growth-rate-zh/七类 Goodstein 函数的增长率.pdf>) | [Seven Families of Goodstein Functions — Constructions, Exact Stopping Times, and the Fast-Growing Hierarchy](<growth-rate-en/0134 Seven Families of Goodstein Functions Constructions Exact Stopping Times and the Fast-Gr.pdf>) |
| 0135 | [七类Hydra函数的增长率](growth-rate-zh/七类Hydra函数的增长率.pdf) | [Bounds and Growth Rates for Seven Classes of Hydra Functions](<growth-rate-en/0135 Bounds and Growth Rates for Seven Classes of Hydra Functions.pdf>) |
| 0138 | [三价线段函数的上下界与增长率](growth-rate-zh/三价线段函数的上下界与增长率.pdf) | [Quantitative Analysis of Trivalent Segment and Trivalent Graph Window Functions](<growth-rate-en/0138 Quantitative Analysis of Trivalent Segment and Trivalent Graph Window Functions.pdf>) |
| 0139 | [三元正则度函数的增长率](growth-rate-zh/三元正则度函数的增长率.pdf) | [Growth of the Ternary Regularity Function](<growth-rate-en/0139 Growth of the Ternary Regularity Function.pdf>) |
| 0140 | [三元迭代稠密函数的增长率](growth-rate-zh/三元迭代稠密函数的增长率.pdf) | [The Growth Rate of the Iterated Triple-Density Function](<growth-rate-en/0140 The Growth Rate of the Iterated Triple-Density Function.pdf>) |
| 0142 | [三叉纸带函数的增长率](growth-rate-zh/三叉纸带函数的增长率.pdf) | [Growth Rate of the Branching-Tape Function](<growth-rate-en/0142 Growth Rate of the Branching-Tape Function.pdf>) |
| 0144 | [三棋数值切片函数的增长率](growth-rate-zh/三棋数值切片函数的增长率.pdf) | [Growth Rates of Numerical Slices for Three Board Games](<growth-rate-en/0144 Growth Rates of Numerical Slices for Three Board Games.pdf>) |
| 0146 | [三股辫消去函数的增长率](growth-rate-zh/三股辫消去函数的增长率.pdf) | [The Growth Rate of the Three-Strand Braid Elimination Function](<growth-rate-en/0146 The Growth Rate of the Three-Strand Braid Elimination Function.pdf>) |
| 0147 | [三角形移除函数的增长率](growth-rate-zh/三角形移除函数的增长率.pdf) | [The Growth Rate of the Triangle Removal Function](<growth-rate-en/0147 The Growth Rate of the Triangle Removal Function.pdf>) |
| 0149 | [上支配链函数的增长率](growth-rate-zh/上支配链函数的增长率.pdf) | [The Growth Rate of the Upper-Domination Chain Function](<growth-rate-en/0149 The Growth Rate of the Upper-Domination Chain Function.pdf>) |
| 0151 | [下支配链函数的增长率](growth-rate-zh/下支配链函数的增长率.pdf) | [Growth of the Minoring Bad-Sequence Function](<growth-rate-en/0151 Growth of the Minoring Bad-Sequence Function.pdf>) |
| 0152 | [下降序列函数的上下界与增长率](growth-rate-zh/下降序列函数的上下界与增长率.pdf) | [Controlled Lengths of Descending Sequences and the Fast-Growing Hierarchy](<growth-rate-en/0152 Controlled Lengths of Descending Sequences and the Fast-Growing Hierarchy.pdf>) |
| 0153 | [下降步数函数的增长率](growth-rate-zh/下降步数函数的增长率.pdf) | [The Growth Rate of the Descent-Length Function](<growth-rate-en/0153 The Growth Rate of the Descent-Length Function.pdf>) |
| 0154 | [下降递归函数类的上下界与增长率](growth-rate-zh/下降递归函数类的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Levels for Classes of Descent-Recursive Functions](<growth-rate-en/0154 Asymptotic Bounds and Fast-Growing Levels for Classes of Descent-Recursive Functions.pdf>) |
| 0155 | [不交有限并函数的增长率](growth-rate-zh/不交有限并函数的增长率.pdf) | [The Growth Rate of the Disjoint Finite-Unions Function](<growth-rate-en/0155 The Growth Rate of the Disjoint Finite-Unions Function.pdf>) |
| 0156 | [不变极大团的上下界与增长率](growth-rate-zh/不变极大团的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds, and Proof-Theoretic Growth of Friedman’s Invariant Maximal Clique Function](<growth-rate-en/0156 Exact Values Asymptotic Bounds and Proof-Theoretic Growth of Friedman s Invariant Maxima.pdf>) |
| 0157 | [不可计算等价类的上下界与增长率](growth-rate-zh/不可计算等价类的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Hierarchy Levels for Friedman's Uncomputable Equivalence-Class Counts](<growth-rate-en/0157 Asymptotic Bounds and Fast-Growing Hierarchy Levels for Friedman s Uncomputable Equivale.pdf>) |
| 0158 | [不可计算计数函数的上下界与增长率](growth-rate-zh/不可计算计数函数的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Hierarchy Classification of Friedman's Nonrecursive Counting Function](<growth-rate-en/0158 Asymptotic Bounds and Fast-Growing Hierarchy Classification of Friedman s Nonrecursive C.pdf>) |
| 0164 | [两级换底函数的增长率](growth-rate-zh/两级换底函数的增长率.pdf) | [The Growth Rate of the Two-Level Base-Change Function](<growth-rate-en/0164 The Growth Rate of the Two-Level Base-Change Function.pdf>) |
| 0170 | [临界二色数函数的增长率](growth-rate-zh/临界二色数函数的增长率.pdf) | [Growth Rate of the Critical Two-Color Ramsey Function](<growth-rate-en/0170 Growth Rate of the Critical Two-Color Ramsey Function.pdf>) |
| 0172 | [临界替换函数的增长率](growth-rate-zh/临界替换函数的增长率.pdf) | [The Growth Rate of the Critical Substitution Function](<growth-rate-en/0172 The Growth Rate of the Critical Substitution Function.pdf>) |
| 0173 | [临界迭代函数的增长率](growth-rate-zh/临界迭代函数的增长率.pdf) | [The Growth Rate of the Critical Iteration Function](<growth-rate-en/0173 The Growth Rate of the Critical Iteration Function.pdf>) |
| 0177 | [乘性缓慢增长函数的上下界与增长率](growth-rate-zh/乘性缓慢增长函数的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds, and the Fast-Growing Level of Multiplicative Slow Descent](<growth-rate-en/0177 Exact Values Asymptotic Bounds and the Fast-Growing Level of Multiplicative Slow Descent.pdf>) |
| 0178 | [二元回归函数的增长率](growth-rate-zh/二元回归函数的增长率.pdf) | [Growth of the Binary Regressive Function](<growth-rate-en/0178 Growth of the Binary Regressive Function.pdf>) |
| 0179 | [二元多项式环坏序列的上下界和增长率](growth-rate-zh/二元多项式环坏序列的上下界和增长率.pdf) | [Numerical Bounds and Level-ω+2 Fast Growth for Bad Sequences of Bivariate Monomial Ideals](<growth-rate-en/0179 Numerical Bounds and Level- omega 2 Fast Growth for Bad Sequences of Bivariate Monomial .pdf>) |
| 0181 | [二元蠕虫寿命函数的增长率](growth-rate-zh/二元蠕虫寿命函数的增长率.pdf) | [Growth of the Binary Worm Lifespan Function](<growth-rate-en/0181 Growth of the Binary Worm Lifespan Function.pdf>) |
| 0182 | [二元蠕虫步数函数的增长率](growth-rate-zh/二元蠕虫步数函数的增长率.pdf) | [Growth Rate of the Binary Worm Battle Length](<growth-rate-en/0182 Growth Rate of the Binary Worm Battle Length.pdf>) |
| 0183 | [二叉树同胚嵌入函数的上下界与增长率](growth-rate-zh/二叉树同胚嵌入函数的上下界与增长率.pdf) | [Exact Small Values, Explicit Numerical Bounds, and the Fast-Growing Hierarchy for the Binary-Tree Homeomorphic Embedding Function](<growth-rate-en/0183 Exact Small Values Explicit Numerical Bounds and the Fast-Growing Hierarchy for the Bina.pdf>) |
| 0184 | [二叉树线性序函数的上下界与增长率](growth-rate-zh/二叉树线性序函数的上下界与增长率.pdf) | [Exact Small Values and the Fast-Growing Level of the Binary-Tree Linear-Order Function](<growth-rate-en/0184 Exact Small Values and the Fast-Growing Level of the Binary-Tree Linear-Order Function.pdf>) |
| 0185 | [二次联立式函数的增长率](growth-rate-zh/二次联立式函数的增长率.pdf) | [The Growth Rate of the Quadratic System Function](<growth-rate-en/0185 The Growth Rate of the Quadratic System Function.pdf>) |
| 0188 | [二维趣语函数的增长率](growth-rate-zh/二维趣语函数的增长率.pdf) | [Growth Rate of the Two-Dimensional Befunge Function](<growth-rate-en/0188 Growth Rate of the Two-Dimensional Befunge Function.pdf>) |
| 0190 | [二部正则分函数的增长率](growth-rate-zh/二部正则分函数的增长率.pdf) | [The Growth Rate of the Bipartite Regularity Partition Function](<growth-rate-en/0190 The Growth Rate of the Bipartite Regularity Partition Function.pdf>) |
| 0192 | [二重折叠换底记号](growth-rate-zh/二重折叠换底记号.pdf) | [Doubly Collapsing Base-Change Notation](<growth-rate-en/0192 Doubly Collapsing Base-Change Notation.pdf>) |
| 0194 | [亚稳窗口数函数的增长率](growth-rate-zh/亚稳窗口数函数的增长率.pdf) | [Growth Rate of the Metastable Window Threshold](<growth-rate-en/0194 Growth Rate of the Metastable Window Threshold.pdf>) |
| 0197 | [交集包含函数的上下界与增长率](growth-rate-zh/交集包含函数的上下界与增长率.pdf) | [Exact Values, Bounds, and Fast-Growing Classification of the Intersection Inclusion Function](<growth-rate-en/0197 Exact Values Bounds and Fast-Growing Classification of the Intersection Inclusion Functi.pdf>) |
| 0200 | [代入终止步数函数的增长率](growth-rate-zh/代入终止步数函数的增长率.pdf) | [Growth Rate of the Substitution Termination Length](<growth-rate-en/0200 Growth Rate of the Substitution Termination Length.pdf>) |
| 0201 | [代数几何函数的精确值](growth-rate-zh/代数几何函数的精确值.pdf) | [Exact Maximum Length and Ackermann Growth of Descending Chains of Algebraic Sets](<growth-rate-en/0201 Exact Maximum Length and Ackermann Growth of Descending Chains of Algebraic Sets.pdf>) |
| 0202 | [代数返回值函数的增长率](growth-rate-zh/代数返回值函数的增长率.pdf) | [Growth of the Algebraic Return Function](<growth-rate-en/0202 Growth of the Algebraic Return Function.pdf>) |
| 0203 | [代数逼近次数的精确值](growth-rate-zh/代数逼近次数的精确值.pdf) | [The Optimal Representation Degree of Rich Algebraic Sets](<growth-rate-en/0203 The Optimal Representation Degree of Rich Algebraic Sets.pdf>) |
| 0204 | [代表社会极小函数的增长率](growth-rate-zh/代表社会极小函数的增长率.pdf) | [Growth of the Representative Society Minimum Function](<growth-rate-en/0204 Growth of the Representative Society Minimum Function.pdf>) |
| 0205 | [任意换底停机问题](growth-rate-zh/任意换底停机问题.pdf) | [Termination under Arbitrary Base Change](<growth-rate-en/0205 Termination under Arbitrary Base Change.pdf>) |
| 0206 | [任意有限染色下的Graham问题](growth-rate-zh/任意有限染色下的Graham问题.pdf) | [Graham's Coplanar Four-Point Cube Problem with Arbitrarily Many Finite Colors](<growth-rate-en/0206 Graham s Coplanar Four-Point Cube Problem with Arbitrarily Many Finite Colors.pdf>) |
| 0212 | [仿射线性判函数的增长率](growth-rate-zh/仿射线性判函数的增长率.pdf) | [Growth Rate of the Affine Linear Proof Function](<growth-rate-en/0212 Growth Rate of the Affine Linear Proof Function.pdf>) |
| 0216 | [优先信道输出函数的增长率](growth-rate-zh/优先信道输出函数的增长率.pdf) | [The Growth Rate of the Priority Channel Output Function](<growth-rate-en/0216 The Growth Rate of the Priority Channel Output Function.pdf>) |
| 0217 | [优先删字链函数的增长率](growth-rate-zh/优先删字链函数的增长率.pdf) | [Growth of the Priority Deletion Chain Function](<growth-rate-en/0217 Growth of the Priority Deletion Chain Function.pdf>) |
| 0218 | [优先级词函数的增长率](growth-rate-zh/优先级词函数的增长率.pdf) | [Growth Rate of the Priority-Word Function](<growth-rate-en/0218 Growth Rate of the Priority-Word Function.pdf>) |
| 0220 | [低取值函数的上下界与增长率](growth-rate-zh/低取值函数的上下界与增长率.pdf) | [Finite Bounds and the Fast-Growing Level of Friedman’s Low-Value Function](<growth-rate-en/0220 Finite Bounds and the Fast-Growing Level of Friedman s Low-Value Function.pdf>) |
| 0221 | [低度四色数函数的增长率](growth-rate-zh/低度四色数函数的增长率.pdf) | [The Growth Rate of the Low-Degree Four-Color Ramsey Function](<growth-rate-en/0221 The Growth Rate of the Low-Degree Four-Color Ramsey Function.pdf>) |
| 0222 | [低次理想函数的增长率](growth-rate-zh/低次理想函数的增长率.pdf) | [The Growth Rate of the Low-Degree Ideal Function](<growth-rate-en/0222 The Growth Rate of the Low-Degree Ideal Function.pdf>) |
| 0223 | [低额相邻函数的增长率](growth-rate-zh/低额相邻函数的增长率.pdf) | [Growth of the Low-Budget Adjacent Ramsey Function](<growth-rate-en/0223 Growth of the Low-Budget Adjacent Ramsey Function.pdf>) |
| 0225 | [余项换底函数的增长率](growth-rate-zh/余项换底函数的增长率.pdf) | [The Growth Rate of the Remainder-Preserving Base-Change Function](<growth-rate-en/0225 The Growth Rate of the Remainder-Preserving Base-Change Function.pdf>) |
| 0226 | [佩尔整除链函数的增长率](growth-rate-zh/佩尔整除链函数的增长率.pdf) | [Growth of the Pell Divisibility Chain Function](<growth-rate-en/0226 Growth of the Pell Divisibility Chain Function.pdf>) |
| 0228 | [倍钟重置函数的增长率](growth-rate-zh/倍钟重置函数的增长率.pdf) | [The Growth Rate of the Doubling-Clock Reset Function](<growth-rate-en/0228 The Growth Rate of the Doubling-Clock Reset Function.pdf>) |
| 0230 | [停机生产力函数的增长率](growth-rate-zh/停机生产力函数的增长率.pdf) | [Growth Rate of the Halting Productivity Function](<growth-rate-en/0230 Growth Rate of the Halting Productivity Function.pdf>) |
| 0234 | [公倍数迭代函数的增长率](growth-rate-zh/公倍数迭代函数的增长率.pdf) | [The Growth Rate of the Iterated Least Common Multiple Function](<growth-rate-en/0234 The Growth Rate of the Iterated Least Common Multiple Function.pdf>) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0236–0427（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0236 | [兰顿离域函数的增长率](growth-rate-zh/兰顿离域函数的增长率.pdf) | [Growth Rate of the Langton's Ant Exit-Time Function](<growth-rate-en/0236 Growth Rate of the Langton s Ant Exit-Time Function.pdf>) |
| 0237 | [兰顿蚂蚁逃逸问题](growth-rate-zh/兰顿蚂蚁逃逸问题.pdf) | [The Escape Problem for Langton's Ant](<growth-rate-en/0237 The Escape Problem for Langton s Ant.pdf>) |
| 0238 | [共轭分离函数的增长率](growth-rate-zh/共轭分离函数的增长率.pdf) | [Growth Rates of Conjugacy Separability Functions](<growth-rate-en/0238 Growth Rates of Conjugacy Separability Functions.pdf>) |
| 0239 | [共轭短元函数的增长率](growth-rate-zh/共轭短元函数的增长率.pdf) | [Growth of the Shortest-Conjugator Function](<growth-rate-en/0239 Growth of the Shortest-Conjugator Function.pdf>) |
| 0240 | [共轭长度函数的增长率](growth-rate-zh/共轭长度函数的增长率.pdf) | [The Growth Rate of the Conjugacy Length Function](<growth-rate-en/0240 The Growth Rate of the Conjugacy Length Function.pdf>) |
| 0246 | [内点齐窗函数的增长率](growth-rate-zh/内点齐窗函数的增长率.pdf) | [Growth of the Interior-Point Window Homogeneity Function](<growth-rate-en/0246 Growth of the Interior-Point Window Homogeneity Function.pdf>) |
| 0247 | [内部有限树嵌入的上下界与增长率](growth-rate-zh/内部有限树嵌入的上下界与增长率.pdf) | [Fast-Growing Hierarchies for Internal Finite Tree Embeddings](<growth-rate-en/0247 Fast-Growing Hierarchies for Internal Finite Tree Embeddings.pdf>) |
| 0257 | [几何近似函数的精确值](growth-rate-zh/几何近似函数的精确值.pdf) | [Exact Values and the Ackermann Growth Rate of the Geometric Approximation Function](<growth-rate-en/0257 Exact Values and the Ackermann Growth Rate of the Geometric Approximation Function.pdf>) |
| 0271 | [分割能量函数的增长率](growth-rate-zh/分割能量函数的增长率.pdf) | [Growth of the Partition Energy Function](<growth-rate-en/0271 Growth of the Partition Energy Function.pdf>) |
| 0272 | [分层填盘量函数的增长率](growth-rate-zh/分层填盘量函数的增长率.pdf) | [Growth Rate of Stratified Filling Volume](<growth-rate-en/0272 Growth Rate of Stratified Filling Volume.pdf>) |
| 0274 | [分层真理极值函数的增长率](growth-rate-zh/分层真理极值函数的增长率.pdf) | [Growth of Stratified Truth Extremal Functions](<growth-rate-en/0274 Growth of Stratified Truth Extremal Functions.pdf>) |
| 0275 | [分层纸带函数的增长率](growth-rate-zh/分层纸带函数的增长率.pdf) | [Growth of the Layered-Tape Function](<growth-rate-en/0275 Growth of the Layered-Tape Function.pdf>) |
| 0276 | [分层组合子函数的增长率](growth-rate-zh/分层组合子函数的增长率.pdf) | [Growth of the Hierarchical Combinator Function](<growth-rate-en/0276 Growth of the Hierarchical Combinator Function.pdf>) |
| 0277 | [分形goodstein函数的上下界与增长率](growth-rate-zh/分形goodstein函数的上下界与增长率.pdf) | [Numerical Bounds and Bachmann–Howard Growth of the Fractal Goodstein Function](<growth-rate-en/0277 Numerical Bounds and Bachmann Howard Growth of the Fractal Goodstein Function.pdf>) |
| 0278 | [分拆包含函数的增长率](growth-rate-zh/分拆包含函数的增长率.pdf) | [Growth Rate of the Partition Inclusion Function](<growth-rate-en/0278 Growth Rate of the Partition Inclusion Function.pdf>) |
| 0279 | [分支维数函数的增长率](growth-rate-zh/分支维数函数的增长率.pdf) | [The Growth Rate of the Branch Dimension Function](<growth-rate-en/0279 The Growth Rate of the Branch Dimension Function.pdf>) |
| 0282 | [分枝指数矩函数的增长率](growth-rate-zh/分枝指数矩函数的增长率.pdf) | [Growth of a Branching-Process Exponential Moment](<growth-rate-en/0282 Growth of a Branching-Process Exponential Moment.pdf>) |
| 0283 | [分段多项半径函数的增长率](growth-rate-zh/分段多项半径函数的增长率.pdf) | [Growth of the Piecewise Polynomial Radius Function](<growth-rate-en/0283 Growth of the Piecewise Polynomial Radius Function.pdf>) |
| 0285 | [分离模态判函数的增长率](growth-rate-zh/分离模态判函数的增长率.pdf) | [The Growth Rate of the Separating Modal Model-Size Function](<growth-rate-en/0285 The Growth Rate of the Separating Modal Model-Size Function.pdf>) |
| 0286 | [切割消去长函数的增长率](growth-rate-zh/切割消去长函数的增长率.pdf) | [Growth of the Cut-Elimination Length Function](<growth-rate-en/0286 Growth of the Cut-Elimination Length Function.pdf>) |
| 0291 | [前驱等数界函数的增长率](growth-rate-zh/前驱等数界函数的增长率.pdf) | [The Growth Rate of the Equal-Predecessor Threshold Function](<growth-rate-en/0291 The Growth Rate of the Equal-Predecessor Threshold Function.pdf>) |
| 0292 | [剖分峰值规模函数的增长率](growth-rate-zh/剖分峰值规模函数的增长率.pdf) | [Growth of the Peak Triangulation Size Function](<growth-rate-en/0292 Growth of the Peak Triangulation Size Function.pdf>) |
| 0293 | [剖分移动极距函数的增长率](growth-rate-zh/剖分移动极距函数的增长率.pdf) | [Growth of the Triangulation-Move Diameter Function](<growth-rate-en/0293 Growth of the Triangulation-Move Diameter Function.pdf>) |
| 0294 | [剩余有限函数的增长率](growth-rate-zh/剩余有限函数的增长率.pdf) | [Growth Rates of Residual Finiteness Functions](<growth-rate-en/0294 Growth Rates of Residual Finiteness Functions.pdf>) |
| 0299 | [加性缓慢增长函数的上下界与增长率](growth-rate-zh/加性缓慢增长函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Hierarchy Bounds for the Additive Slow Descent Function](<growth-rate-en/0299 Exact Values and Fast-Growing Hierarchy Bounds for the Additive Slow Descent Function.pdf>) |
| 0300 | [加法与乘法项有限形式的上下界与增长率](growth-rate-zh/加法与乘法项有限形式的上下界与增长率.pdf) | [Extremal Values for Finite Principles on Addition and Multiplication Terms, and the Fast-Growing Hierarchy](<growth-rate-en/0300 Extremal Values for Finite Principles on Addition and Multiplication Terms and the Fast-.pdf>) |
| 0302 | [加法项有限形式的上下界与增长率](growth-rate-zh/加法项有限形式的上下界与增长率.pdf) | [The Additive-Term Finite-Form Function — Exact Values, Explicit Bounds, and the Fast-Growing Hierarchy](<growth-rate-en/0302 The Additive-Term Finite-Form Function Exact Values Explicit Bounds and the Fast-Growing.pdf>) |
| 0303 | [加速增长函数的上下界与增长率](growth-rate-zh/加速增长函数的上下界与增长率.pdf) | [Extremal Accelerated Growth Sequences, Ordinal Analysis, and Buchholz Collapsing Notation](<growth-rate-en/0303 Extremal Accelerated Growth Sequences Ordinal Analysis and Buchholz Collapsing Notation.pdf>) |
| 0309 | [区间回归齐次函数的增长率](growth-rate-zh/区间回归齐次函数的增长率.pdf) | [The Growth Rate of the Interval-Regressive Homogeneity Function](<growth-rate-en/0309 The Growth Rate of the Interval-Regressive Homogeneity Function.pdf>) |
| 0310 | [区间端点函数的增长率](growth-rate-zh/区间端点函数的增长率.pdf) | [Growth of the Interval Endpoint Function](<growth-rate-en/0310 Growth of the Interval Endpoint Function.pdf>) |
| 0311 | [半代数齐次函数的增长率](growth-rate-zh/半代数齐次函数的增长率.pdf) | [The Growth Rate of Semialgebraic Homogeneity Functions](<growth-rate-en/0311 The Growth Rate of Semialgebraic Homogeneity Functions.pdf>) |
| 0312 | [半空间反例函数的增长率](growth-rate-zh/半空间反例函数的增长率.pdf) | [Growth of the Half-Space Counterexample Function](<growth-rate-en/0312 Growth of the Half-Space Counterexample Function.pdf>) |
| 0316 | [单人有限复制反转游戏的上下界与增长率](growth-rate-zh/单人有限复制反转游戏的上下界与增长率.pdf) | [Well-Definedness, Exact Values, and Growth of the Single-Player Finite Copying and Inversion Game](<growth-rate-en/0316 Well-Definedness Exact Values and Growth of the Single-Player Finite Copying and Inversi.pdf>) |
| 0317 | [单位矩阵词函数的增长率](growth-rate-zh/单位矩阵词函数的增长率.pdf) | [The Growth Rate of the Identity-Matrix Word Function](<growth-rate-en/0317 The Growth Rate of the Identity-Matrix Word Function.pdf>) |
| 0318 | [单元分商函数的增长率](growth-rate-zh/单元分商函数的增长率.pdf) | [Growth of the Identity-Separating Quotient Function](<growth-rate-en/0318 Growth of the Identity-Separating Quotient Function.pdf>) |
| 0322 | [单点收敛证明函数的增长率](growth-rate-zh/单点收敛证明函数的增长率.pdf) | [Growth of the Proof Function for Pointwise Convergence](<growth-rate-en/0322 Growth of the Proof Function for Pointwise Convergence.pdf>) |
| 0323 | [单着色首现函数的增长率](growth-rate-zh/单着色首现函数的增长率.pdf) | [Growth Rate of the First-Occurrence Function for a Single Coloring](<growth-rate-en/0323 Growth Rate of the First-Occurrence Function for a Single Coloring.pdf>) |
| 0325 | [单色紧路函数的增长率](growth-rate-zh/单色紧路函数的增长率.pdf) | [The Growth Rate of the Monochromatic Tight Path Function](<growth-rate-en/0325 The Growth Rate of the Monochromatic Tight Path Function.pdf>) |
| 0328 | [单词子序列函数的上下界与增长率](growth-rate-zh/单词子序列函数的上下界与增长率.pdf) | [Exact Classification of Large-Number Functions from Word Subsequences](<growth-rate-en/0328 Exact Classification of Large-Number Functions from Word Subsequences.pdf>) |
| 0331 | [单限前缀齐次函数的增长率](growth-rate-zh/单限前缀齐次函数的增长率.pdf) | [The Growth Rate of the Single-Bound Prefix-Homogeneity Function](<growth-rate-en/0331 The Growth Rate of the Single-Bound Prefix-Homogeneity Function.pdf>) |
| 0332 | [卡牌强制连锁函数的增长率](growth-rate-zh/卡牌强制连锁函数的增长率.pdf) | [Growth Rates of the Forced Card-Game Chain Function](<growth-rate-en/0332 Growth Rates of the Forced Card-Game Chain Function.pdf>) |
| 0337 | [双事件复现函数的增长率](growth-rate-zh/双事件复现函数的增长率.pdf) | [The Growth Rate of the Two-Event Recurrence Function](<growth-rate-en/0337 The Growth Rate of the Two-Event Recurrence Function.pdf>) |
| 0338 | [双人有限复制反转游戏的上下界与增长率](growth-rate-zh/双人有限复制反转游戏的上下界与增长率.pdf) | [Threshold Functions for Finite Two-Player Copying and Inversion Games](<growth-rate-en/0338 Threshold Functions for Finite Two-Player Copying and Inversion Games.pdf>) |
| 0339 | [双参换底过程函数的增长率](growth-rate-zh/双参换底过程函数的增长率.pdf) | [The Growth Rate of the Two-Parameter Base-Change Process](<growth-rate-en/0339 The Growth Rate of the Two-Parameter Base-Change Process.pdf>) |
| 0340 | [双变量团队函数的增长率](growth-rate-zh/双变量团队函数的增长率.pdf) | [Growth of the Two-Variable Team Function](<growth-rate-en/0340 Growth of the Two-Variable Team Function.pdf>) |
| 0343 | [双层正则函数的增长率](growth-rate-zh/双层正则函数的增长率.pdf) | [The Growth Rate of the Two-Level Regularity Function](<growth-rate-en/0343 The Growth Rate of the Two-Level Regularity Function.pdf>) |
| 0344 | [双模拟轮数函数的增长率](growth-rate-zh/双模拟轮数函数的增长率.pdf) | [The Growth Rate of the Bisimulation Round-Count Function](<growth-rate-en/0344 The Growth Rate of the Bisimulation Round-Count Function.pdf>) |
| 0345 | [双色齐次集函数的增长率](growth-rate-zh/双色齐次集函数的增长率.pdf) | [The Growth Rate of the Two-Color Homogeneous-Set Function](<growth-rate-en/0345 The Growth Rate of the Two-Color Homogeneous-Set Function.pdf>) |
| 0346 | [双规则改写函数的增长率](growth-rate-zh/双规则改写函数的增长率.pdf) | [Growth of the Two-Rule Rewriting Function](<growth-rate-en/0346 Growth of the Two-Rule Rewriting Function.pdf>) |
| 0348 | [双首反链函数的增长率](growth-rate-zh/双首反链函数的增长率.pdf) | [Growth of the Two-Start Antichain Function](<growth-rate-en/0348 Growth of the Two-Start Antichain Function.pdf>) |
| 0349 | [反向闭包稳定函数的增长率](growth-rate-zh/反向闭包稳定函数的增长率.pdf) | [The Growth Rate of the Backward Closure Stabilization Function](<growth-rate-en/0349 The Growth Rate of the Backward Closure Stabilization Function.pdf>) |
| 0350 | [反射迭代类函数的增长率](growth-rate-zh/反射迭代类函数的增长率.pdf) | [Growth Rates of the Function Classes of Iterated Reflection](<growth-rate-en/0350 Growth Rates of the Function Classes of Iterated Reflection.pdf>) |
| 0351 | [反律代入函数的增长率](growth-rate-zh/反律代入函数的增长率.pdf) | [The Growth Rate of the Lawlessness Function](<growth-rate-en/0351 The Growth Rate of the Lawlessness Function.pdf>) |
| 0352 | [受限平移函数的上下界与增长率](growth-rate-zh/受限平移函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Limited Shift Functions](<growth-rate-en/0352 Exact Values and Fast-Growing Bounds for Limited Shift Functions.pdf>) |
| 0361 | [可证全对角函数的增长率](growth-rate-zh/可证全对角函数的增长率.pdf) | [The Growth Rate of the Provably Total Diagonal Function](<growth-rate-en/0361 The Growth Rate of the Provably Total Diagonal Function.pdf>) |
| 0362 | [可证性消去函数的增长率](growth-rate-zh/可证性消去函数的增长率.pdf) | [Growth Rate of the Provability Elimination Function](<growth-rate-en/0362 Growth Rate of the Provability Elimination Function.pdf>) |
| 0366 | [可逆标记函数的增长率](growth-rate-zh/可逆标记函数的增长率.pdf) | [Growth of the Reversible Marker Function](<growth-rate-en/0366 Growth of the Reversible Marker Function.pdf>) |
| 0367 | [同侧超平面函数的增长率](growth-rate-zh/同侧超平面函数的增长率.pdf) | [The Growth Rate of the One-Sided Hyperplane Function](<growth-rate-en/0367 The Growth Rate of the One-Sided Hyperplane Function.pdf>) |
| 0368 | [同向子列长函数的增长率](growth-rate-zh/同向子列长函数的增长率.pdf) | [Growth Rate of the Order-Type Homogeneous Subsequence Function](<growth-rate-en/0368 Growth Rate of the Order-Type Homogeneous Subsequence Function.pdf>) |
| 0371 | [同色路径函数的增长率](growth-rate-zh/同色路径函数的增长率.pdf) | [Growth Rate of the Monochromatic Path Function](<growth-rate-en/0371 Growth Rate of the Monochromatic Path Function.pdf>) |
| 0373 | [后位齐次函数的增长率](growth-rate-zh/后位齐次函数的增长率.pdf) | [The Growth Rate of the Later-Entry Homogeneity Function](<growth-rate-en/0373 The Growth Rate of the Later-Entry Homogeneity Function.pdf>) |
| 0374 | [后缀重置函数的增长率](growth-rate-zh/后缀重置函数的增长率.pdf) | [Growth Rate of the Suffix Reset Function](<growth-rate-en/0374 Growth Rate of the Suffix Reset Function.pdf>) |
| 0375 | [向量坏序函数的增长率](growth-rate-zh/向量坏序函数的增长率.pdf) | [The Growth Rate of the Vector Bad-Sequence Function](<growth-rate-en/0375 The Growth Rate of the Vector Bad-Sequence Function.pdf>) |
| 0376 | [向量多重集函数的增长率](growth-rate-zh/向量多重集函数的增长率.pdf) | [Growth of the Vector Multiset Function](<growth-rate-en/0376 Growth of the Vector Multiset Function.pdf>) |
| 0377 | [向量字词长函数的增长率](growth-rate-zh/向量字词长函数的增长率.pdf) | [Growth Rate of the Vector-Word Length Function](<growth-rate-en/0377 Growth Rate of the Vector-Word Length Function.pdf>) |
| 0378 | [向量序列函数的增长率](growth-rate-zh/向量序列函数的增长率.pdf) | [Growth of the Vector-Sequence Function](<growth-rate-en/0378 Growth of the Vector-Sequence Function.pdf>) |
| 0379 | [向量热门差函数的增长率](growth-rate-zh/向量热门差函数的增长率.pdf) | [The Growth Rate of the Popular Difference Function in Finite-Field Vector Spaces](<growth-rate-en/0379 The Growth Rate of the Popular Difference Function in Finite-Field Vector Spaces.pdf>) |
| 0380 | [向量矩形分函数的增长率](growth-rate-zh/向量矩形分函数的增长率.pdf) | [Growth Rate of the Vector Rectangle Partition Function](<growth-rate-en/0380 Growth Rate of the Vector Rectangle Partition Function.pdf>) |
| 0381 | [向量约化的上下界和增长率](growth-rate-zh/向量约化的上下界和增长率.pdf) | [Uniform Upper and Lower Bounds for Friedman's Vector Reduction Function](<growth-rate-en/0381 Uniform Upper and Lower Bounds for Friedman s Vector Reduction Function.pdf>) |
| 0385 | [唯一词长界函数的增长率](growth-rate-zh/唯一词长界函数的增长率.pdf) | [The Growth Rate of the Unique Word-Length Bound Function](<growth-rate-en/0385 The Growth Rate of the Unique Word-Length Bound Function.pdf>) |
| 0386 | [商表示换底函数的增长率](growth-rate-zh/商表示换底函数的增长率.pdf) | [Growth Rate of the Quotient-Representation Base-Change Function](<growth-rate-en/0386 Growth Rate of the Quotient-Representation Base-Change Function.pdf>) |
| 0389 | [四维剖分距函数的增长率](growth-rate-zh/四维剖分距函数的增长率.pdf) | [Growth Rate of the Four-Dimensional Triangulation Distance Function](<growth-rate-en/0389 Growth Rate of the Four-Dimensional Triangulation Distance Function.pdf>) |
| 0390 | [四维球面解函数的增长率](growth-rate-zh/四维球面解函数的增长率.pdf) | [The Growth Rate of the Four-Dimensional Sphere Unknotting Function](<growth-rate-en/0390 The Growth Rate of the Four-Dimensional Sphere Unknotting Function.pdf>) |
| 0391 | [回归Higman函数不是快速增长函数](growth-rate-zh/回归Higman函数不是快速增长函数.pdf) | [Exact Values, Bounds, and the Fast-Growing Hierarchy for the Finite Regressive Hindman Function](<growth-rate-en/0391 Exact Values Bounds and the Fast-Growing Hierarchy for the Finite Regressive Hindman Fun.pdf>) |
| 0392 | [回归函数的上下界与增长率](growth-rate-zh/回归函数的上下界与增长率.pdf) | [Exact Small Values and Pointwise ε₀-Level Growth Bounds for Friedman's Regressive Function](<growth-rate-en/0392 Exact Small Values and Pointwise varepsilon 0 -Level Growth Bounds for Friedman s Regres.pdf>) |
| 0393 | [回归稠密函数的上下界与增长率](growth-rate-zh/回归稠密函数的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and ε₀-Level Fast Growth for the Regressive Density Function](<growth-rate-en/0393 Exact Values Explicit Bounds and varepsilon 0 -Level Fast Growth for the Regressive Dens.pdf>) |
| 0394 | [回归窗口函数的增长率](growth-rate-zh/回归窗口函数的增长率.pdf) | [Growth of the Recurrence Window Function](<growth-rate-en/0394 Growth of the Recurrence Window Function.pdf>) |
| 0395 | [回归首现函数的增长率](growth-rate-zh/回归首现函数的增长率.pdf) | [Growth Rate of the Regressive First-Occurrence Function](<growth-rate-en/0395 Growth Rate of the Regressive First-Occurrence Function.pdf>) |
| 0396 | [回归齐次数函数的增长率](growth-rate-zh/回归齐次数函数的增长率.pdf) | [The Growth Rate of the Regressive Homogeneity Number](<growth-rate-en/0396 The Growth Rate of the Regressive Homogeneity Number.pdf>) |
| 0397 | [因子复杂函数的增长率](growth-rate-zh/因子复杂函数的增长率.pdf) | [The Growth Rate of the Factor-Complexity Function](<growth-rate-en/0397 The Growth Rate of the Factor-Complexity Function.pdf>) |
| 0398 | [因子计数函数的上下界与增长率](growth-rate-zh/因子计数函数的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and Fast-Growing Levels for Friedman's Factor-Counting Functions](<growth-rate-en/0398 Exact Values Explicit Bounds and Fast-Growing Levels for Friedman s Factor-Counting Func.pdf>) |
| 0399 | [固字词序列函数的增长率](growth-rate-zh/固字词序列函数的增长率.pdf) | [Growth of the Fixed-Alphabet Word Sequence Function](<growth-rate-en/0399 Growth of the Fixed-Alphabet Word Sequence Function.pdf>) |
| 0400 | [固定元改写函数的增长率](growth-rate-zh/固定元改写函数的增长率.pdf) | [Growth of the Fixed-Arity Rewrite Function](<growth-rate-en/0400 Growth of the Fixed-Arity Rewrite Function.pdf>) |
| 0401 | [固定图移除函数的增长率](growth-rate-zh/固定图移除函数的增长率.pdf) | [Growth Rate of the Fixed-Graph Removal Function](<growth-rate-en/0401 Growth Rate of the Fixed-Graph Removal Function.pdf>) |
| 0403 | [固定群面积函数的增长率](growth-rate-zh/固定群面积函数的增长率.pdf) | [The Growth Rate of the Area Function of a Fixed Group Presentation](<growth-rate-en/0403 The Growth Rate of the Area Function of a Fixed Group Presentation.pdf>) |
| 0404 | [固定贝蒂函数的增长率](growth-rate-zh/固定贝蒂函数的增长率.pdf) | [Growth Rate of the Fixed Betti Number Function](<growth-rate-en/0404 Growth Rate of the Fixed Betti Number Function.pdf>) |
| 0405 | [固定高换底函数的增长率](growth-rate-zh/固定高换底函数的增长率.pdf) | [Growth of the Fixed-Height Base-Change Function](<growth-rate-en/0405 Growth of the Fixed-Height Base-Change Function.pdf>) |
| 0406 | [固定高根树函数的增长率](growth-rate-zh/固定高根树函数的增长率.pdf) | [Growth of the Bounded-Height Rooted Tree Function](<growth-rate-en/0406 Growth of the Bounded-Height Rooted Tree Function.pdf>) |
| 0408 | [图密度反例函数的增长率](growth-rate-zh/图密度反例函数的增长率.pdf) | [The Growth Rate of the Graph-Density Counterexample Function](<growth-rate-en/0408 The Growth Rate of the Graph-Density Counterexample Function.pdf>) |
| 0410 | [图算法函数的上下界与增长率](growth-rate-zh/图算法函数的上下界与增长率.pdf) | [Coding Extremal Functions for Friedman's Graph Algorithm](<growth-rate-en/0410 Coding Extremal Functions for Friedman s Graph Algorithm.pdf>) |
| 0411 | [圆周克隆函数的上下界与增长率](growth-rate-zh/圆周克隆函数的上下界与增长率.pdf) | [Finite Values, Quantitative Bounds, and Fast-Growing Level of the Circle Cloning Function](<growth-rate-en/0411 Finite Values Quantitative Bounds and Fast-Growing Level of the Circle Cloning Function.pdf>) |
| 0413 | [圆盘截阶函数的增长率](growth-rate-zh/圆盘截阶函数的增长率.pdf) | [Growth Rate of the Disk Truncation-Order Function](<growth-rate-en/0413 Growth Rate of the Disk Truncation-Order Function.pdf>) |
| 0414 | [在线紧路径函数的增长率](growth-rate-zh/在线紧路径函数的增长率.pdf) | [The Growth Rate of the Online Tight-Path Function](<growth-rate-en/0414 The Growth Rate of the Online Tight-Path Function.pdf>) |
| 0416 | [块子序列定理的增长率](growth-rate-zh/块子序列定理的增长率.pdf) | [Finite Values, Asymptotic Bounds, and Fast-Growing Levels for Friedman's Block Subsequence Function](<growth-rate-en/0416 Finite Values Asymptotic Bounds and Fast-Growing Levels for Friedman s Block Subsequence.pdf>) |
| 0417 | [基于图子式定理的348149个大数函数](growth-rate-zh/基于图子式定理的348149个大数函数.pdf) | [From 864 Graph-Minor Functions to 348,149 Parameter Combinations](<growth-rate-en/0417 From 864 Graph-Minor Functions to 348 149 Parameter Combinations.pdf>) |
| 0418 | [基于图子式定理的864个大数函数](growth-rate-zh/基于图子式定理的864个大数函数.pdf) | [Growth Classification of 864 Graph-Minor and Weak-Immersion Length Functions](<growth-rate-en/0418 Growth Classification of 864 Graph-Minor and Weak-Immersion Length Functions.pdf>) |
| 0424 | [多元单项式函数的增长率](growth-rate-zh/多元单项式函数的增长率.pdf) | [Growth of the Multivariate Monomial Function](<growth-rate-en/0424 Growth of the Multivariate Monomial Function.pdf>) |
| 0425 | [多列同步词函数的增长率](growth-rate-zh/多列同步词函数的增长率.pdf) | [Growth Rate of the Synchronized Multi-Column Word Function](<growth-rate-en/0425 Growth Rate of the Synchronized Multi-Column Word Function.pdf>) |
| 0426 | [多列嵌入长函数的增长率](growth-rate-zh/多列嵌入长函数的增长率.pdf) | [The Growth Rate of the Multicolumn Embedding Length Function](<growth-rate-en/0426 The Growth Rate of the Multicolumn Embedding Length Function.pdf>) |
| 0427 | [多参递归函数的增长率](growth-rate-zh/多参递归函数的增长率.pdf) | [The Growth Rate of the Multiparameter Recursion Function](<growth-rate-en/0427 The Growth Rate of the Multiparameter Recursion Function.pdf>) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0430–0591（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0430 | [多态整数极值函数的增长率](growth-rate-zh/多态整数极值函数的增长率.pdf) | [Growth of the Polymorphic Integer Extremum Function](<growth-rate-en/0430 Growth of the Polymorphic Integer Extremum Function.pdf>) |
| 0431 | [多态灭绝函数的增长率](growth-rate-zh/多态灭绝函数的增长率.pdf) | [Growth Rate of the Multistate Extinction Function](<growth-rate-en/0431 Growth Rate of the Multistate Extinction Function.pdf>) |
| 0432 | [多窗向量链函数的增长率](growth-rate-zh/多窗向量链函数的增长率.pdf) | [The Growth Rate of the Multi-Window Vector-Chain Function](<growth-rate-en/0432 The Growth Rate of the Multi-Window Vector-Chain Function.pdf>) |
| 0433 | [多组点集函数的增长率](growth-rate-zh/多组点集函数的增长率.pdf) | [Growth of the Multiple-Point-Set Function](<growth-rate-en/0433 Growth of the Multiple-Point-Set Function.pdf>) |
| 0434 | [多维仿射函数的增长率](growth-rate-zh/多维仿射函数的增长率.pdf) | [Growth Rate of the Multidimensional Affine Function](<growth-rate-en/0434 Growth Rate of the Multidimensional Affine Function.pdf>) |
| 0435 | [多维绝对带函数的增长率](growth-rate-zh/多维绝对带函数的增长率.pdf) | [Growth of the Multidimensional Absolute-Tape Function](<growth-rate-en/0435 Growth of the Multidimensional Absolute-Tape Function.pdf>) |
| 0437 | [多重燃烧数的上下界与增长率](growth-rate-zh/多重燃烧数的上下界与增长率.pdf) | [Diagonal Growth of the Generalized Fusible Function and a Veblen Lower Bound](<growth-rate-en/0437 Diagonal Growth of the Generalized Fusible Function and a Veblen Lower Bound.pdf>) |
| 0438 | [多项式不完备性函数不是快速增长函数](growth-rate-zh/多项式不完备性函数不是快速增长函数.pdf) | [Exact Values, Quantitative Bounds, and Fast-Growing Levels for the Polynomial Incompleteness Functions PP1–PP4](<growth-rate-en/0438 Exact Values Quantitative Bounds and Fast-Growing Levels for the Polynomial Incompletene.pdf>) |
| 0439 | [多项式分段函数的增长率](growth-rate-zh/多项式分段函数的增长率.pdf) | [Growth of the Piecewise Polynomial Function](<growth-rate-en/0439 Growth of the Piecewise Polynomial Function.pdf>) |
| 0440 | [多项式回返函数的增长率](growth-rate-zh/多项式回返函数的增长率.pdf) | [Growth Rate of the Polynomial Recurrence Function](<growth-rate-en/0440 Growth Rate of the Polynomial Recurrence Function.pdf>) |
| 0441 | [多项式移位函数的上下界与增长率](growth-rate-zh/多项式移位函数的上下界与增长率.pdf) | [Exact Values, Lower Bounds and the Fast-Growing Hierarchy for Limited Polynomial Shift Sequences](<growth-rate-en/0441 Exact Values Lower Bounds and the Fast-Growing Hierarchy for Limited Polynomial Shift Se.pdf>) |
| 0450 | [大规范集函数的增长率](growth-rate-zh/大规范集函数的增长率.pdf) | [Growth of the Large Canonical Set Function](<growth-rate-en/0450 Growth of the Large Canonical Set Function.pdf>) |
| 0451 | [大齐次集函数的增长率](growth-rate-zh/大齐次集函数的增长率.pdf) | [Growth of the Large Homogeneous Set Function](<growth-rate-en/0451 Growth of the Large Homogeneous Set Function.pdf>) |
| 0452 | [失正链长函数的增长率](growth-rate-zh/失正链长函数的增长率.pdf) | [Growth Rate of the Shortest Negativity Witness Function](<growth-rate-en/0452 Growth Rate of the Shortest Negativity Witness Function.pdf>) |
| 0454 | [子群畸变函数的增长率](growth-rate-zh/子群畸变函数的增长率.pdf) | [Growth of Subgroup Distortion Functions](<growth-rate-en/0454 Growth of Subgroup Distortion Functions.pdf>) |
| 0455 | [字典下降函数的增长率](growth-rate-zh/字典下降函数的增长率.pdf) | [Growth Rate of the Lexicographic Descent Function](<growth-rate-en/0455 Growth Rate of the Lexicographic Descent Function.pdf>) |
| 0456 | [字符串九头蛇函数的增长率](growth-rate-zh/字符串九头蛇函数的增长率.pdf) | [The Growth Rate of the String Hydra Function](<growth-rate-en/0456 The Growth Rate of the String Hydra Function.pdf>) |
| 0457 | [字符串步数函数的增长率](growth-rate-zh/字符串步数函数的增长率.pdf) | [Growth of the String Rewrite Step Function](<growth-rate-en/0457 Growth of the String Rewrite Step Function.pdf>) |
| 0458 | [字节脑计时函数的增长率](growth-rate-zh/字节脑计时函数的增长率.pdf) | [Growth Rate of the Byte Brainfuck Timing Function](<growth-rate-en/0458 Growth Rate of the Byte Brainfuck Timing Function.pdf>) |
| 0462 | [定向齐次列函数的增长率](growth-rate-zh/定向齐次列函数的增长率.pdf) | [Growth of the Order-Type Homogeneous Sequence Function](<growth-rate-en/0462 Growth of the Order-Type Homogeneous Sequence Function.pdf>) |
| 0464 | [定字母词链函数的增长率](growth-rate-zh/定字母词链函数的增长率.pdf) | [Growth Rate of the Fixed-Alphabet Word-Chain Function](<growth-rate-en/0464 Growth Rate of the Fixed-Alphabet Word-Chain Function.pdf>) |
| 0466 | [定式遗传换底函数的增长率](growth-rate-zh/定式遗传换底函数的增长率.pdf) | [Growth of the Fixed-Template Hereditary Base-Change Function](<growth-rate-en/0466 Growth of the Fixed-Template Hereditary Base-Change Function.pdf>) |
| 0467 | [定次位数拉姆齐问题](growth-rate-zh/定次位数拉姆齐问题.pdf) | [The Fixed-iteration Bit-length Ramsey Problem](<growth-rate-en/0467 The Fixed-iteration Bit-length Ramsey Problem.pdf>) |
| 0468 | [定次反链函数的增长率](growth-rate-zh/定次反链函数的增长率.pdf) | [Growth of the Prescribed-Degree Antichain Function](<growth-rate-en/0468 Growth of the Prescribed-Degree Antichain Function.pdf>) |
| 0469 | [定网输出函数的增长率](growth-rate-zh/定网输出函数的增长率.pdf) | [Growth of the Output Function for a Fixed Net](<growth-rate-en/0469 Growth of the Output Function for a Fixed Net.pdf>) |
| 0471 | [实核分块函数的增长率](growth-rate-zh/实核分块函数的增长率.pdf) | [The Growth Rate of the Real-Kernel Block Function](<growth-rate-en/0471 The Growth Rate of the Real-Kernel Block Function.pdf>) |
| 0472 | [寄存器产量函数的增长率](growth-rate-zh/寄存器产量函数的增长率.pdf) | [Growth of the Register Yield Function](<growth-rate-en/0472 Growth of the Register Yield Function.pdf>) |
| 0474 | [密度稳阈函数的增长率](growth-rate-zh/密度稳阈函数的增长率.pdf) | [Growth of the Density Stabilization Threshold Function](<growth-rate-en/0474 Growth of the Density Stabilization Threshold Function.pdf>) |
| 0475 | [密集直线数函数的增长率](growth-rate-zh/密集直线数函数的增长率.pdf) | [Growth Rate of the Dense-Line Number Function](<growth-rate-en/0475 Growth Rate of the Dense-Line Number Function.pdf>) |
| 0476 | [富代数集函数的精确值](growth-rate-zh/富代数集函数的精确值.pdf) | [Exact Evaluation of Friedman's Rich Algebraic Set Function](<growth-rate-en/0476 Exact Evaluation of Friedman s Rich Algebraic Set Function.pdf>) |
| 0477 | [富理想函数精确值](growth-rate-zh/富理想函数精确值.pdf) | [Exact Values of the Rich-Ideal Function, Extremal Monomial Sequences, and Ackermann Growth](<growth-rate-en/0477 Exact Values of the Rich-Ideal Function Extremal Monomial Sequences and Ackermann Growth.pdf>) |
| 0478 | [对数大齐次函数的增长率](growth-rate-zh/对数大齐次函数的增长率.pdf) | [Growth of the Logarithmic Large Homogeneous Set Function](<growth-rate-en/0478 Growth of the Logarithmic Large Homogeneous Set Function.pdf>) |
| 0479 | [对数推导函数的增长率](growth-rate-zh/对数推导函数的增长率.pdf) | [Growth Rate of the Logarithmic Derivation Function](<growth-rate-en/0479 Growth Rate of the Logarithmic Derivation Function.pdf>) |
| 0480 | [对数相邻比较函数的增长率](growth-rate-zh/对数相邻比较函数的增长率.pdf) | [Growth of the Logarithmic Adjacent Comparison Function](<growth-rate-en/0480 Growth of the Logarithmic Adjacent Comparison Function.pdf>) |
| 0481 | [对数齐次函数的增长率](growth-rate-zh/对数齐次函数的增长率.pdf) | [Growth Rate of the Logarithmic Homogeneity Function](<growth-rate-en/0481 Growth Rate of the Logarithmic Homogeneity Function.pdf>) |
| 0483 | [小解统一界函数的增长率](growth-rate-zh/小解统一界函数的增长率.pdf) | [The Growth Rate of the Uniform Small-Solution Bound](<growth-rate-en/0483 The Growth Rate of the Uniform Small-Solution Bound.pdf>) |
| 0484 | [少色齐次集函数的增长率](growth-rate-zh/少色齐次集函数的增长率.pdf) | [Growth of the Few-Color Homogeneous Set Function](<growth-rate-en/0484 Growth of the Few-Color Homogeneous Set Function.pdf>) |
| 0485 | [尺寸相变边长函数的增长率](growth-rate-zh/尺寸相变边长函数的增长率.pdf) | [Growth Rate of the Size-driven Phase-transition Side-length Function](<growth-rate-en/0485 Growth Rate of the Size-driven Phase-transition Side-length Function.pdf>) |
| 0487 | [局部化基本列记号](growth-rate-zh/局部化基本列记号.pdf) | [Localization-Based Fundamental-Sequence Notation](<growth-rate-en/0487 Localization-Based Fundamental-Sequence Notation.pdf>) |
| 0488 | [局部坏序函数的增长率](growth-rate-zh/局部坏序函数的增长率.pdf) | [Growth Rate of the Locally Controlled Bad-Sequence Function](<growth-rate-en/0488 Growth Rate of the Locally Controlled Bad-Sequence Function.pdf>) |
| 0489 | [局部增量函数的增长率](growth-rate-zh/局部增量函数的增长率.pdf) | [The Growth Rate of the Local-Increment Function](<growth-rate-en/0489 The Growth Rate of the Local-Increment Function.pdf>) |
| 0490 | [局部红边数函数的增长率](growth-rate-zh/局部红边数函数的增长率.pdf) | [Growth of the Local Red-Edge Count Function](<growth-rate-en/0490 Growth of the Local Red-Edge Count Function.pdf>) |
| 0491 | [局部范数下降函数的增长率](growth-rate-zh/局部范数下降函数的增长率.pdf) | [Growth Rate of the Local-norm Descent Function](<growth-rate-en/0491 Growth Rate of the Local-norm Descent Function.pdf>) |
| 0492 | [嵌入描述极值函数的增长率](growth-rate-zh/嵌入描述极值函数的增长率.pdf) | [Growth Rate of the Extremal Function for Embedding-Language Descriptions](<growth-rate-en/0492 Growth Rate of the Extremal Function for Embedding-Language Descriptions.pdf>) |
| 0493 | [嵌套Goodstein序列的上下界与增长率](growth-rate-zh/嵌套Goodstein序列的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Three Ackermannian Goodstein Functions](<growth-rate-en/0493 Exact Values and Fast-Growing Bounds for Three Ackermannian Goodstein Functions.pdf>) |
| 0494 | [嵌套最小递归函数的上下界与增长率](growth-rate-zh/嵌套最小递归函数的上下界与增长率.pdf) | [Finite Witness Functions for Friedman's Nested Min Recursion](<growth-rate-en/0494 Finite Witness Functions for Friedman s Nested Min Recursion.pdf>) |
| 0496 | [嵌套覆盖证长函数的增长率](growth-rate-zh/嵌套覆盖证长函数的增长率.pdf) | [Growth of the Nested Coverability Witness-Length Function](<growth-rate-en/0496 Growth of the Nested Coverability Witness-Length Function.pdf>) |
| 0498 | [嵌套重置输出函数的增长率](growth-rate-zh/嵌套重置输出函数的增长率.pdf) | [Growth Rate of the Nested-Reset Output Function](<growth-rate-en/0498 Growth Rate of the Nested-Reset Output Function.pdf>) |
| 0502 | [布尔泛函量函数的增长率](growth-rate-zh/布尔泛函量函数的增长率.pdf) | [Growth of the Boolean Functional Count](<growth-rate-en/0502 Growth of the Boolean Functional Count.pdf>) |
| 0504 | [带参归纳类函数的增长率](growth-rate-zh/带参归纳类函数的增长率.pdf) | [Growth Rate of the Function Classes for Induction with Parameters](<growth-rate-en/0504 Growth Rate of the Function Classes for Induction with Parameters.pdf>) |
| 0506 | [常微分输出函数的增长率](growth-rate-zh/常微分输出函数的增长率.pdf) | [Growth Rate of a Polynomial ODE Output Function](<growth-rate-en/0506 Growth Rate of a Polynomial ODE Output Function.pdf>) |
| 0516 | [平移不可变素数集的上下界与增长率](growth-rate-zh/平移不可变素数集的上下界与增长率.pdf) | [The ε₀-Growth of the Minimum Maximum Prime in Strongly Shift-Indiscernible Sets](<growth-rate-en/0516 The varepsilon 0 -Growth of the Minimum Maximum Prime in Strongly Shift-Indiscernible Se.pdf>) |
| 0517 | [平衡表示距函数的增长率](growth-rate-zh/平衡表示距函数的增长率.pdf) | [Growth Rate of the Balanced-Presentation Distance Function](<growth-rate-en/0517 Growth Rate of the Balanced-Presentation Distance Function.pdf>) |
| 0518 | [平面SCG增长率为BO](growth-rate-zh/平面SCG增长率为BO.pdf) | [Lengths of Planar Subcubic Graph Bad Sequences and the Fast-Growing Hierarchy](<growth-rate-en/0518 Lengths of Planar Subcubic Graph Bad Sequences and the Fast-Growing Hierarchy.pdf>) |
| 0519 | [年龄财富极小函数的增长率](growth-rate-zh/年龄财富极小函数的增长率.pdf) | [The Growth Rate of the Age–Wealth Minimum Function](<growth-rate-en/0519 The Growth Rate of the Age Wealth Minimum Function.pdf>) |
| 0524 | [序数多重集函数的增长率](growth-rate-zh/序数多重集函数的增长率.pdf) | [Growth Rate of the Ordinal Multiset Function](<growth-rate-en/0524 Growth Rate of the Ordinal Multiset Function.pdf>) |
| 0528 | [序等价函数不是快速增长函数](growth-rate-zh/序等价函数不是快速增长函数.pdf) | [Exact Computation, Asymptotic Bounds, and the Fast-Growing Hierarchy for the Order-Equivalence Function](<growth-rate-en/0528 Exact Computation Asymptotic Bounds and the Fast-Growing Hierarchy for the Order-Equival.pdf>) |
| 0529 | [序等价阈值函数的增长率](growth-rate-zh/序等价阈值函数的增长率.pdf) | [Growth Rate of the Order-Equivalence Threshold Function](<growth-rate-en/0529 Growth Rate of the Order-Equivalence Threshold Function.pdf>) |
| 0531 | [延迟方程值函数的增长率](growth-rate-zh/延迟方程值函数的增长率.pdf) | [Growth of the Value Function for a Delay Equation](<growth-rate-en/0531 Growth of the Value Function for a Delay Equation.pdf>) |
| 0534 | [异枝无序树函数的增长率](growth-rate-zh/异枝无序树函数的增长率.pdf) | [Growth Rates for Unordered Trees with Distinct Branches](<growth-rate-en/0534 Growth Rates for Unordered Trees with Distinct Branches.pdf>) |
| 0535 | [异生导线函数的增长率](growth-rate-zh/异生导线函数的增长率.pdf) | [Growth Rate of the HighLife–Wireworld Functions](<growth-rate-en/0535 Growth Rate of the HighLife Wireworld Functions.pdf>) |
| 0536 | [弱升标号二叉树的上下界与增长率](growth-rate-zh/弱升标号二叉树的上下界与增长率.pdf) | [Finite Bad Sequences of Weakly Ascending Labeled Binary Trees](<growth-rate-en/0536 Finite Bad Sequences of Weakly Ascending Labeled Binary Trees.pdf>) |
| 0537 | [弱单后继判函数的增长率](growth-rate-zh/弱单后继判函数的增长率.pdf) | [Growth of the Weak Monadic Successor State-Complexity Function](<growth-rate-en/0537 Growth of the Weak Monadic Successor State-Complexity Function.pdf>) |
| 0540 | [弱换底归零函数的增长率](growth-rate-zh/弱换底归零函数的增长率.pdf) | [Growth Rate of the Weak Base-Change Lifetime](<growth-rate-en/0540 Growth Rate of the Weak Base-Change Lifetime.pdf>) |
| 0541 | [弱换底步数函数的增长率](growth-rate-zh/弱换底步数函数的增长率.pdf) | [Growth Rate of the Weak Base-Change Step Function](<growth-rate-en/0541 Growth Rate of the Weak Base-Change Step Function.pdf>) |
| 0542 | [弱计算网函数的增长率](growth-rate-zh/弱计算网函数的增长率.pdf) | [The Growth Rate of the Weak-Computing Net Function](<growth-rate-en/0542 The Growth Rate of the Weak-Computing Net Function.pdf>) |
| 0543 | [弱递增子序列的上下界和增长率](growth-rate-zh/弱递增子序列的上下界和增长率.pdf) | [Exact Values, Explicit Bounds, and Fast-Growing Hierarchy Classification for the Weakly Increasing Subsequence Function](<growth-rate-en/0543 Exact Values Explicit Bounds and Fast-Growing Hierarchy Classification for the Weakly In.pdf>) |
| 0544 | [弱齐次路径函数的增长率](growth-rate-zh/弱齐次路径函数的增长率.pdf) | [Growth of the Weakly Homogeneous Path Function](<growth-rate-en/0544 Growth of the Weakly Homogeneous Path Function.pdf>) |
| 0545 | [强制模式长函数的增长率](growth-rate-zh/强制模式长函数的增长率.pdf) | [Growth Rate of the Forced Pattern Length Function](<growth-rate-en/0545 Growth Rate of the Forced Pattern Length Function.pdf>) |
| 0546 | [强制牌局极值函数的增长率](growth-rate-zh/强制牌局极值函数的增长率.pdf) | [Growth Rate of the Forced-Game Extremal Function](<growth-rate-en/0546 Growth Rate of the Forced-Game Extremal Function.pdf>) |
| 0547 | [强控宽峰值函数的增长率](growth-rate-zh/强控宽峰值函数的增长率.pdf) | [Growth of the Strongly Controlled Width and Peak Functions](<growth-rate-en/0547 Growth of the Strongly Controlled Width and Peak Functions.pdf>) |
| 0548 | [强相邻齐次函数的增长率](growth-rate-zh/强相邻齐次函数的增长率.pdf) | [The Growth Rate of the Strong Adjacent Homogeneity Function](<growth-rate-en/0548 The Growth Rate of the Strong Adjacent Homogeneity Function.pdf>) |
| 0550 | [循环多基函数的增长率](growth-rate-zh/循环多基函数的增长率.pdf) | [Growth of the Cyclic Multibase Function](<growth-rate-en/0550 Growth of the Cyclic Multibase Function.pdf>) |
| 0551 | [循环子群畸变函数的增长率](growth-rate-zh/循环子群畸变函数的增长率.pdf) | [Growth Rate of the Cyclic Subgroup Distortion Function](<growth-rate-en/0551 Growth Rate of the Cyclic Subgroup Distortion Function.pdf>) |
| 0552 | [循环畸变函数的增长率](growth-rate-zh/循环畸变函数的增长率.pdf) | [Growth Rate of the Cyclic Distortion Function](<growth-rate-en/0552 Growth Rate of the Cyclic Distortion Function.pdf>) |
| 0553 | [微分延长函数的增长率](growth-rate-zh/微分延长函数的增长率.pdf) | [Growth Rate of the Differential Prolongation Function](<growth-rate-en/0553 Growth Rate of the Differential Prolongation Function.pdf>) |
| 0554 | [微分核延拓函数的增长率](growth-rate-zh/微分核延拓函数的增长率.pdf) | [The Growth Rate of the Differential Kernel Prolongation Function](<growth-rate-en/0554 The Growth Rate of the Differential Kernel Prolongation Function.pdf>) |
| 0555 | [微分连通函数的增长率](growth-rate-zh/微分连通函数的增长率.pdf) | [Growth of the Differential Connectivity Function](<growth-rate-en/0555 Growth of the Differential Connectivity Function.pdf>) |
| 0556 | [微型标签函数的增长率](growth-rate-zh/微型标签函数的增长率.pdf) | [Growth of the Tiny Tag Function](<growth-rate-en/0556 Growth of the Tiny Tag Function.pdf>) |
| 0557 | [必停网运行长函数的增长率](growth-rate-zh/必停网运行长函数的增长率.pdf) | [Growth Rate of the Longest Run Function for Universally Terminating Petri Nets](<growth-rate-en/0557 Growth Rate of the Longest Run Function for Universally Terminating Petri Nets.pdf>) |
| 0558 | [必停轨长函数的增长率](growth-rate-zh/必停轨长函数的增长率.pdf) | [Growth Rate of the Longest-Run Function for Terminating Petri Nets](<growth-rate-en/0558 Growth Rate of the Longest-Run Function for Terminating Petri Nets.pdf>) |
| 0559 | [快速换底游走记号](growth-rate-zh/快速换底游走记号.pdf) | [Fast Base-Change Walk Notation](<growth-rate-en/0559 Fast Base-Change Walk Notation.pdf>) |
| 0560 | [总偏差分割函数的增长率](growth-rate-zh/总偏差分割函数的增长率.pdf) | [The Growth Rate of the Total-Deviation Partition Function](<growth-rate-en/0560 The Growth Rate of the Total-Deviation Partition Function.pdf>) |
| 0562 | [慢增单项式函数的增长率](growth-rate-zh/慢增单项式函数的增长率.pdf) | [Growth of the Slow-Degree Monomial Function](<growth-rate-en/0562 Growth of the Slow-Degree Monomial Function.pdf>) |
| 0563 | [慢时钟基列函数的增长率](growth-rate-zh/慢时钟基列函数的增长率.pdf) | [Growth Rate of the Slow-Clock Fundamental-Sequence Function](<growth-rate-en/0563 Growth Rate of the Slow-Clock Fundamental-Sequence Function.pdf>) |
| 0564 | [慢时钟换底函数的增长率](growth-rate-zh/慢时钟换底函数的增长率.pdf) | [Growth Rate of the Slow-Clock Base-Change Function](<growth-rate-en/0564 Growth Rate of the Slow-Clock Base-Change Function.pdf>) |
| 0565 | [慢证明码函数的增长率](growth-rate-zh/慢证明码函数的增长率.pdf) | [Growth Rate of the Slow-Proof Code Functions](<growth-rate-en/0565 Growth Rate of the Slow-Proof Code Functions.pdf>) |
| 0567 | [扩展Paris-Harrington函数的上下界与增长率](growth-rate-zh/扩展Paris-Harrington函数的上下界与增长率.pdf) | [Asymptotic Bounds and the Fast-Growing Hierarchy for Extended Paris–Harrington Functions](<growth-rate-en/0567 Asymptotic Bounds and the Fast-Growing Hierarchy for Extended Paris Harrington Functions.pdf>) |
| 0573 | [扭元阶数函数的增长率](growth-rate-zh/扭元阶数函数的增长率.pdf) | [Growth of the Torsion-Order Function](<growth-rate-en/0573 Growth of the Torsion-Order Function.pdf>) |
| 0574 | [投影齐次列函数的增长率](growth-rate-zh/投影齐次列函数的增长率.pdf) | [Growth of the Projection-Homogeneous Sequence Function](<growth-rate-en/0574 Growth of the Projection-Homogeneous Sequence Function.pdf>) |
| 0575 | [折叠三元半径函数的增长率](growth-rate-zh/折叠三元半径函数的增长率.pdf) | [Growth Rate of the Collapsing-Triple Radius Function](<growth-rate-en/0575 Growth Rate of the Collapsing-Triple Radius Function.pdf>) |
| 0580 | [括号清空函数的增长率](growth-rate-zh/括号清空函数的增长率.pdf) | [Growth of the Bracket-Clearing Function](<growth-rate-en/0580 Growth of the Bracket-Clearing Function.pdf>) |
| 0581 | [指数列半径函数的增长率](growth-rate-zh/指数列半径函数的增长率.pdf) | [Growth Rate of the Exponential Sequence Radius Function](<growth-rate-en/0581 Growth Rate of the Exponential Sequence Radius Function.pdf>) |
| 0582 | [指数反链函数的增长率](growth-rate-zh/指数反链函数的增长率.pdf) | [Growth Rate of the Exponent-Antichain Function](<growth-rate-en/0582 Growth Rate of the Exponent-Antichain Function.pdf>) |
| 0585 | [指数尾段反例函数的增长率](growth-rate-zh/指数尾段反例函数的增长率.pdf) | [Growth of the Exponential-Tail Counterexample Function](<growth-rate-en/0585 Growth of the Exponential-Tail Counterexample Function.pdf>) |
| 0587 | [指数计数函数不是快速增长的函数](growth-rate-zh/指数计数函数不是快速增长的函数.pdf) | [Weiermann's Exponential-Norm Counting Function — Definition Audit, Exact Values, and Asymptotic Bounds](<growth-rate-en/0587 Weiermann s Exponential-Norm Counting Function Definition Audit Exact Values and Asympto.pdf>) |
| 0588 | [指针抽象机函数的增长率](growth-rate-zh/指针抽象机函数的增长率.pdf) | [Growth Rate of the Pointer Abstract-Machine Function](<growth-rate-en/0588 Growth Rate of the Pointer Abstract-Machine Function.pdf>) |
| 0589 | [损耗覆盖证长函数的增长率](growth-rate-zh/损耗覆盖证长函数的增长率.pdf) | [Growth Rate of the Lossy Coverability Witness-Length Function](<growth-rate-en/0589 Growth Rate of the Lossy Coverability Witness-Length Function.pdf>) |
| 0590 | [损耗计数器函数的增长率](growth-rate-zh/损耗计数器函数的增长率.pdf) | [The Growth Rate of the Lossy Counter Function](<growth-rate-en/0590 The Growth Rate of the Lossy Counter Function.pdf>) |
| 0591 | [损耗通道函数的增长率](growth-rate-zh/损耗通道函数的增长率.pdf) | [Growth of the Lossy Channel Function](<growth-rate-en/0591 Growth of the Lossy Channel Function.pdf>) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0592–0767（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0592 | [损耗通道证长函数的增长率](growth-rate-zh/损耗通道证长函数的增长率.pdf) | [Growth of the Lossy Channel Witness-Length Function](<growth-rate-en/0592 Growth of the Lossy Channel Witness-Length Function.pdf>) |
| 0593 | [换位词阈函数的增长率](growth-rate-zh/换位词阈函数的增长率.pdf) | [Growth Rate of the Commutator Word Threshold Function](<growth-rate-en/0593 Growth Rate of the Commutator Word Threshold Function.pdf>) |
| 0595 | [换能器步数函数的增长率](growth-rate-zh/换能器步数函数的增长率.pdf) | [Growth Rate of the Transducer Step Function](<growth-rate-en/0595 Growth Rate of the Transducer Step Function.pdf>) |
| 0596 | [推箱最短值函数的增长率](growth-rate-zh/推箱最短值函数的增长率.pdf) | [The Growth Rate of the Sokoban Shortest-Solution Function](<growth-rate-en/0596 The Growth Rate of the Sokoban Shortest-Solution Function.pdf>) |
| 0600 | [收敛慢证明函数的增长率](growth-rate-zh/收敛慢证明函数的增长率.pdf) | [Growth of the Slow Proof Function for Convergence](<growth-rate-en/0600 Growth of the Slow Proof Function for Convergence.pdf>) |
| 0602 | [改写距离极值函数的增长率](growth-rate-zh/改写距离极值函数的增长率.pdf) | [The Growth Rate of the Rewrite-Distance Extremal Function](<growth-rate-en/0602 The Growth Rate of the Rewrite-Distance Extremal Function.pdf>) |
| 0603 | [放球函数的增长率](growth-rate-zh/放球函数的增长率.pdf) | [The Single-Round Output of a Three-Box Prime-Factor Replacement Process](<growth-rate-en/0603 The Single-Round Output of a Three-Box Prime-Factor Replacement Process.pdf>) |
| 0604 | [放球问题的上下界](growth-rate-zh/放球问题的上下界.pdf) | [The Output After Sixty-Four Rounds of the Three-Box Prime-Factor Replacement Process](<growth-rate-en/0604 The Output After Sixty-Four Rounds of the Three-Box Prime-Factor Replacement Process.pdf>) |
| 0606 | [数值函数不等式的上下界与增长率](growth-rate-zh/数值函数不等式的上下界与增长率.pdf) | [Numerical Bounds and Asymptotic Growth of Friedman's Finite Adjacent Ramsey Function](<growth-rate-en/0606 Numerical Bounds and Asymptotic Growth of Friedman s Finite Adjacent Ramsey Function.pdf>) |
| 0609 | [数据网步数函数的增长率](growth-rate-zh/数据网步数函数的增长率.pdf) | [Growth of the Data-Net Step-Count Function](<growth-rate-en/0609 Growth of the Data-Net Step-Count Function.pdf>) |
| 0611 | [数组嵌入函数的精确值](growth-rate-zh/数组嵌入函数的精确值.pdf) | [An Exact Formula and Ackermannian Growth for the Array Embedding Function](<growth-rate-en/0611 An Exact Formula and Ackermannian Growth for the Array Embedding Function.pdf>) |
| 0612 | [数组编程函数的增长率](growth-rate-zh/数组编程函数的增长率.pdf) | [Growth Rate of the Array Programming Function](<growth-rate-en/0612 Growth Rate of the Array Programming Function.pdf>) |
| 0613 | [数论函数的上下界与增长率](growth-rate-zh/数论函数的上下界与增长率.pdf) | [Finite Extremal Values and the Fast-Growing Hierarchy for Friedman's Divisibility Antichain Function](<growth-rate-en/0613 Finite Extremal Values and the Fast-Growing Hierarchy for Friedman s Divisibility Antich.pdf>) |
| 0614 | [整倍数差窗函数的增长率](growth-rate-zh/整倍数差窗函数的增长率.pdf) | [The Growth Rate of the Multiple-Difference Window Function](<growth-rate-en/0614 The Growth Rate of the Multiple-Difference Window Function.pdf>) |
| 0615 | [整元脑语言函数的增长率](growth-rate-zh/整元脑语言函数的增长率.pdf) | [The Growth Rate of the Integer-Cell Brainfuck Function](<growth-rate-en/0615 The Growth Rate of the Integer-Cell Brainfuck Function.pdf>) |
| 0617 | [整块同质界函数的增长率](growth-rate-zh/整块同质界函数的增长率.pdf) | [Growth of the Homogeneous Full-Block Bound Function](<growth-rate-en/0617 Growth of the Homogeneous Full-Block Bound Function.pdf>) |
| 0619 | [整球分商函数的增长率](growth-rate-zh/整球分商函数的增长率.pdf) | [Growth Rate of the Whole-Ball Quotient Function](<growth-rate-en/0619 Growth Rate of the Whole-Ball Quotient Function.pdf>) |
| 0620 | [整迭代模长函数的增长率](growth-rate-zh/整迭代模长函数的增长率.pdf) | [The Growth Rate of the Iterated Entire-Function Maximum Modulus](<growth-rate-en/0620 The Growth Rate of the Iterated Entire-Function Maximum Modulus.pdf>) |
| 0621 | [整除性质函数的上下界与增长率](growth-rate-zh/整除性质函数的上下界与增长率.pdf) | [Friedman's Divisibility Function — Exact Values, Explicit Bounds, and Ackermann-Type Growth](<growth-rate-en/0621 Friedman s Divisibility Function Exact Values Explicit Bounds and Ackermann-Type Growth.pdf>) |
| 0623 | [文法向量函数的增长率](growth-rate-zh/文法向量函数的增长率.pdf) | [Growth of the Grammar Vector Function](<growth-rate-en/0623 Growth of the Grammar Vector Function.pdf>) |
| 0624 | [文法状态函数的增长率](growth-rate-zh/文法状态函数的增长率.pdf) | [Growth Rate of the Grammar State Function](<growth-rate-en/0624 Growth Rate of the Grammar State Function.pdf>) |
| 0625 | [文法输出函数的增长率](growth-rate-zh/文法输出函数的增长率.pdf) | [Growth Rate of the Grammar Output Function](<growth-rate-en/0625 Growth Rate of the Grammar Output Function.pdf>) |
| 0629 | [方块熵稳函数的增长率](growth-rate-zh/方块熵稳函数的增长率.pdf) | [Growth of the Square-Block Entropy Stabilization Function](<growth-rate-en/0629 Growth of the Square-Block Entropy Stabilization Function.pdf>) |
| 0631 | [方程组极值函数的增长率](growth-rate-zh/方程组极值函数的增长率.pdf) | [Growth Rate of the Equation-System Extremal Function](<growth-rate-en/0631 Growth Rate of the Equation-System Extremal Function.pdf>) |
| 0632 | [施氏区间函数的增长率](growth-rate-zh/施氏区间函数的增长率.pdf) | [Growth Rates of Schreier Interval Functions](<growth-rate-en/0632 Growth Rates of Schreier Interval Functions.pdf>) |
| 0633 | [无函求值步函数的增长率](growth-rate-zh/无函求值步函数的增长率.pdf) | [The Growth Rate of the Unlambda Evaluation-Step Function](<growth-rate-en/0633 The Growth Rate of the Unlambda Evaluation-Step Function.pdf>) |
| 0634 | [无参归纳类函数的增长率](growth-rate-zh/无参归纳类函数的增长率.pdf) | [Growth Rates of Functions Provably Total under Parameter-Free Induction](<growth-rate-en/0634 Growth Rates of Functions Provably Total under Parameter-Free Induction.pdf>) |
| 0635 | [无序回归 Ramsey 数的上下界与增长率](<growth-rate-zh/无序回归 Ramsey 数的上下界与增长率.pdf>) | [Exact Small Unordered Regressive Ramsey Numbers and the Fast-Growing Hierarchy](<growth-rate-en/0635 Exact Small Unordered Regressive Ramsey Numbers and the Fast-Growing Hierarchy.pdf>) |
| 0636 | [无序树下降函数的增长率](growth-rate-zh/无序树下降函数的增长率.pdf) | [Growth Rate of the Unordered Tree Descent Function](<growth-rate-en/0636 Growth Rate of the Unordered Tree Descent Function.pdf>) |
| 0639 | [无收缩搜证函数的增长率](growth-rate-zh/无收缩搜证函数的增长率.pdf) | [Growth of the Contraction-Free Proof-Search Function](<growth-rate-en/0639 Growth of the Contraction-Free Proof-Search Function.pdf>) |
| 0640 | [无星等价判函数的增长率](growth-rate-zh/无星等价判函数的增长率.pdf) | [Growth Rates of the Star-Free Equivalence Functions](<growth-rate-en/0640 Growth Rates of the Star-Free Equivalence Functions.pdf>) |
| 0642 | [无结球复杂函数的增长率](growth-rate-zh/无结球复杂函数的增长率.pdf) | [Growth Rate of the Unknotted Sphere Complexity Function](<growth-rate-en/0642 Growth Rate of the Unknotted Sphere Complexity Function.pdf>) |
| 0643 | [无阻挫截断函数的增长率](growth-rate-zh/无阻挫截断函数的增长率.pdf) | [Growth Rate of the Frustration-Free Cutoff Function](<growth-rate-en/0643 Growth Rate of the Frustration-Free Cutoff Function.pdf>) |
| 0645 | [无限像描述函数的增长率](growth-rate-zh/无限像描述函数的增长率.pdf) | [Growth of the Infinite-Image Description Function](<growth-rate-en/0645 Growth of the Infinite-Image Description Function.pdf>) |
| 0649 | [无限棋有限杀函数的增长率](growth-rate-zh/无限棋有限杀函数的增长率.pdf) | [Growth Rate of the Finite-Mate Function in Infinite Chess](<growth-rate-en/0649 Growth Rate of the Finite-Mate Function in Infinite Chess.pdf>) |
| 0651 | [无限离散独立性函数的上下界与增长率](growth-rate-zh/无限离散独立性函数的上下界与增长率.pdf) | [Exact Values and Growth Bounds for Friedman's Infinite Discrete Independence Function](<growth-rate-en/0651 Exact Values and Growth Bounds for Friedman s Infinite Discrete Independence Function.pdf>) |
| 0652 | [无限秩计数函数的增长率](growth-rate-zh/无限秩计数函数的增长率.pdf) | [Growth of the Infinite-Rank Counting Function](<growth-rate-en/0652 Growth of the Infinite-Rank Counting Function.pdf>) |
| 0665 | [最大系数下降函数的增长率](growth-rate-zh/最大系数下降函数的增长率.pdf) | [Growth of the Maximum-Coefficient Descent Function](<growth-rate-en/0665 Growth of the Maximum-Coefficient Descent Function.pdf>) |
| 0667 | [最小填充直径函数的增长率](growth-rate-zh/最小填充直径函数的增长率.pdf) | [Growth Rate of the Minimum Filling Diameter Function](<growth-rate-en/0667 Growth Rate of the Minimum Filling Diameter Function.pdf>) |
| 0668 | [最小模型长函数的增长率](growth-rate-zh/最小模型长函数的增长率.pdf) | [Growth Rates of Minimum Model Length Functions](<growth-rate-en/0668 Growth Rates of Minimum Model Length Functions.pdf>) |
| 0670 | [最小部分模型函数的增长率](growth-rate-zh/最小部分模型函数的增长率.pdf) | [The Growth Rate of the Minimum Partial-Model Function](<growth-rate-en/0670 The Growth Rate of the Minimum Partial-Model Function.pdf>) |
| 0671 | [最小面积函数的增长率](growth-rate-zh/最小面积函数的增长率.pdf) | [Growth of the Minimum Area Function](<growth-rate-en/0671 Growth of the Minimum Area Function.pdf>) |
| 0673 | [最短公共词函数的增长率](growth-rate-zh/最短公共词函数的增长率.pdf) | [Growth Rate of the Shortest Common Word Function](<growth-rate-en/0673 Growth Rate of the Shortest Common Word Function.pdf>) |
| 0674 | [最短共轭长函数的增长率](growth-rate-zh/最短共轭长函数的增长率.pdf) | [Growth Rates of the Shortest Conjugator Length Function](<growth-rate-en/0674 Growth Rates of the Shortest Conjugator Length Function.pdf>) |
| 0675 | [最短匹配长度函数的增长率](growth-rate-zh/最短匹配长度函数的增长率.pdf) | [Growth of the Shortest-Match-Length Function](<growth-rate-en/0675 Growth of the Shortest-Match-Length Function.pdf>) |
| 0676 | [最短可达见证函数的增长率](growth-rate-zh/最短可达见证函数的增长率.pdf) | [The Growth Rate of the Shortest Reachability-Witness Function](<growth-rate-en/0676 The Growth Rate of the Shortest Reachability-Witness Function.pdf>) |
| 0677 | [最短可达路函数的增长率](growth-rate-zh/最短可达路函数的增长率.pdf) | [Growth of the Shortest Reachability Path Function](<growth-rate-en/0677 Growth of the Shortest Reachability Path Function.pdf>) |
| 0678 | [最短回文词函数的增长率](growth-rate-zh/最短回文词函数的增长率.pdf) | [Growth Rate of the Shortest Palindrome Function](<growth-rate-en/0678 Growth Rate of the Shortest Palindrome Function.pdf>) |
| 0679 | [最短描述用时函数的增长率](growth-rate-zh/最短描述用时函数的增长率.pdf) | [Growth Rate of the Running Time of Shortest Descriptions](<growth-rate-en/0679 Growth Rate of the Running Time of Shortest Descriptions.pdf>) |
| 0680 | [最短正规步数函数的增长率](growth-rate-zh/最短正规步数函数的增长率.pdf) | [Growth Rates of the Shortest Normalization Length Function](<growth-rate-en/0680 exact-budget split 19 and 20 fix leading Q count k.pdf>) |
| 0681 | [最邻零点函数的增长率](growth-rate-zh/最邻零点函数的增长率.pdf) | [Growth of the Nearest-Zero Function](<growth-rate-en/0681 Growth of the Nearest-Zero Function.pdf>) |
| 0682 | [最长归约链函数的增长率](growth-rate-zh/最长归约链函数的增长率.pdf) | [The Growth Rate of the Longest Reduction-Chain Function](<growth-rate-en/0682 The Growth Rate of the Longest Reduction-Chain Function.pdf>) |
| 0683 | [最长正规步数函数的增长率](growth-rate-zh/最长正规步数函数的增长率.pdf) | [Growth of the Longest Normalization Function](<growth-rate-en/0683 Growth of the Longest Normalization Function.pdf>) |
| 0684 | [最长消切链函数的增长率](growth-rate-zh/最长消切链函数的增长率.pdf) | [Growth Rate of the Longest Cut-Elimination Chain Function](<growth-rate-en/0684 Growth Rate of the Longest Cut-Elimination Chain Function.pdf>) |
| 0685 | [最长非空段函数的增长率](growth-rate-zh/最长非空段函数的增长率.pdf) | [Growth Rate of the Longest Nonempty Run Function](<growth-rate-en/0685 Growth Rate of the Longest Nonempty Run Function.pdf>) |
| 0691 | [有序树下降函数的增长率](growth-rate-zh/有序树下降函数的增长率.pdf) | [Growth Rate of the Ordered-Tree Descent Function](<growth-rate-en/0691 Growth Rate of the Ordered-Tree Descent Function.pdf>) |
| 0693 | [有序紧路径函数的增长率](growth-rate-zh/有序紧路径函数的增长率.pdf) | [Growth of the Ordered Tight-Path Function](<growth-rate-en/0693 Growth of the Ordered Tight-Path Function.pdf>) |
| 0697 | [有损向量分支函数的增长率](growth-rate-zh/有损向量分支函数的增长率.pdf) | [Growth Rate of the Lossy Vector Branching Function](<growth-rate-en/0697 Growth Rate of the Lossy Vector Branching Function.pdf>) |
| 0698 | [有损改写轮数函数的增长率](growth-rate-zh/有损改写轮数函数的增长率.pdf) | [Growth Rates of the Lossy Rewriting Round Function](<growth-rate-en/0698 Growth Rates of the Lossy Rewriting Round Function.pdf>) |
| 0705 | [有限Ramsey函数不是快速增长函数](growth-rate-zh/有限Ramsey函数不是快速增长函数.pdf) | [Exact Values and Growth of a Finite Ramsey Density Function](<growth-rate-en/0705 Exact Values and Growth of a Finite Ramsey Density Function.pdf>) |
| 0707 | [有限下闭集函数的增长率](growth-rate-zh/有限下闭集函数的增长率.pdf) | [Growth of the Finite Downset Function](<growth-rate-en/0707 Growth of the Finite Downset Function.pdf>) |
| 0708 | [有限反射见证函数的增长率](growth-rate-zh/有限反射见证函数的增长率.pdf) | [The Growth Rate of the Finite Reflection Witness Function](<growth-rate-en/0708 The Growth Rate of the Finite Reflection Witness Function.pdf>) |
| 0709 | [有限可达规模函数的增长率](growth-rate-zh/有限可达规模函数的增长率.pdf) | [Growth Rate of the Finite Reachability Size Functions](<growth-rate-en/0709 Growth Rate of the Finite Reachability Size Functions.pdf>) |
| 0710 | [有限和阈值函数的增长率](growth-rate-zh/有限和阈值函数的增长率.pdf) | [Growth Rates of the Finite-Sums Threshold Function](<growth-rate-en/0710 Growth Rates of the Finite-Sums Threshold Function.pdf>) |
| 0711 | [有限商分离函数的增长率](growth-rate-zh/有限商分离函数的增长率.pdf) | [Growth of the Finite-Quotient Separation Function](<growth-rate-en/0711 Growth of the Finite-Quotient Separation Function.pdf>) |
| 0712 | [有限层换底函数的增长率](growth-rate-zh/有限层换底函数的增长率.pdf) | [The Growth Rate of the Finite-Level Base-Change Function](<growth-rate-en/0712 The Growth Rate of the Finite-Level Base-Change Function.pdf>) |
| 0713 | [有限承诺游戏的上下界与增长率](growth-rate-zh/有限承诺游戏的上下界与增长率.pdf) | [Large-Number Functions from Finite Promise Games](<growth-rate-en/0713 Large-Number Functions from Finite Promise Games.pdf>) |
| 0716 | [有限树宽函数的上下界与增长率](growth-rate-zh/有限树宽函数的上下界与增长率.pdf) | [Numerical Bounds for Finite Bounded-Treewidth Graph Minor Functions and the Critical Buchholz Growth Level](<growth-rate-en/0716 Numerical Bounds for Finite Bounded-Treewidth Graph Minor Functions and the Critical Buc.pdf>) |
| 0718 | [有限树间隙嵌入函数的上下界与增长率](growth-rate-zh/有限树间隙嵌入函数的上下界与增长率.pdf) | [Quantitative Growth of Internal Finite-Tree Gap-Embedding Functions and Descent-Recursive Upper Bounds Near the Takeuti Ordinal](<growth-rate-en/0718 Quantitative Growth of Internal Finite-Tree Gap-Embedding Functions and Descent-Recursiv.pdf>) |
| 0719 | [有限模型极值函数的增长率](growth-rate-zh/有限模型极值函数的增长率.pdf) | [Growth of the Finite-Model Extremal Function](<growth-rate-en/0719 Growth of the Finite-Model Extremal Function.pdf>) |
| 0721 | [有限相邻Ramsey函数的上下界与增长率](growth-rate-zh/有限相邻Ramsey函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Finite Adjacent Ramsey Numbers](<growth-rate-en/0721 Exact Values and Fast-Growing Bounds for Finite Adjacent Ramsey Numbers.pdf>) |
| 0722 | [有限相邻比较函数的增长率](growth-rate-zh/有限相邻比较函数的增长率.pdf) | [Growth Rates of the Finite Adjacent Comparison Function](<growth-rate-en/0722 Growth Rates of the Finite Adjacent Comparison Function.pdf>) |
| 0723 | [有限着色证明函数的增长率](growth-rate-zh/有限着色证明函数的增长率.pdf) | [Growth of the Finite-Coloring Proof Function](<growth-rate-en/0723 Growth of the Finite-Coloring Proof Function.pdf>) |
| 0727 | [有限网规模函数的增长率](growth-rate-zh/有限网规模函数的增长率.pdf) | [Growth Rate of the Finite Net Size Function](<growth-rate-en/0727 Growth Rate of the Finite Net Size Function.pdf>) |
| 0728 | [有限词汉夫函数的增长率](growth-rate-zh/有限词汉夫函数的增长率.pdf) | [Growth Rates of Finite-Word Hanf Functions](<growth-rate-en/0728 Growth Rates of Finite-Word Hanf Functions.pdf>) |
| 0729 | [有限贝蒂函数的增长率](growth-rate-zh/有限贝蒂函数的增长率.pdf) | [Growth of the Finite Betti-Number Function](<growth-rate-en/0729 Growth of the Finite Betti-Number Function.pdf>) |
| 0730 | [有限跳跃极值函数的增长率](growth-rate-zh/有限跳跃极值函数的增长率.pdf) | [The Growth Rate of the Finite-Jump Extremal Function](<growth-rate-en/0730 The Growth Rate of the Finite-Jump Extremal Function.pdf>) |
| 0732 | [有限递减分配函数的上下界与增长率](growth-rate-zh/有限递减分配函数的上下界与增长率.pdf) | [Exact Values, Quantitative Bounds, and Proof-Theoretic Strength of the Finite Decreasing Assignment Function](<growth-rate-en/0732 Exact Values Quantitative Bounds and Proof-Theoretic Strength of the Finite Decreasing A.pdf>) |
| 0733 | [有限递增约减函数的上下界与增长率](growth-rate-zh/有限递增约减函数的上下界与增长率.pdf) | [Bounds and Fast-Growing Hierarchy Classification of the Revised Finite Increasing Reducer Function](<growth-rate-en/0733 Bounds and Fast-Growing Hierarchy Classification of the Revised Finite Increasing Reduce.pdf>) |
| 0734 | [有限重写函数的增长率](growth-rate-zh/有限重写函数的增长率.pdf) | [Growth Rates of the Finite Rewriting Function](<growth-rate-en/0734 terms prefix strings each char a node binary.pdf>) |
| 0737 | [末次鸣叫函数的增长率](growth-rate-zh/末次鸣叫函数的增长率.pdf) | [Growth of the Last-Beep Function](<growth-rate-en/0737 Growth of the Last-Beep Function.pdf>) |
| 0738 | [条件矩阵函数的增长率](growth-rate-zh/条件矩阵函数的增长率.pdf) | [The Growth Rate of the Conditional Matrix Function](<growth-rate-en/0738 The Growth Rate of the Conditional Matrix Function.pdf>) |
| 0739 | [极大低前驱函数的增长率](growth-rate-zh/极大低前驱函数的增长率.pdf) | [Growth Rate of the Maximal Low-Predecessor Function](<growth-rate-en/0739 Growth Rate of the Maximal Low-Predecessor Function.pdf>) |
| 0740 | [极大因子函数不是快速增长函数](growth-rate-zh/极大因子函数不是快速增长函数.pdf) | [Exact Values, Ramsey Reductions, and Fast-Growing Levels for Friedman's Maximal-Factor Functions](<growth-rate-en/0740 Exact Values Ramsey Reductions and Fast-Growing Levels for Friedman s Maximal-Factor Fun.pdf>) |
| 0741 | [极大游走函数的增长率](growth-rate-zh/极大游走函数的增长率.pdf) | [Growth of the Maximal Walk Function](<growth-rate-en/0741 Growth of the Maximal Walk Function.pdf>) |
| 0742 | [极小标识函数的增长率](growth-rate-zh/极小标识函数的增长率.pdf) | [Growth Rate of the Minimal-Marking Function](<growth-rate-en/0742 Growth Rate of the Minimal-Marking Function.pdf>) |
| 0743 | [极小标识范数函数的增长率](growth-rate-zh/极小标识范数函数的增长率.pdf) | [Growth of the Minimal-Marking Norm Function](<growth-rate-en/0743 Growth of the Minimal-Marking Norm Function.pdf>) |
| 0745 | [析取分支证明函数的增长率](growth-rate-zh/析取分支证明函数的增长率.pdf) | [Growth Rate of the Disjunctive Branch Proof Function](<growth-rate-en/0745 Growth Rate of the Disjunctive Branch Proof Function.pdf>) |
| 0746 | [析取择证明函数的增长率](growth-rate-zh/析取择证明函数的增长率.pdf) | [Growth Rates of the Disjunctive Proof-Selection Function](<growth-rate-en/0746 Growth Rates of the Disjunctive Proof-Selection Function.pdf>) |
| 0747 | [标记Kruscal树定理的上下界与增长率](growth-rate-zh/标记Kruscal树定理的上下界与增长率.pdf) | [The Exact Fast-Growing Level of the Kruskal Bad-Sequence Function with Finite Natural-Number Labels](<growth-rate-en/0747 The Exact Fast-Growing Level of the Kruskal Bad-Sequence Function with Finite Natural-Nu.pdf>) |
| 0748 | [标记孩子输出函数的增长率](growth-rate-zh/标记孩子输出函数的增长率.pdf) | [Growth Rate of the Marked-Child Output Function](<growth-rate-en/0748 Growth Rate of the Marked-Child Output Function.pdf>) |
| 0751 | [栈式双语言函数的增长率](growth-rate-zh/栈式双语言函数的增长率.pdf) | [Growth Rate of the Two Stack-Language Functions](<growth-rate-en/0751 Growth Rate of the Two Stack-Language Functions.pdf>) |
| 0753 | [树弱嵌入函数的上下界与增长率](growth-rate-zh/树弱嵌入函数的上下界与增长率.pdf) | [Weak Tree Embeddings — Exact Small Values and Fast-Growing Bounds](<growth-rate-en/0753 Weak Tree Embeddings Exact Small Values and Fast-Growing Bounds.pdf>) |
| 0754 | [树时序量化函数的增长率](growth-rate-zh/树时序量化函数的增长率.pdf) | [Growth Rate of the Tree Temporal Quantification Function](<growth-rate-en/0754 Growth Rate of the Tree Temporal Quantification Function.pdf>) |
| 0755 | [根式回归函数的增长率](growth-rate-zh/根式回归函数的增长率.pdf) | [Growth of the Root-Regressive Function](<growth-rate-en/0755 Growth of the Root-Regressive Function.pdf>) |
| 0756 | [根式回归数函数的增长率](growth-rate-zh/根式回归数函数的增长率.pdf) | [The Growth Rate of the Root-Bounded Regressive Ramsey Function](<growth-rate-en/0756 The Growth Rate of the Root-Bounded Regressive Ramsey Function.pdf>) |
| 0757 | [根式多项式不是快速增长函数](growth-rate-zh/根式多项式不是快速增长函数.pdf) | [Exact Evaluation, Fast-Growing Hierarchy, and Proof-Theoretic Analysis of the Radical Polynomial Behavior Function](<growth-rate-en/0757 Exact Evaluation Fast-Growing Hierarchy and Proof-Theoretic Analysis of the Radical Poly.pdf>) |
| 0758 | [格点染色径函数的增长率](growth-rate-zh/格点染色径函数的增长率.pdf) | [Growth Rates of the Lattice Coloring Radius Function](<growth-rate-en/0758 Growth Rates of the Lattice Coloring Radius Function.pdf>) |
| 0759 | [格点游走函数的上下界与增长率](growth-rate-zh/格点游走函数的上下界与增长率.pdf) | [Exact Initial Values and Ackermann-Level Asymptotic Growth of the Lattice Self-Avoiding Walk Function](<growth-rate-en/0759 Exact Initial Values and Ackermann-Level Asymptotic Growth of the Lattice Self-Avoiding .pdf>) |
| 0767 | [模态类型数函数的增长率](growth-rate-zh/模态类型数函数的增长率.pdf) | [Growth of the Modal Type-Count Function](<growth-rate-en/0767 Growth of the Modal Type-Count Function.pdf>) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0768–0951（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0768 | [模拟极值函数的增长率](growth-rate-zh/模拟极值函数的增长率.pdf) | [The Growth Rate of the Simulation Extremum Function](<growth-rate-en/0768 The Growth Rate of the Simulation Extremum Function.pdf>) |
| 0769 | [模板统一见证函数的增长率](growth-rate-zh/模板统一见证函数的增长率.pdf) | [Growth Rate of the Uniform Template Witness Function](<growth-rate-en/0769 Growth Rate of the Uniform Template Witness Function.pdf>) |
| 0770 | [次数反链长度函数的增长率](growth-rate-zh/次数反链长度函数的增长率.pdf) | [Growth Rates of the Degree-Bounded Antichain Length Function](<growth-rate-en/0770 Growth Rates of the Degree-Bounded Antichain Length Function.pdf>) |
| 0771 | [正切块函数的上下界与增长率](growth-rate-zh/正切块函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Friedman's Tangent Block Function](<growth-rate-en/0771 Exact Values and Fast-Growing Bounds for Friedman s Tangent Block Function.pdf>) |
| 0776 | [正多边形嵌入函数的上下界与增长率](growth-rate-zh/正多边形嵌入函数的上下界与增长率.pdf) | [Numerical Bounds and Fast-Growing Levels for Regular-Polygon Embedding Functions](<growth-rate-en/0776 Numerical Bounds and Fast-Growing Levels for Regular-Polygon Embedding Functions.pdf>) |
| 0779 | [正弦原理函数不是快速增长的函数](growth-rate-zh/正弦原理函数不是快速增长的函数.pdf) | [Quantitative Analysis of Friedman’s Sine Principle and the Riemann Zeta Function](<growth-rate-en/0779 Quantitative Analysis of Friedman s Sine Principle and the Riemann Zeta Function.pdf>) |
| 0781 | [正整解极值函数的增长率](growth-rate-zh/正整解极值函数的增长率.pdf) | [Growth Rate of the Positive-Integer Solution Extremum Functions](<growth-rate-en/0781 Growth Rate of the Positive-Integer Solution Extremum Functions.pdf>) |
| 0782 | [正规不等式组函数的增长率](growth-rate-zh/正规不等式组函数的增长率.pdf) | [Growth Rates of the Regular Inequality-System Function](<growth-rate-en/0782 Growth Rates of the Regular Inequality-System Function.pdf>) |
| 0784 | [正规归约步函数的增长率](growth-rate-zh/正规归约步函数的增长率.pdf) | [Growth Rate of the Normal-Reduction Step Function](<growth-rate-en/0784 Growth Rate of the Normal-Reduction Step Function.pdf>) |
| 0785 | [正词水螅函数的增长率](growth-rate-zh/正词水螅函数的增长率.pdf) | [Growth of the Positive-Word Hydra Function](<growth-rate-en/0785 Growth of the Positive-Word Hydra Function.pdf>) |
| 0786 | [正词蛇寿命函数的增长率](growth-rate-zh/正词蛇寿命函数的增长率.pdf) | [The Growth Rate of the Positive-Word Hydra Lifetime Function](<growth-rate-en/0786 The Growth Rate of the Positive-Word Hydra Lifetime Function.pdf>) |
| 0789 | [求值回升函数的增长率](growth-rate-zh/求值回升函数的增长率.pdf) | [Growth of the Evaluation Rebound Function](<growth-rate-en/0789 Growth of the Evaluation Rebound Function.pdf>) |
| 0791 | [沙堆半径函数的增长率](growth-rate-zh/沙堆半径函数的增长率.pdf) | [Growth of the Sandpile Radius Function](<growth-rate-en/0791 Growth of the Sandpile Radius Function.pdf>) |
| 0794 | [流水计数函数的增长率](growth-rate-zh/流水计数函数的增长率.pdf) | [Growth Rates of Waterfall Counting Functions](<growth-rate-en/0794 Growth Rates of Waterfall Counting Functions.pdf>) |
| 0795 | [消切峰值顶点函数的增长率](growth-rate-zh/消切峰值顶点函数的增长率.pdf) | [Growth Rate of the Cut-Elimination Peak Vertex Function](<growth-rate-en/0795 Growth Rate of the Cut-Elimination Peak Vertex Function.pdf>) |
| 0797 | [消零次数函数的增长率](growth-rate-zh/消零次数函数的增长率.pdf) | [Growth of the Zero-Elimination Degree Function](<growth-rate-en/0797 Growth of the Zero-Elimination Degree Function.pdf>) |
| 0799 | [混合归纳类函数的增长率](growth-rate-zh/混合归纳类函数的增长率.pdf) | [Growth Rate of the Mixed Induction Function Classes](<growth-rate-en/0799 Growth Rate of the Mixed Induction Function Classes.pdf>) |
| 0800 | [温和跨度界函数的增长率](growth-rate-zh/温和跨度界函数的增长率.pdf) | [Growth Rates of the Tame Span Bound Function](<growth-rate-en/0800 Growth Rates of the Tame Span Bound Function.pdf>) |
| 0801 | [点集反向匹配函数的增长率](growth-rate-zh/点集反向匹配函数的增长率.pdf) | [Growth Rate of the Reverse Point-Set Matching Function](<growth-rate-en/0801 Growth Rate of the Reverse Point-Set Matching Function.pdf>) |
| 0802 | [点集反配函数的增长率](growth-rate-zh/点集反配函数的增长率.pdf) | [Growth Rate of the Point-Set Minoring Function](<growth-rate-en/0802 Growth Rate of the Point-Set Minoring Function.pdf>) |
| 0803 | [点集向上匹配函数的增长率](growth-rate-zh/点集向上匹配函数的增长率.pdf) | [Growth of the Finite Point-Set Majoring Function](<growth-rate-en/0803 Growth of the Finite Point-Set Majoring Function.pdf>) |
| 0804 | [点集正配函数的增长率](growth-rate-zh/点集正配函数的增长率.pdf) | [Growth Rate of the Point-Set Majoring Function](<growth-rate-en/0804 Growth Rate of the Point-Set Majoring Function.pdf>) |
| 0805 | [热门公差函数的增长率](growth-rate-zh/热门公差函数的增长率.pdf) | [Growth Rate of the Popular Difference Function](<growth-rate-en/0805 Growth Rate of the Popular Difference Function.pdf>) |
| 0807 | [燃烧数f(4) f(5)的取值](<growth-rate-zh/燃烧数f%284%29 f%285%29的取值.pdf>) | [Estimates for the Burning Function at the Integers 4 and 5](<growth-rate-en/0807 Estimates for the Burning Function at the Integers 4 and 5.pdf>) |
| 0808 | [特定有限树函数上下界与增长率](growth-rate-zh/特定有限树函数上下界与增长率.pdf) | [Exact Counts, Knuth Up-Arrow Bounds, and the Fast-Growing Hierarchy for Friedman's Specific Finite Ordered Trees](<growth-rate-en/0808 Exact Counts Knuth Up-Arrow Bounds and the Fast-Growing Hierarchy for Friedman s Specifi.pdf>) |
| 0809 | [特征集阶函数的增长率](growth-rate-zh/特征集阶函数的增长率.pdf) | [Growth of the Characteristic-Set Order Function](<growth-rate-en/0809 Growth of the Characteristic-Set Order Function.pdf>) |
| 0810 | [特殊辫战斗函数的增长率](growth-rate-zh/特殊辫战斗函数的增长率.pdf) | [Growth Rate of the Special Braid Battle Function](<growth-rate-en/0810 Growth Rate of the Special Braid Battle Function.pdf>) |
| 0811 | [独立支撑函数的增长率](growth-rate-zh/独立支撑函数的增长率.pdf) | [Growth Rate of the Independent Support Function](<growth-rate-en/0811 Growth Rate of the Independent Support Function.pdf>) |
| 0813 | [球面延拓函数的增长率](growth-rate-zh/球面延拓函数的增长率.pdf) | [Growth Rate of the Sphere Extension Function](<growth-rate-en/0813 Growth Rate of the Sphere Extension Function.pdf>) |
| 0815 | [理想坏序函数的增长率](growth-rate-zh/理想坏序函数的增长率.pdf) | [Growth of the Ideal Bad-Sequence Function](<growth-rate-en/0815 Growth of the Ideal Bad-Sequence Function.pdf>) |
| 0816 | [理想扩张函数的增长率](growth-rate-zh/理想扩张函数的增长率.pdf) | [Growth Rate of the Ideal Expansion Function](<growth-rate-en/0816 Growth Rate of the Ideal Expansion Function.pdf>) |
| 0817 | [理解不动点函数的增长率](growth-rate-zh/理解不动点函数的增长率.pdf) | [Growth Rate of the Comprehension Fixed-Point Functions](<growth-rate-en/0817 Growth Rate of the Comprehension Fixed-Point Functions.pdf>) |
| 0833 | [相容序列函数的上下界与增长率](growth-rate-zh/相容序列函数的上下界与增长率.pdf) | [Parameter Envelopes for Friedman's Compatible Sequences](<growth-rate-en/0833 Parameter Envelopes for Friedman s Compatible Sequences.pdf>) |
| 0834 | [相对停机极值函数的增长率](growth-rate-zh/相对停机极值函数的增长率.pdf) | [Growth Rate of the Relative Halting Maximum](<growth-rate-en/0834 Growth Rate of the Relative Halting Maximum.pdf>) |
| 0839 | [相邻向量函数的增长率](growth-rate-zh/相邻向量函数的增长率.pdf) | [Growth of the Adjacent-Vector Function](<growth-rate-en/0839 Growth of the Adjacent-Vector Function.pdf>) |
| 0840 | [相邻着色阈值函数的增长率](growth-rate-zh/相邻着色阈值函数的增长率.pdf) | [Growth Rate of the Adjacent Coloring Threshold Function](<growth-rate-en/0840 Growth Rate of the Adjacent Coloring Threshold Function.pdf>) |
| 0841 | [相邻逻辑判函数的增长率](growth-rate-zh/相邻逻辑判函数的增长率.pdf) | [Growth Rate of the Adjacent-Logic Decision Function](<growth-rate-en/0841 Growth Rate of the Adjacent-Logic Decision Function.pdf>) |
| 0856 | [真正的燃烧函数](growth-rate-zh/真正的燃烧函数.pdf) | [The Exact Distance to the Next Fusible Number](<growth-rate-en/0856 The Exact Distance to the Next Fusible Number.pdf>) |
| 0857 | [着色慢证明函数的增长率](growth-rate-zh/着色慢证明函数的增长率.pdf) | [Growth of the Coloring Slow-Proof Functions](<growth-rate-en/0857 Growth of the Coloring Slow-Proof Functions.pdf>) |
| 0859 | [着色独立性函数的上下界与增长率](growth-rate-zh/着色独立性函数的上下界与增长率.pdf) | [Finite Values and Fast-Growing Levels of Friedman's Three Coloring Independence Threshold Functions](<growth-rate-en/0859 Finite Values and Fast-Growing Levels of Friedman s Three Coloring Independence Threshol.pdf>) |
| 0860 | [矩形铺砖面积函数的增长率](growth-rate-zh/矩形铺砖面积函数的增长率.pdf) | [Growth Rates of the Rectangular Tiling Area Function](<growth-rate-en/0860 cover the k by k corner with disjoint whole pieces in quadrant can go outside window.pdf>) |
| 0861 | [短博弈值数函数的增长率](growth-rate-zh/短博弈值数函数的增长率.pdf) | [Growth Rate of the Counting Function for Short Game Values](<growth-rate-en/0861 Growth Rate of the Counting Function for Short Game Values.pdf>) |
| 0862 | [短证停机输出函数的增长率](growth-rate-zh/短证停机输出函数的增长率.pdf) | [The Growth Rate of the Largest Output under Short Halting Proofs](<growth-rate-en/0862 The Growth Rate of the Largest Output under Short Halting Proofs.pdf>) |
| 0863 | [短证见证界函数的增长率](growth-rate-zh/短证见证界函数的增长率.pdf) | [Growth of the Short-Proof Witness-Bound Function](<growth-rate-en/0863 Growth of the Short-Proof Witness-Bound Function.pdf>) |
| 0865 | [破律词长函数的增长率](growth-rate-zh/破律词长函数的增长率.pdf) | [Growth of the Law-Breaking Word-Length Function](<growth-rate-en/0865 Growth of the Law-Breaking Word-Length Function.pdf>) |
| 0866 | [神话树的上下界和增长率](growth-rate-zh/神话树的上下界和增长率.pdf) | [Friedman’s Mythical Trees — Exact Values, Exponent-Tower Bounds, and the Fast-Growing Hierarchy](<growth-rate-en/0866 W 4 3 D 1 2 D-1 -2 symbolic only.pdf>) |
| 0868 | [禁升子列函数的增长率](growth-rate-zh/禁升子列函数的增长率.pdf) | [The Growth Rate of the Forbidden Increasing Subsequence Function](<growth-rate-en/0868 The Growth Rate of the Forbidden Increasing Subsequence Function.pdf>) |
| 0871 | [禁长增链函数的增长率](growth-rate-zh/禁长增链函数的增长率.pdf) | [Growth of the Function Forbidding Long Increasing Chains](<growth-rate-en/0871 Growth of the Function Forbidding Long Increasing Chains.pdf>) |
| 0872 | [秩覆盖半径函数的增长率](growth-rate-zh/秩覆盖半径函数的增长率.pdf) | [Growth Rates of the Rank-Cover Radius Function](<growth-rate-en/0872 Growth Rates of the Rank-Cover Radius Function.pdf>) |
| 0873 | [移位同值界函数的增长率](growth-rate-zh/移位同值界函数的增长率.pdf) | [Growth Rate of the Equal-Value Shift Bound](<growth-rate-en/0873 Growth Rate of the Equal-Value Shift Bound.pdf>) |
| 0874 | [移位图三染函数的增长率](growth-rate-zh/移位图三染函数的增长率.pdf) | [The Growth Rate of the Three-Colorability Threshold for Shift Graphs](<growth-rate-en/0874 The Growth Rate of the Three-Colorability Threshold for Shift Graphs.pdf>) |
| 0875 | [移位生成径函数的增长率](growth-rate-zh/移位生成径函数的增长率.pdf) | [Growth of the Shift Coding-Radius Function](<growth-rate-en/0875 Growth of the Shift Coding-Radius Function.pdf>) |
| 0876 | [移位素数深函数的增长率](growth-rate-zh/移位素数深函数的增长率.pdf) | [Growth Rate of the Shifted-Prime Factorization Depth Function](<growth-rate-en/0876 Growth Rate of the Shifted-Prime Factorization Depth Function.pdf>) |
| 0877 | [稀疏正则函数的增长率](growth-rate-zh/稀疏正则函数的增长率.pdf) | [Growth of the Sparse Regularity Function](<growth-rate-en/0877 Growth of the Sparse Regularity Function.pdf>) |
| 0878 | [稳定序函数的上下界与增长率](growth-rate-zh/稳定序函数的上下界与增长率.pdf) | [Idempotence Obstruction, Coordinate-Closure Revision, and Growth Rates of Stable Order Functions](<growth-rate-en/0878 Idempotence Obstruction Coordinate-Closure Revision and Growth Rates of Stable Order Fun.pdf>) |
| 0879 | [竞赛图反例函数的增长率](growth-rate-zh/竞赛图反例函数的增长率.pdf) | [Growth of the Tournament Counterexample Function](<growth-rate-en/0879 Growth of the Tournament Counterexample Function.pdf>) |
| 0880 | [端齐次性组合原理的上下界与增长率](growth-rate-zh/端齐次性组合原理的上下界与增长率.pdf) | [The End-Homogeneity Function — Finite Bounds and Ordinal Analysis](<growth-rate-en/0880 The End-Homogeneity Function Finite Bounds and Ordinal Analysis.pdf>) |
| 0881 | [符号内核函数的增长率](growth-rate-zh/符号内核函数的增长率.pdf) | [Growth of the Symbolic Kernel Function](<growth-rate-en/0881 Growth of the Symbolic Kernel Function.pdf>) |
| 0882 | [第三同调阶函数的增长率](growth-rate-zh/第三同调阶函数的增长率.pdf) | [Growth Rate of the Third Homology Order Function](<growth-rate-en/0882 Growth Rate of the Third Homology Order Function.pdf>) |
| 0884 | [等大正则块函数的增长率](growth-rate-zh/等大正则块函数的增长率.pdf) | [Growth Rates of the Equitable Regular Partition Function](<growth-rate-en/0884 Growth Rates of the Equitable Regular Partition Function.pdf>) |
| 0887 | [算术描述极值函数的增长率](growth-rate-zh/算术描述极值函数的增长率.pdf) | [Growth of the Arithmetic Description Extremum Functions](<growth-rate-en/0887 Growth of the Arithmetic Description Extremum Functions.pdf>) |
| 0889 | [算术正则度函数的增长率](growth-rate-zh/算术正则度函数的增长率.pdf) | [Growth of the Arithmetic Regularity Function](<growth-rate-en/0889 Growth of the Arithmetic Regularity Function.pdf>) |
| 0890 | [算术移除率函数的增长率](growth-rate-zh/算术移除率函数的增长率.pdf) | [Growth Rates of the Arithmetic Removal Rate Function](<growth-rate-en/0890 Growth Rates of the Arithmetic Removal Rate Function.pdf>) |
| 0892 | [类型项归约长记号](growth-rate-zh/类型项归约长记号.pdf) | [Notation for Reduction Lengths of Typed Terms](<growth-rate-en/0892 Notation for Reduction Lengths of Typed Terms.pdf>) |
| 0893 | [类型项换算函数的增长率](growth-rate-zh/类型项换算函数的增长率.pdf) | [Growth of the Typed-Term Conversion Function](<growth-rate-en/0893 Growth of the Typed-Term Conversion Function.pdf>) |
| 0895 | [系数下降长度函数的增长率](growth-rate-zh/系数下降长度函数的增长率.pdf) | [Growth of the Coefficient-Controlled Descent Length Function](<growth-rate-en/0895 Growth of the Coefficient-Controlled Descent Length Function.pdf>) |
| 0896 | [系数受限下降函数的增长率](growth-rate-zh/系数受限下降函数的增长率.pdf) | [Growth of the Coefficient-Bounded Descent Function](<growth-rate-en/0896 1 Problem Definition and Main Results.pdf>) |
| 0897 | [系统可定义类函数的增长率](growth-rate-zh/系统可定义类函数的增长率.pdf) | [Growth of the Function Classes Definable in Gödel's System](<growth-rate-en/0897 Growth of the Function Classes Definable in G del s System.pdf>) |
| 0898 | [系统归约长度函数的增长率](growth-rate-zh/系统归约长度函数的增长率.pdf) | [The Growth Rate of the Reduction-Length Function for System T](<growth-rate-en/0898 The Growth Rate of the Reduction-Length Function for System T.pdf>) |
| 0899 | [系统数值最大函数的增长率](growth-rate-zh/系统数值最大函数的增长率.pdf) | [Growth of the System Value-Maximum Function](<growth-rate-en/0899 Growth of the System Value-Maximum Function.pdf>) |
| 0900 | [素剖分极距函数的增长率](growth-rate-zh/素剖分极距函数的增长率.pdf) | [The Growth of the Extremal Distance Function for Prime Triangulations](<growth-rate-en/0900 The Growth of the Extremal Distance Function for Prime Triangulations.pdf>) |
| 0901 | [素因子下降函数的增长率](growth-rate-zh/素因子下降函数的增长率.pdf) | [Growth of the Prime-Factor Descent Function](<growth-rate-en/0901 Growth of the Prime-Factor Descent Function.pdf>) |
| 0902 | [素因子深度函数的增长率](growth-rate-zh/素因子深度函数的增长率.pdf) | [Growth of the Prime Factorization Depth Function](<growth-rate-en/0902 1 Definitions and Exact Values for All Parameters.pdf>) |
| 0903 | [素数同余链函数的增长率](growth-rate-zh/素数同余链函数的增长率.pdf) | [Growth of the Prime Congruence Chain Function](<growth-rate-en/0903 Growth of the Prime Congruence Chain Function.pdf>) |
| 0905 | [素积下降链函数的增长率](growth-rate-zh/素积下降链函数的增长率.pdf) | [Growth of the Prime-Product Descent Function](<growth-rate-en/0905 Growth of the Prime-Product Descent Function.pdf>) |
| 0907 | [纠缠维数函数的增长率](growth-rate-zh/纠缠维数函数的增长率.pdf) | [Growth of the Entanglement Dimension Function](<growth-rate-en/0907 Growth of the Entanglement Dimension Function.pdf>) |
| 0908 | [红宝石整数函数的增长率](growth-rate-zh/红宝石整数函数的增长率.pdf) | [Growth of the Ruby Integer Output Function](<growth-rate-en/0908 1 The Original Problem and Specification of the Model.pdf>) |
| 0912 | [纯函数演算函数的增长率](growth-rate-zh/纯函数演算函数的增长率.pdf) | [The Growth of Extremal Functions for Pure Functional Programs](<growth-rate-en/0912 The Growth of Extremal Functions for Pure Functional Programs.pdf>) |
| 0914 | [纸带头反向函数的增长率](growth-rate-zh/纸带头反向函数的增长率.pdf) | [Growth of the Tape-Head Reversal Function](<growth-rate-en/0914 1 Definitions and Main Results.pdf>) |
| 0915 | [纸带清空函数的增长率](growth-rate-zh/纸带清空函数的增长率.pdf) | [Growth of the Blanking Beaver Function](<growth-rate-en/0915 Growth of the Blanking Beaver Function.pdf>) |
| 0916 | [线性性质函数的上下界与增长率](growth-rate-zh/线性性质函数的上下界与增长率.pdf) | [The Growth Rate of the Linear-Property Function Lin(n)](<growth-rate-en/0916 The Growth Rate of the Linear-Property Function operatorname Lin n.pdf>) |
| 0917 | [线性配置反例函数的增长率](growth-rate-zh/线性配置反例函数的增长率.pdf) | [Growth of the Linear-Configuration Counterexample Function](<growth-rate-en/0917 Growth of the Linear-Configuration Counterexample Function.pdf>) |
| 0918 | [线段嵌入函数的上下界与增长率](growth-rate-zh/线段嵌入函数的上下界与增长率.pdf) | [Finite Values of the Line-Segment Embedding Function LF and Its Fast-Growing Hierarchy Analysis](<growth-rate-en/0918 Finite Values of the Line-Segment Embedding Function LF and Its Fast-Growing Hierarchy A.pdf>) |
| 0920 | [组合子正规形函数的增长率](growth-rate-zh/组合子正规形函数的增长率.pdf) | [Growth of the Combinator Normal-Form Function](<growth-rate-en/0920 1 Exact Definition of the Problem.pdf>) |
| 0921 | [组合直线数函数的增长率](growth-rate-zh/组合直线数函数的增长率.pdf) | [Growth of the Hales–Jewett Number Function](<growth-rate-en/0921 Growth of the Hales Jewett Number Function.pdf>) |
| 0922 | [组合良基性原理的上下界与增长率](growth-rate-zh/组合良基性原理的上下界与增长率.pdf) | [Quantitative Analysis of the Combinatorial Well-Foundedness Principle](<growth-rate-en/0922 Quantitative Analysis of the Combinatorial Well-Foundedness Principle.pdf>) |
| 0923 | [终止代入编码函数的增长率](growth-rate-zh/终止代入编码函数的增长率.pdf) | [Growth of the Terminal Substitution Code Function](<growth-rate-en/0923 Growth of the Terminal Substitution Code Function.pdf>) |
| 0924 | [经典停机步函数的增长率](growth-rate-zh/经典停机步函数的增长率.pdf) | [The Growth of the Classical Busy Beaver Running-Time Function](<growth-rate-en/0924 The Growth of the Classical Busy Beaver Running-Time Function.pdf>) |
| 0926 | [编码字母函数的增长率](growth-rate-zh/编码字母函数的增长率.pdf) | [Growth of the Network-Coding Alphabet-Size Function](<growth-rate-en/0926 1 The Object of Study and Main Results.pdf>) |
| 0931 | [群填充空间函数的增长率](growth-rate-zh/群填充空间函数的增长率.pdf) | [Growth of the Group Filling Space Function](<growth-rate-en/0931 Growth of the Group Filling Space Function.pdf>) |
| 0932 | [翻转函数的上下界与增长率](growth-rate-zh/翻转函数的上下界与增长率.pdf) | [The Flipping Function — Exact Initial Values, Ordinal Bounds, and Fast Growth at Level ε₀](<growth-rate-en/0932 1 Problem Conventions and Main Results.pdf>) |
| 0933 | [能量群阶函数的增长率](growth-rate-zh/能量群阶函数的增长率.pdf) | [Growth of the Additive-Energy Group-Order Function](<growth-rate-en/0933 Growth of the Additive-Energy Group-Order Function.pdf>) |
| 0934 | [脚本大整数函数的增长率](growth-rate-zh/脚本大整数函数的增长率.pdf) | [The Growth Rate of the Script Big-Integer Function](<growth-rate-en/0934 The Growth Rate of the Script Big-Integer Function.pdf>) |
| 0938 | [自定界程序函数的增长率](growth-rate-zh/自定界程序函数的增长率.pdf) | [Growth of the Self-Delimiting Program Function](<growth-rate-en/0938 1 Problem Definition and Main Results.pdf>) |
| 0942 | [自然数集有限分布函数的上下界与增长率](growth-rate-zh/自然数集有限分布函数的上下界与增长率.pdf) | [Friedman's Finite Distribution Functions on Sets of Natural Numbers](<growth-rate-en/0942 Friedman s Finite Distribution Functions on Sets of Natural Numbers.pdf>) |
| 0945 | [良基组合子函数的增长率](growth-rate-zh/良基组合子函数的增长率.pdf) | [Growth of the Well-Founded Combinator Function](<growth-rate-en/0945 Growth of the Well-Founded Combinator Function.pdf>) |
| 0946 | [良拟序组合类的上下界与增长率](growth-rate-zh/良拟序组合类的上下界与增长率.pdf) | [Controlled Bad Sequences in Well-Quasi-Ordered Combinatorial Classes and the Fast-Growing Hierarchy](<growth-rate-en/0946 Controlled Bad Sequences in Well-Quasi-Ordered Combinatorial Classes and the Fast-Growin.pdf>) |
| 0947 | [范数后继计数函数的增长率](growth-rate-zh/范数后继计数函数的增长率.pdf) | [Growth of the Norm Successor-Counting Function](<growth-rate-en/0947 Growth of the Norm Successor-Counting Function.pdf>) |
| 0948 | [葛立恒问题下界](growth-rate-zh/葛立恒问题下界.pdf) | [A Nine-Level Exponential-Tower Upper Bound for Graham's Hypercube Problem](<growth-rate-en/0948 A Nine-Level Exponential-Tower Upper Bound for Graham s Hypercube Problem.pdf>) |
| 0951 | [蛇群填充面积函数的增长率](growth-rate-zh/蛇群填充面积函数的增长率.pdf) | [Growth of the Hydra Group Filling-Area Function](<growth-rate-en/0951 Growth of the Hydra Group Filling-Area Function.pdf>) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0952–1162（99 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0952 | [蛇群子群畸变函数的增长率](growth-rate-zh/蛇群子群畸变函数的增长率.pdf) | [The Growth Rate of Subgroup Distortion in Hydra Groups](<growth-rate-en/0952 The Growth Rate of Subgroup Distortion in Hydra Groups.pdf>) |
| 0953 | [蟒蛇大整数函数的增长率](growth-rate-zh/蟒蛇大整数函数的增长率.pdf) | [Growth of the Python Large-Integer Function](<growth-rate-en/0953 Growth of the Python Large-Integer Function.pdf>) |
| 0954 | [衔尾蛇换底记号](growth-rate-zh/衔尾蛇换底记号.pdf) | [Ouroboros Base-Change Notation](<growth-rate-en/0954 Ouroboros Base-Change Notation.pdf>) |
| 0956 | [装置延迟极值函数的增长率](growth-rate-zh/装置延迟极值函数的增长率.pdf) | [Growth of the Device-Delay Extremal Function](<growth-rate-en/0956 1 The Problem and the Limits of Each Model.pdf>) |
| 0957 | [规范着色阈值函数的增长率](growth-rate-zh/规范着色阈值函数的增长率.pdf) | [Growth of the Canonical Coloring Threshold Function](<growth-rate-en/0957 Growth of the Canonical Coloring Threshold Function.pdf>) |
| 0958 | [规范稠密函数的上下界与增长率](growth-rate-zh/规范稠密函数的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and ε₀-Level Growth of the Canonical Density Function CD(n,a)](<growth-rate-en/0958 Exact Values Explicit Bounds and varepsilon 0 -Level Growth of the Canonical Density Fun.pdf>) |
| 0959 | [角零乘积长度函数的增长率](growth-rate-zh/角零乘积长度函数的增长率.pdf) | [Growth of the Zero-in-the-Corner Product Length Function](<growth-rate-en/0959 Growth of the Zero-in-the-Corner Product Length Function.pdf>) |
| 0961 | [计数脚本计时函数的增长率](growth-rate-zh/计数脚本计时函数的增长率.pdf) | [Growth of the CounterScript Timing Function](<growth-rate-en/0961 Growth of the CounterScript Timing Function.pdf>) |
| 0965 | [访格空间函数的增长率](growth-rate-zh/访格空间函数的增长率.pdf) | [Growth of the Visited-Cell Space Function](<growth-rate-en/0965 Growth of the Visited-Cell Space Function.pdf>) |
| 0966 | [证明加速界函数的增长率](growth-rate-zh/证明加速界函数的增长率.pdf) | [The Growth of the Proof-Speedup Bound Function](<growth-rate-en/0966 The Growth of the Proof-Speedup Bound Function.pdf>) |
| 0969 | [词列嵌入长函数的增长率](growth-rate-zh/词列嵌入长函数的增长率.pdf) | [Growth of the Word-List Embedding Length Function](<growth-rate-en/0969 Growth of the Word-List Embedding Length Function.pdf>) |
| 0970 | [词列顺序嵌入函数的增长率](growth-rate-zh/词列顺序嵌入函数的增长率.pdf) | [The Growth Rate of the Ordered Word-List Embedding Function](<growth-rate-en/0970 The Growth Rate of the Ordered Word-List Embedding Function.pdf>) |
| 0971 | [词族单射匹配函数的增长率](growth-rate-zh/词族单射匹配函数的增长率.pdf) | [Growth of the Injective Word-Family Matching Function](<growth-rate-en/0971 Growth of the Injective Word-Family Matching Function.pdf>) |
| 0972 | [词球嵌商函数的增长率](growth-rate-zh/词球嵌商函数的增长率.pdf) | [The Growth of the Finite-Quotient Word-Ball Embedding Function](<growth-rate-en/0972 The Growth of the Finite-Quotient Word-Ball Embedding Function.pdf>) |
| 0973 | [词长峰值函数的增长率](growth-rate-zh/词长峰值函数的增长率.pdf) | [Growth of the Word-Length Peak Function](<growth-rate-en/0973 Growth of the Word-Length Peak Function.pdf>) |
| 0974 | [词集嵌入长函数的增长率](growth-rate-zh/词集嵌入长函数的增长率.pdf) | [Growth of the Word-Set Embedding Length Function](<growth-rate-en/0974 2 11 10 10 10.pdf>) |
| 0975 | [诱导图移除函数的增长率](growth-rate-zh/诱导图移除函数的增长率.pdf) | [Growth Rate of the Induced Graph Removal Function](<growth-rate-en/0975 Growth Rate of the Induced Graph Removal Function.pdf>) |
| 0976 | [谱隙倒数函数的增长率](growth-rate-zh/谱隙倒数函数的增长率.pdf) | [The Growth Rate of the Reciprocal Spectral-Gap Function](<growth-rate-en/0976 The Growth Rate of the Reciprocal Spectral-Gap Function.pdf>) |
| 0977 | [象限纤维计数函数的增长率](growth-rate-zh/象限纤维计数函数的增长率.pdf) | [Growth of the Orthant Fiber Counting Function](<growth-rate-en/0977 Growth of the Orthant Fiber Counting Function.pdf>) |
| 0978 | [贪心团序列函数的上下界与增长率](growth-rate-zh/贪心团序列函数的上下界与增长率.pdf) | [Degeneration, Repair, and SRP/HUGE-Level Growth for Greedy Clique Sequences](<growth-rate-en/0978 Degeneration Repair and SRP HUGE-Level Growth for Greedy Clique Sequences.pdf>) |
| 0979 | [贪心构造函数的上下界与增长率](growth-rate-zh/贪心构造函数的上下界与增长率.pdf) | [Friedman's Greedy Construction Functions](<growth-rate-en/0979 Friedman s Greedy Construction Functions.pdf>) |
| 0988 | [超图正则函数的增长率](growth-rate-zh/超图正则函数的增长率.pdf) | [The Growth Rate of the Hypergraph Regularity Function](<growth-rate-en/0988 The Growth Rate of the Hypergraph Regularity Function.pdf>) |
| 0994 | [超收敛性函数的上下界与增长率](growth-rate-zh/超收敛性函数的上下界与增长率.pdf) | [Finite Values and the Fast-Growing Hierarchy of Ultra-Convergence Functions](<growth-rate-en/0994 Finite Values and the Fast-Growing Hierarchy of Ultra-Convergence Functions.pdf>) |
| 0999 | [超算术极值函数的增长率](growth-rate-zh/超算术极值函数的增长率.pdf) | [Growth Rate of a Hyperarithmetical Extremal Function](<growth-rate-en/0999 Growth Rate of a Hyperarithmetical Extremal Function.pdf>) |
| 1002 | [超限归纳类函数的增长率](growth-rate-zh/超限归纳类函数的增长率.pdf) | [The Growth Rate of Functions from Transfinite-Induction Rules](<growth-rate-en/1002 The Growth Rate of Functions from Transfinite-Induction Rules.pdf>) |
| 1003 | [超限机器极值函数的增长率](growth-rate-zh/超限机器极值函数的增长率.pdf) | [Growth of the Transfinite Machine Extremum Function](<growth-rate-en/1003 Growth of the Transfinite Machine Extremum Function.pdf>) |
| 1007 | [跨底好对函数的增长率](growth-rate-zh/跨底好对函数的增长率.pdf) | [Growth of the Cross-Base Good-Pair Function](<growth-rate-en/1007 Growth of the Cross-Base Good-Pair Function.pdf>) |
| 1009 | [路径序归约函数的增长率](growth-rate-zh/路径序归约函数的增长率.pdf) | [Growth of the Path-Ordering Reduction Function](<growth-rate-en/1009 Growth of the Path-Ordering Reduction Function.pdf>) |
| 1014 | [辫子词长度的上下界与增长率](growth-rate-zh/辫子词长度的上下界与增长率.pdf) | [Exact Evaluation and the Fast-Growing Hierarchy for the Braid Word-Length Function](<growth-rate-en/1014 Exact Evaluation and the Fast-Growing Hierarchy for the Braid Word-Length Function.pdf>) |
| 1015 | [辫群变换序列的上下界与增长率](growth-rate-zh/辫群变换序列的上下界与增长率.pdf) | [Exact Values, Ordinal Descent, and the Fast-Growing Hierarchy for Braid Transformation Sequences](<growth-rate-en/1015 Exact Values Ordinal Descent and the Fast-Growing Hierarchy for Braid Transformation Seq.pdf>) |
| 1016 | [辫群复杂度的上下界与增长率](growth-rate-zh/辫群复杂度的上下界与增长率.pdf) | [Exact Evaluation and the Fast-Growing Hierarchy of the Braid Garside Complexity Function](<growth-rate-en/1016 Exact Evaluation and the Fast-Growing Hierarchy of the Braid Garside Complexity Function.pdf>) |
| 1017 | [边数拉姆齐函数的增长率](growth-rate-zh/边数拉姆齐函数的增长率.pdf) | [Growth Rate of the Edge-Count Ramsey Function](<growth-rate-en/1017 Growth Rate of the Edge-Count Ramsey Function.pdf>) |
| 1018 | [边界连续模函数的增长率](growth-rate-zh/边界连续模函数的增长率.pdf) | [Growth of the Boundary Modulus Function](<growth-rate-en/1018 Growth of the Boundary Modulus Function.pdf>) |
| 1019 | [连分指稳函数的增长率](growth-rate-zh/连分指稳函数的增长率.pdf) | [Growth of the Continued-Fraction Exponent Stabilization Function](<growth-rate-en/1019 Growth of the Continued-Fraction Exponent Stabilization Function.pdf>) |
| 1021 | [连续段控词函数的增长率](growth-rate-zh/连续段控词函数的增长率.pdf) | [Growth of the Run-Controlled Word Function](<growth-rate-en/1021 Growth of the Run-Controlled Word Function.pdf>) |
| 1022 | [连续深分解函数的增长率](growth-rate-zh/连续深分解函数的增长率.pdf) | [Growth of the Consecutive Deep-Factorization Function](<growth-rate-en/1022 General fixed-U search r 2 m Returns proof counts.pdf>) |
| 1023 | [迫敛goodstein函数的上下界与增长率](growth-rate-zh/迫敛goodstein函数的上下界与增长率.pdf) | [Exact Small Values of the Sandwiched Goodstein Function and Its Γ₀-Level Growth](<growth-rate-en/1023 Exact Small Values of the Sandwiched Goodstein Function and Its Gamma 0 -Level Growth.pdf>) |
| 1024 | [迭代Paris-Harrington函数的上下界与增长率](growth-rate-zh/迭代Paris-Harrington函数的上下界与增长率.pdf) | [Asymptotic Bounds and the Fast-Growing Hierarchy of Iterated Paris–Harrington Functions](<growth-rate-en/1024 Asymptotic Bounds and the Fast-Growing Hierarchy of Iterated Paris Harrington Functions.pdf>) |
| 1025 | [迭代下集宽函数的增长率](growth-rate-zh/迭代下集宽函数的增长率.pdf) | [Growth of the Iterated Downset Width Function](<growth-rate-en/1025 Growth of the Iterated Downset Width Function.pdf>) |
| 1026 | [迭代不动点函数的增长率](growth-rate-zh/迭代不动点函数的增长率.pdf) | [The Growth Rate of Functions from Iterated Fixed-Point Theories](<growth-rate-en/1026 The Growth Rate of Functions from Iterated Fixed-Point Theories.pdf>) |
| 1027 | [迭代序列标签树的上下界与增长率](growth-rate-zh/迭代序列标签树的上下界与增长率.pdf) | [Numerical Bounds and Ordinal Growth of the Iterated Sequence-Labeled Tree Function](<growth-rate-en/1027 Numerical Bounds and Ordinal Growth of the Iterated Sequence-Labeled Tree Function.pdf>) |
| 1028 | [迭代换底数列记号](growth-rate-zh/迭代换底数列记号.pdf) | [Ordinal Notation by Iterated Base Change](<growth-rate-en/1028 Ordinal Notation by Iterated Base Change.pdf>) |
| 1029 | [迭代有限序列的上下界与增长率](growth-rate-zh/迭代有限序列的上下界与增长率.pdf) | [Numerical Bounds and Γ₀ Growth for Iterated Finite-Sequence WPS](<growth-rate-en/1029 Numerical Bounds and Gamma 0 Growth for Iterated Finite-Sequence WPS.pdf>) |
| 1030 | [迭代树函数的上下界与增长率](growth-rate-zh/迭代树函数的上下界与增长率.pdf) | [Exact Small Values and Fast-Growing Hierarchy Estimates for the Iterated-Tree Slow-WQO Function](<growth-rate-en/1030 Exact Small Values and Fast-Growing Hierarchy Estimates for the Iterated-Tree Slow-WQO F.pdf>) |
| 1032 | [迭代群共轭函数的增长率](growth-rate-zh/迭代群共轭函数的增长率.pdf) | [Growth of the Conjugator Length Function for Iterated Groups](<growth-rate-en/1032 Growth of the Conjugator Length Function for Iterated Groups.pdf>) |
| 1034 | [逆哈代临界线问题](growth-rate-zh/逆哈代临界线问题.pdf) | [The Inverse Hardy Threshold Problem](<growth-rate-en/1034 The Inverse Hardy Threshold Problem.pdf>) |
| 1036 | [逐坐标增量函数的增长率](growth-rate-zh/逐坐标增量函数的增长率.pdf) | [Growth Rate of the Coordinatewise Increment Function](<growth-rate-en/1036 Growth Rate of the Coordinatewise Increment Function.pdf>) |
| 1037 | [逐层最短消切函数的增长率](growth-rate-zh/逐层最短消切函数的增长率.pdf) | [Growth of the Shortest Level-by-Level Cut-Elimination Function](<growth-rate-en/1037 Growth of the Shortest Level-by-Level Cut-Elimination Function.pdf>) |
| 1044 | [递归树坏序列的上下界与增长率](growth-rate-zh/递归树坏序列的上下界与增长率.pdf) | [Linear Control and Fast-Growing Bounds for Bad Sequences of Recursive Trees](<growth-rate-en/1044 Linear Control and Fast-Growing Bounds for Bad Sequences of Recursive Trees.pdf>) |
| 1045 | [递归树检测函数的增长率](growth-rate-zh/递归树检测函数的增长率.pdf) | [Growth of the Recursive-Tree Detection Function](<growth-rate-en/1045 Growth of the Recursive-Tree Detection Function.pdf>) |
| 1046 | [递归表语言函数的增长率](growth-rate-zh/递归表语言函数的增长率.pdf) | [Growth of the Recursive List-Language Function](<growth-rate-en/1046 Growth of the Recursive List-Language Function.pdf>) |
| 1049 | [逻辑深度降幅函数的增长率](growth-rate-zh/逻辑深度降幅函数的增长率.pdf) | [Growth of the Logical-Depth Drop Function](<growth-rate-en/1049 Growth of the Logical-Depth Drop Function.pdf>) |
| 1050 | [逻辑首解函数的增长率](growth-rate-zh/逻辑首解函数的增长率.pdf) | [The Growth Rate of the Logic-Program First-Answer Function](<growth-rate-en/1050 The Growth Rate of the Logic-Program First-Answer Function.pdf>) |
| 1051 | [遗传有限集函数的增长率](growth-rate-zh/遗传有限集函数的增长率.pdf) | [Growth of the Hereditarily Finite Set Counting Functions](<growth-rate-en/1051 Growth of the Hereditarily Finite Set Counting Functions.pdf>) |
| 1052 | [遗传超图分函数的增长率](growth-rate-zh/遗传超图分函数的增长率.pdf) | [Growth of the Partition Function for Hereditary Hypergraph Classes](<growth-rate-en/1052 1 Objects conventions and quantifiers.pdf>) |
| 1054 | [避模自动机函数的增长率](growth-rate-zh/避模自动机函数的增长率.pdf) | [Growth of the Pattern-Avoidance Automaton Function](<growth-rate-en/1054 Growth of the Pattern-Avoidance Automaton Function.pdf>) |
| 1056 | [重叠同色率函数的增长率](growth-rate-zh/重叠同色率函数的增长率.pdf) | [The Growth Rate of the Overlapping-Window Color-Collision Function](<growth-rate-en/1056 The Growth Rate of the Overlapping-Window Color-Collision Function.pdf>) |
| 1057 | [重置终读函数的增长率](growth-rate-zh/重置终读函数的增长率.pdf) | [Growth of the Reset Final-Readout Function](<growth-rate-en/1057 Growth of the Reset Final-Readout Function.pdf>) |
| 1058 | [重置网步数函数的增长率](growth-rate-zh/重置网步数函数的增长率.pdf) | [Growth of the Reset-Net Step-Count Function](<growth-rate-en/1058 1 Exact definition of the problem and encoding.pdf>) |
| 1060 | [重集单配函数的增长率](growth-rate-zh/重集单配函数的增长率.pdf) | [Growth of the Multiset Injective Matching Function](<growth-rate-en/1060 Growth of the Multiset Injective Matching Function.pdf>) |
| 1063 | [量子三色函数的增长率](growth-rate-zh/量子三色函数的增长率.pdf) | [Growth of the Quantum Three-Coloring Function](<growth-rate-en/1063 Growth of the Quantum Three-Coloring Function.pdf>) |
| 1064 | [间隙子序列函数的上下界与增长率](growth-rate-zh/间隙子序列函数的上下界与增长率.pdf) | [Explicit Bounds and Fast Growth at Epsilon Zero for the Gap-Subsequence Function](<growth-rate-en/1064 1 Problem conventions and main results.pdf>) |
| 1065 | [间隙条件变体的上下界与增长率](growth-rate-zh/间隙条件变体的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and Fast-Growing Levels of Large-Number Functions from Gap-Condition Variants](<growth-rate-en/1065 Exact Values Explicit Bounds and Fast-Growing Levels of Large-Number Functions from Gap-.pdf>) |
| 1068 | [限元丢番图函数的增长率](growth-rate-zh/限元丢番图函数的增长率.pdf) | [Growth of Bounded-Unknown Diophantine Functions](<growth-rate-en/1068 Growth of Bounded-Unknown Diophantine Functions.pdf>) |
| 1069 | [限定指令数函数的增长率](growth-rate-zh/限定指令数函数的增长率.pdf) | [Growth of the Instruction-Limited Busy Beaver Function](<growth-rate-en/1069 1566 68892473171147257997497665389343.pdf>) |
| 1070 | [限次丢番图函数的增长率](growth-rate-zh/限次丢番图函数的增长率.pdf) | [Growth of the Degree-Bounded Diophantine Function](<growth-rate-en/1070 1 Definitions summary of results and initial values.pdf>) |
| 1071 | [限深图下降函数的增长率](growth-rate-zh/限深图下降函数的增长率.pdf) | [Growth of the Bounded-Depth Graph Descent Function](<growth-rate-en/1071 Growth of the Bounded-Depth Graph Descent Function.pdf>) |
| 1073 | [限色紧路径函数的增长率](growth-rate-zh/限色紧路径函数的增长率.pdf) | [Growth of the Color-Limited Tight Path Function](<growth-rate-en/1073 Growth of the Color-Limited Tight Path Function.pdf>) |
| 1074 | [限路图下降函数的增长率](growth-rate-zh/限路图下降函数的增长率.pdf) | [The Growth Rate of the Bounded-Path Graph Descent Function](<growth-rate-en/1074 The Growth Rate of the Bounded-Path Graph Descent Function.pdf>) |
| 1075 | [限高嵌树函数的增长率](growth-rate-zh/限高嵌树函数的增长率.pdf) | [Growth of the Height-Bounded Tree Embedding Function](<growth-rate-en/1075 Growth of the Height-Bounded Tree Embedding Function.pdf>) |
| 1077 | [集合描述极值函数的增长率](growth-rate-zh/集合描述极值函数的增长率.pdf) | [Growth of the Set-Description Extremal Function](<growth-rate-en/1077 Growth of the Set-Description Extremal Function.pdf>) |
| 1079 | [非共轭商函数的增长率](growth-rate-zh/非共轭商函数的增长率.pdf) | [Growth of the Nonconjugacy Quotient Function](<growth-rate-en/1079 Growth of the Nonconjugacy Quotient Function.pdf>) |
| 1080 | [非对角超图函数的增长率](growth-rate-zh/非对角超图函数的增长率.pdf) | [Growth of the Off-Diagonal Hypergraph Ramsey Function](<growth-rate-en/1080 Growth of the Off-Diagonal Hypergraph Ramsey Function.pdf>) |
| 1081 | [非确定性算法的上下界与增长率](growth-rate-zh/非确定性算法的上下界与增长率.pdf) | [Exact Values, Combinatorial Bounds and Proof-Theoretic Growth of Friedman’s Nondeterministic Algorithm Function](<growth-rate-en/1081 Exact Values Combinatorial Bounds and Proof-Theoretic Growth of Friedman s Nondeterminis.pdf>) |
| 1085 | [非递归计数函数1的上下界与增长率](growth-rate-zh/非递归计数函数1的上下界与增长率.pdf) | [Asymptotic Growth and Turing Degree of Friedman’s Nonrecursive Counting Function](<growth-rate-en/1085 Asymptotic Growth and Turing Degree of Friedman s Nonrecursive Counting Function.pdf>) |
| 1086 | [非递归计数函数2的上下界与增长率](growth-rate-zh/非递归计数函数2的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Classification of Friedman's Impossible Counting Functions](<growth-rate-en/1086 Asymptotic Bounds and Fast-Growing Classification of Friedman s Impossible Counting Func.pdf>) |
| 1088 | [项回升点函数的增长率](growth-rate-zh/项回升点函数的增长率.pdf) | [Growth of the Term Rebound-Point Function](<growth-rate-en/1088 1 Definitions conventions and summary of results.pdf>) |
| 1089 | [项归约极值函数的增长率](growth-rate-zh/项归约极值函数的增长率.pdf) | [Growth of the Term-Reduction Extremal Functions](<growth-rate-en/1089 Growth of the Term-Reduction Extremal Functions.pdf>) |
| 1090 | [项归约高函数的增长率](growth-rate-zh/项归约高函数的增长率.pdf) | [Growth of the Term Reduction Height Function](<growth-rate-en/1090 1 Problem rules and size measure.pdf>) |
| 1091 | [项的消去函数的增长率](growth-rate-zh/项的消去函数的增长率.pdf) | [Growth of the Term-Elimination Function](<growth-rate-en/1091 Growth of the Term-Elimination Function.pdf>) |
| 1092 | [项重写函数的上下界与增长率](growth-rate-zh/项重写函数的上下界与增长率.pdf) | [Exact Small Values and Small-Veblen Growth of a Diagonal Lexicographic Path Rewriting Function](<growth-rate-en/1092 Exact Small Values and Small-Veblen Growth of a Diagonal Lexicographic Path Rewriting Fu.pdf>) |
| 1093 | [预算字典下降函数的增长率](growth-rate-zh/预算字典下降函数的增长率.pdf) | [Growth Rate of the Budgeted Lexicographic Descent Function](<growth-rate-en/1093 Growth Rate of the Budgeted Lexicographic Descent Function.pdf>) |
| 1094 | [预言机演算函数的增长率](growth-rate-zh/预言机演算函数的增长率.pdf) | [Growth of the Oracle Calculus Function](<growth-rate-en/1094 1 Restatement and precise definitions.pdf>) |
| 1095 | [马蹄熵稳函数的增长率](growth-rate-zh/马蹄熵稳函数的增长率.pdf) | [Growth of the Horseshoe Entropy Stabilization Function](<growth-rate-en/1095 Growth of the Horseshoe Entropy Stabilization Function.pdf>) |
| 1096 | [马蹄观察时函数的增长率](growth-rate-zh/马蹄观察时函数的增长率.pdf) | [Growth of the Horseshoe Observation-Time Function](<growth-rate-en/1096 1 Definitions and distinction between the problems.pdf>) |
| 1098 | [高元回归函数的增长率](growth-rate-zh/高元回归函数的增长率.pdf) | [The Growth Rate of the Higher-Arity Regressive Function](<growth-rate-en/1098 The Growth Rate of the Higher-Arity Regressive Function.pdf>) |
| 1099 | [高元回归齐次函数的增长率](growth-rate-zh/高元回归齐次函数的增长率.pdf) | [Growth of the Higher-Arity Regressive Homogeneity Function](<growth-rate-en/1099 Growth of the Higher-Arity Regressive Homogeneity Function.pdf>) |
| 1100 | [高元滑窗函数的增长率](growth-rate-zh/高元滑窗函数的增长率.pdf) | [Growth of the Higher-Arity Sliding-Window Function](<growth-rate-en/1100 1 Definitions results and initial values.pdf>) |
| 1101 | [高元相邻齐次函数的增长率](growth-rate-zh/高元相邻齐次函数的增长率.pdf) | [Growth of the Higher-Arity Adjacent Homogeneity Function](<growth-rate-en/1101 Growth of the Higher-Arity Adjacent Homogeneity Function.pdf>) |
| 1102 | [高尔夫语言函数的增长率](growth-rate-zh/高尔夫语言函数的增长率.pdf) | [Growth of the Golfing-Language Functions](<growth-rate-en/1102 1 Definition and model boundaries.pdf>) |
| 1103 | [高斯负积函数的增长率](growth-rate-zh/高斯负积函数的增长率.pdf) | [Growth of the Gaussian Negative-Part Integral Function](<growth-rate-en/1103 Growth of the Gaussian Negative-Part Integral Function.pdf>) |
| 1104 | [高维仿射子空间下的Graham问题](growth-rate-zh/高维仿射子空间下的Graham问题.pdf) | [Affine Subspaces and Monochromatic Complete Graphs in Edge Colorings of the Cube](<growth-rate-en/1104 Affine Subspaces and Monochromatic Complete Graphs in Edge Colorings of the Cube.pdf>) |
| 1105 | [高阶circle函数的上下界与增长率](growth-rate-zh/高阶circle函数的上下界与增长率.pdf) | [Exact Values, Quantitative Reductions and Growth of Friedman's Higher Circle Function](<growth-rate-en/1105 Exact Values Quantitative Reductions and Growth of Friedman s Higher Circle Function.pdf>) |
| 1107 | [高阶栈博弈函数的增长率](growth-rate-zh/高阶栈博弈函数的增长率.pdf) | [Growth of the Higher-Order Stack Game Function](<growth-rate-en/1107 Growth of the Higher-Order Stack Game Function.pdf>) |
| 1108 | [鲍姆群共轭函数的增长率](growth-rate-zh/鲍姆群共轭函数的增长率.pdf) | [Growth of the Baumslag–Gersten Conjugator Length Function](<growth-rate-en/1108 1 Problem definition and main results.pdf>) |
| 1109 | [鲍姆群面积函数的增长率](growth-rate-zh/鲍姆群面积函数的增长率.pdf) | [Growth of the Baumslag–Gersten Group Area Function](<growth-rate-en/1109 Growth of the Baumslag Gersten Group Area Function.pdf>) |
| 1110 | [鸽巢原理的上下界与增长率](growth-rate-zh/鸽巢原理的上下界与增长率.pdf) | [Exact Recurrences, Initial Values and Fast-Growing Hierarchy Bounds for the Pigeonhole Density Function PHP(n,a)](<growth-rate-en/1110 Exact Recurrences Initial Values and Fast-Growing Hierarchy Bounds for the Pigeonhole De.pdf>) |
| 1111 | [齐次扩张限制函数的增长率](growth-rate-zh/齐次扩张限制函数的增长率.pdf) | [Growth of the Restricted-Function Homogeneous Extension Threshold](<growth-rate-en/1111 Growth of the Restricted-Function Homogeneous Extension Threshold.pdf>) |
| 1162 | [ESCG与VSCG的证明论强度和增长率](growth-rate-zh/ESCG与VSCG的证明论强度和增长率.pdf) | [Proof-Theoretic Strength and Growth Rates of ESCG and VSCG](growth-rate-en/Proof-Theoretic_Strength_and_Growth_Rates_of_ESCG_and_VSCG.pdf) |

</details>

### 计算复杂度

<details>
<summary>计算复杂度专题 · 0143–0473（69 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0143 | [三变量词逻辑问题的计算复杂度](computational-complexity-zh/三变量词逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Three-Variable Word Logic](<computational-complexity-en/0143 The Computational Complexity of Three-Variable Word Logic.pdf>) |
| 0145 | [三正计数器问题的计算复杂度](computational-complexity-zh/三正计数器问题的计算复杂度.pdf) | [Computational Complexity of the Three Nonnegative-Counter Problem](<computational-complexity-en/0145 Computational Complexity of the Three Nonnegative-Counter Problem.pdf>) |
| 0150 | [下推双模拟问题的计算复杂度](computational-complexity-zh/下推双模拟问题的计算复杂度.pdf) | [The Computational Complexity of Pushdown Bisimilarity](<computational-complexity-en/0150 The Computational Complexity of Pushdown Bisimilarity.pdf>) |
| 0167 | [严格策略逻辑问题的计算复杂度](computational-complexity-zh/严格策略逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Strict Strategy Logic](<computational-complexity-en/0167 The Computational Complexity of Strict Strategy Logic.pdf>) |
| 0171 | [临界可观测问题的计算复杂度](computational-complexity-zh/临界可观测问题的计算复杂度.pdf) | [The Computational Complexity of Critical Observability](<computational-complexity-en/0171 The Computational Complexity of Critical Observability.pdf>) |
| 0189 | [二进估值算术问题的计算复杂度](computational-complexity-zh/二进估值算术问题的计算复杂度.pdf) | [The Computational Complexity of Binary Valuation Arithmetic](<computational-complexity-en/0189 The Computational Complexity of Binary Valuation Arithmetic.pdf>) |
| 0195 | [交换收缩演算问题的计算复杂度](computational-complexity-zh/交换收缩演算问题的计算复杂度.pdf) | [The Computational Complexity of the Exchange–Contraction Lambek Calculus](<computational-complexity-en/0195 The Computational Complexity of the Exchange Contraction Lambek Calculus.pdf>) |
| 0196 | [交替词寄存问题的计算复杂度](computational-complexity-zh/交替词寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Alternating Word-Register Problem](<computational-complexity-en/0196 The Computational Complexity of the Alternating Word-Register Problem.pdf>) |
| 0213 | [仿射线性证明问题的计算复杂度](computational-complexity-zh/仿射线性证明问题的计算复杂度.pdf) | [The Computational Complexity of Affine Linear Logic Provability](<computational-complexity-en/0213 The Computational Complexity of Affine Linear Logic Provability.pdf>) |
| 0214 | [仿射网覆盖问题的计算复杂度](computational-complexity-zh/仿射网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Affine Net Coverability](<computational-complexity-en/0214 The Computational Complexity of Affine Net Coverability.pdf>) |
| 0215 | [优先信道可达问题的计算复杂度](computational-complexity-zh/优先信道可达问题的计算复杂度.pdf) | [The Computational Complexity of Priority Channel Reachability](<computational-complexity-en/0215 The Computational Complexity of Priority Channel Reachability.pdf>) |
| 0219 | [传递树量化问题的计算复杂度](computational-complexity-zh/传递树量化问题的计算复杂度.pdf) | [The Computational Complexity of Quantification on Transitive Trees](<computational-complexity-en/0219 The Computational Complexity of Quantification on Transitive Trees.pdf>) |
| 0227 | [信道必经判定问题的计算复杂度](computational-complexity-zh/信道必经判定问题的计算复杂度.pdf) | [The Computational Complexity of Unavoidability in Priority Channel Systems](<computational-complexity-en/0227 The Computational Complexity of Unavoidability in Priority Channel Systems.pdf>) |
| 0235 | [兰贝克推导问题的计算复杂度](computational-complexity-zh/兰贝克推导问题的计算复杂度.pdf) | [Computational Complexity of the Lambek Deduction Problem](<computational-complexity-en/0235 Computational Complexity of the Lambek Deduction Problem.pdf>) |
| 0241 | [关系最大包含问题的计算复杂度](computational-complexity-zh/关系最大包含问题的计算复杂度.pdf) | [Computational Complexity of Relational Maximum-Model Inclusion](<computational-complexity-en/0241 Computational Complexity of Relational Maximum-Model Inclusion.pdf>) |
| 0242 | [关系最大同问题的计算复杂度](computational-complexity-zh/关系最大同问题的计算复杂度.pdf) | [Complexity of Equality of Maximum Relational Models](<computational-complexity-en/0242 Complexity of Equality of Maximum Relational Models.pdf>) |
| 0243 | [关系模型谱同问题的计算复杂度](computational-complexity-zh/关系模型谱同问题的计算复杂度.pdf) | [The Computational Complexity of Relational Model Spectrum Equality](<computational-complexity-en/0243 The Computational Complexity of Relational Model Spectrum Equality.pdf>) |
| 0244 | [关系模型谱含问题的计算复杂度](computational-complexity-zh/关系模型谱含问题的计算复杂度.pdf) | [Complexity of Spectrum Inclusion for Relational Models](<computational-complexity-en/0244 Complexity of Spectrum Inclusion for Relational Models.pdf>) |
| 0260 | [函数总数奇偶问题的计算复杂度](computational-complexity-zh/函数总数奇偶问题的计算复杂度.pdf) | [Computational Complexity of the Parity of the Total Function Count](<computational-complexity-en/0260 Computational Complexity of the Parity of the Total Function Count.pdf>) |
| 0261 | [函数最大偶阶问题的计算复杂度](computational-complexity-zh/函数最大偶阶问题的计算复杂度.pdf) | [The Computational Complexity of the Maximum Even Size Problem for Functions](<computational-complexity-en/0261 The Computational Complexity of the Maximum Even Size Problem for Functions.pdf>) |
| 0262 | [函数最大包含问题的计算复杂度](computational-complexity-zh/函数最大包含问题的计算复杂度.pdf) | [Complexity of Maximum Inclusion for Function Equality Types](<computational-complexity-en/0262 Complexity of Maximum Inclusion for Function Equality Types.pdf>) |
| 0263 | [函数最大同问题的计算复杂度](computational-complexity-zh/函数最大同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Largest Function Objects](<computational-complexity-en/0263 The Computational Complexity of Equality of Largest Function Objects.pdf>) |
| 0264 | [函数最大唯一问题的计算复杂度](computational-complexity-zh/函数最大唯一问题的计算复杂度.pdf) | [The Computational Complexity of Unique Maximum Function Types](<computational-complexity-en/0264 The Computational Complexity of Unique Maximum Function Types.pdf>) |
| 0265 | [函数最大奇偶问题的计算复杂度](computational-complexity-zh/函数最大奇偶问题的计算复杂度.pdf) | [Computational Complexity of Parity at the Maximum for Functions](<computational-complexity-en/0265 Computational Complexity of Parity at the Maximum for Functions.pdf>) |
| 0266 | [函数最大谱同问题的计算复杂度](computational-complexity-zh/函数最大谱同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Function Spectra](<computational-complexity-en/0266 Computational Complexity of Equality of Maximum Function Spectra.pdf>) |
| 0267 | [函数比数问题的计算复杂度](computational-complexity-zh/函数比数问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Function Counts](<computational-complexity-en/0267 The Computational Complexity of Comparing Function Counts.pdf>) |
| 0268 | [函数等数问题的计算复杂度](computational-complexity-zh/函数等数问题的计算复杂度.pdf) | [Complexity of Equinumerosity for Function Equality Types](<computational-complexity-en/0268 Complexity of Equinumerosity for Function Equality Types.pdf>) |
| 0269 | [函数规模谱同问题的计算复杂度](computational-complexity-zh/函数规模谱同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Function-Size Spectra](<computational-complexity-en/0269 The Computational Complexity of Equality of Function-Size Spectra.pdf>) |
| 0270 | [函数规模谱含问题的计算复杂度](computational-complexity-zh/函数规模谱含问题的计算复杂度.pdf) | [The Computational Complexity of Function Size-Spectrum Inclusion](<computational-complexity-en/0270 The Computational Complexity of Function Size-Spectrum Inclusion.pdf>) |
| 0280 | [分支轨迹检测问题的计算复杂度](computational-complexity-zh/分支轨迹检测问题的计算复杂度.pdf) | [Complexity of Branching-Trace Model Checking](<computational-complexity-en/0280 Complexity of Branching-Trace Model Checking.pdf>) |
| 0287 | [初等仿射证明问题的计算复杂度](computational-complexity-zh/初等仿射证明问题的计算复杂度.pdf) | [The Computational Complexity of Elementary Affine Provability](<computational-complexity-en/0287 The Computational Complexity of Elementary Affine Provability.pdf>) |
| 0295 | [剩余格准式问题的计算复杂度](computational-complexity-zh/剩余格准式问题的计算复杂度.pdf) | [Computational Complexity of the Residuated Lattice Quasi-Identity Problem](<computational-complexity-en/0295 Computational Complexity of the Residuated Lattice Quasi-Identity Problem.pdf>) |
| 0296 | [剩余格等式问题的计算复杂度](computational-complexity-zh/剩余格等式问题的计算复杂度.pdf) | [The Computational Complexity of the Equational Problem for Residuated Lattices](<computational-complexity-en/0296 The Computational Complexity of the Equational Problem for Residuated Lattices.pdf>) |
| 0304 | [动作约束满足问题的计算复杂度](computational-complexity-zh/动作约束满足问题的计算复杂度.pdf) | [Computational Complexity of Action-Constrained Satisfiability](<computational-complexity-en/0304 Computational Complexity of Action-Constrained Satisfiability.pdf>) |
| 0305 | [动态超性质问题的计算复杂度](computational-complexity-zh/动态超性质问题的计算复杂度.pdf) | [Computational Complexity of the Dynamic Hyperproperties Problem](<computational-complexity-en/0305 Computational Complexity of the Dynamic Hyperproperties Problem.pdf>) |
| 0306 | [匹配模型奇偶问题的计算复杂度](computational-complexity-zh/匹配模型奇偶问题的计算复杂度.pdf) | [The Computational Complexity of the Matching-Model Parity Problem](<computational-complexity-en/0306 The Computational Complexity of the Matching-Model Parity Problem.pdf>) |
| 0307 | [匹配模型比数问题的计算复杂度](computational-complexity-zh/匹配模型比数问题的计算复杂度.pdf) | [Computational Complexity of Comparing Matching-Model Counts](<computational-complexity-en/0307 Computational Complexity of Comparing Matching-Model Counts.pdf>) |
| 0308 | [匹配模型等数问题的计算复杂度](computational-complexity-zh/匹配模型等数问题的计算复杂度.pdf) | [The Computational Complexity of Equinumerosity of Matching Models](<computational-complexity-en/0308 The Computational Complexity of Equinumerosity of Matching Models.pdf>) |
| 0313 | [半线性命中问题的计算复杂度](computational-complexity-zh/半线性命中问题的计算复杂度.pdf) | [Computational Complexity of Semilinear Target Reachability](<computational-complexity-en/0313 Computational Complexity of Semilinear Target Reachability.pdf>) |
| 0314 | [半线性归宿问题的计算复杂度](computational-complexity-zh/半线性归宿问题的计算复杂度.pdf) | [The Computational Complexity of the Semilinear Home-Space Problem](<computational-complexity-en/0314 The Computational Complexity of the Semilinear Home-Space Problem.pdf>) |
| 0319 | [单复合规划问题的计算复杂度](computational-complexity-zh/单复合规划问题的计算复杂度.pdf) | [Computational Complexity of Planning with a Single Compound Task](<computational-complexity-en/0319 Computational Complexity of Planning with a Single Compound Task.pdf>) |
| 0320 | [单寄存冻结问题的计算复杂度](computational-complexity-zh/单寄存冻结问题的计算复杂度.pdf) | [The Computational Complexity of the One-Register Freeze Problem](<computational-complexity-en/0320 The Computational Complexity of the One-Register Freeze Problem.pdf>) |
| 0324 | [单空库所问题的计算复杂度](computational-complexity-zh/单空库所问题的计算复杂度.pdf) | [The Computational Complexity of the Single-Empty-Place Problem](<computational-complexity-en/0324 The Computational Complexity of the Single-Empty-Place Problem.pdf>) |
| 0330 | [单钟交替空性问题的计算复杂度](computational-complexity-zh/单钟交替空性问题的计算复杂度.pdf) | [The Computational Complexity of One-Clock Alternating Emptiness](<computational-complexity-en/0330 The Computational Complexity of One-Clock Alternating Emptiness.pdf>) |
| 0333 | [历史寄存问题的计算复杂度](computational-complexity-zh/历史寄存问题的计算复杂度.pdf) | [The Computational Complexity of the History-Register Problem](<computational-complexity-en/0333 The Computational Complexity of the History-Register Problem.pdf>) |
| 0341 | [双变量数据问题的计算复杂度](computational-complexity-zh/双变量数据问题的计算复杂度.pdf) | [Computational Complexity of the Two-Variable Data Problem](<computational-complexity-en/0341 Computational Complexity of the Two-Variable Data Problem.pdf>) |
| 0342 | [双变量链表问题的计算复杂度](computational-complexity-zh/双变量链表问题的计算复杂度.pdf) | [The Computational Complexity of the Two-Variable List Problem](<computational-complexity-en/0342 The Computational Complexity of the Two-Variable List Problem.pdf>) |
| 0347 | [双计数有界问题的计算复杂度](computational-complexity-zh/双计数有界问题的计算复杂度.pdf) | [Computational Complexity of the Bounded Two-Counter Problem](<computational-complexity-en/0347 Computational Complexity of the Bounded Two-Counter Problem.pdf>) |
| 0353 | [变量分离逻辑问题的计算复杂度](computational-complexity-zh/变量分离逻辑问题的计算复杂度.pdf) | [Computational Complexity of Variable-Separated Logic](<computational-complexity-en/0353 Computational Complexity of Variable-Separated Logic.pdf>) |
| 0364 | [可达模态效问题的计算复杂度](computational-complexity-zh/可达模态效问题的计算复杂度.pdf) | [The Computational Complexity of Validity with Reachability Modalities](<computational-complexity-en/0364 The Computational Complexity of Validity with Reachability Modalities.pdf>) |
| 0365 | [可达语分离问题的计算复杂度](computational-complexity-zh/可达语分离问题的计算复杂度.pdf) | [Computational Complexity of Separating Reachability Languages](<computational-complexity-en/0365 Computational Complexity of Separating Reachability Languages.pdf>) |
| 0369 | [同步不动点问题的计算复杂度](computational-complexity-zh/同步不动点问题的计算复杂度.pdf) | [The Computational Complexity of the Synchronous Fixpoint Problem](<computational-complexity-en/0369 The Computational Complexity of the Synchronous Fixpoint Problem.pdf>) |
| 0370 | [同步子词相交问题的计算复杂度](computational-complexity-zh/同步子词相交问题的计算复杂度.pdf) | [The Computational Complexity of the Synchronous Subword Intersection Problem](<computational-complexity-en/0370 The Computational Complexity of the Synchronous Subword Intersection Problem.pdf>) |
| 0382 | [周期方格铺砖问题的计算复杂度](computational-complexity-zh/周期方格铺砖问题的计算复杂度.pdf) | [The Computational Complexity of Periodic Square-Grid Tiling](<computational-complexity-en/0382 The Computational Complexity of Periodic Square-Grid Tiling.pdf>) |
| 0383 | [周期计数逻辑问题的计算复杂度](computational-complexity-zh/周期计数逻辑问题的计算复杂度.pdf) | [Computational Complexity of Periodic Counting Logic](<computational-complexity-en/0383 Computational Complexity of Periodic Counting Logic.pdf>) |
| 0384 | [命题轨迹量化问题的计算复杂度](computational-complexity-zh/命题轨迹量化问题的计算复杂度.pdf) | [The Computational Complexity of Propositional Trace Quantification](<computational-complexity-en/0384 The Computational Complexity of Propositional Trace Quantification.pdf>) |
| 0387 | [四模区间问题的计算复杂度](computational-complexity-zh/四模区间问题的计算复杂度.pdf) | [The Computational Complexity of the Four-Modality Interval Problem](<computational-complexity-en/0387 The Computational Complexity of the Four-Modality Interval Problem.pdf>) |
| 0402 | [固定维可达问题的计算复杂度](computational-complexity-zh/固定维可达问题的计算复杂度.pdf) | [The Computational Complexity of Fixed-Dimensional Reachability](<computational-complexity-en/0402 The Computational Complexity of Fixed-Dimensional Reachability.pdf>) |
| 0415 | [均匀观察博弈问题的计算复杂度](computational-complexity-zh/均匀观察博弈问题的计算复杂度.pdf) | [The Computational Complexity of the Uniform-Observation Game Problem](<computational-complexity-en/0415 The Computational Complexity of the Uniform-Observation Game Problem.pdf>) |
| 0419 | [基本仿射推导问题的计算复杂度](computational-complexity-zh/基本仿射推导问题的计算复杂度.pdf) | [Computational Complexity of Basic Affine Deduction](<computational-complexity-en/0419 Computational Complexity of Basic Affine Deduction.pdf>) |
| 0421 | [增益交替系问题的计算复杂度](computational-complexity-zh/增益交替系问题的计算复杂度.pdf) | [The Computational Complexity of Increasing Alternating Systems](<computational-complexity-en/0421 The Computational Complexity of Increasing Alternating Systems.pdf>) |
| 0422 | [增益机可达问题的计算复杂度](computational-complexity-zh/增益机可达问题的计算复杂度.pdf) | [Computational Complexity of Reachability for Gainy Counter Machines](<computational-complexity-en/0422 Computational Complexity of Reachability for Gainy Counter Machines.pdf>) |
| 0429 | [多属性时序问题的计算复杂度](computational-complexity-zh/多属性时序问题的计算复杂度.pdf) | [The Computational Complexity of the Multi-Attribute Temporal Problem](<computational-complexity-en/0429 The Computational Complexity of the Multi-Attribute Temporal Problem.pdf>) |
| 0459 | [安全时距式问题的计算复杂度](computational-complexity-zh/安全时距式问题的计算复杂度.pdf) | [The Computational Complexity of Safety Metric Temporal Logic Satisfiability](<computational-complexity-en/0459 The Computational Complexity of Safety Metric Temporal Logic Satisfiability.pdf>) |
| 0460 | [安全树寄存问题的计算复杂度](computational-complexity-zh/安全树寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Safety Register Tree Problem](<computational-complexity-en/0460 The Computational Complexity of the Safety Register Tree Problem.pdf>) |
| 0461 | [完整策略逻辑问题的计算复杂度](computational-complexity-zh/完整策略逻辑问题的计算复杂度.pdf) | [Computational Complexity of Full Strategy Logic](<computational-complexity-en/0461 Computational Complexity of Full Strategy Logic.pdf>) |
| 0463 | [定字母嵌入问题的计算复杂度](computational-complexity-zh/定字母嵌入问题的计算复杂度.pdf) | [Computational Complexity of the Fixed-Alphabet Embedding Problem](<computational-complexity-en/0463 Computational Complexity of the Fixed-Alphabet Embedding Problem.pdf>) |
| 0465 | [定底指数算术问题的计算复杂度](computational-complexity-zh/定底指数算术问题的计算复杂度.pdf) | [The Computational Complexity of Fixed-Base Exponential Arithmetic](<computational-complexity-en/0465 The Computational Complexity of Fixed-Base Exponential Arithmetic.pdf>) |
| 0473 | [寄存广播覆盖问题的计算复杂度](computational-complexity-zh/寄存广播覆盖问题的计算复杂度.pdf) | [Computational Complexity of Coverability in Register Broadcast Networks](<computational-complexity-en/0473 Computational Complexity of Coverability in Register Broadcast Networks.pdf>) |

</details>

<details>
<summary>计算复杂度专题 · 0486–0780（69 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0486 | [局部几何维问题的计算复杂度](computational-complexity-zh/局部几何维问题的计算复杂度.pdf) | [Computational Complexity with Bounded Local Geometric Dimension](<computational-complexity-en/0486 Computational Complexity with Bounded Local Geometric Dimension.pdf>) |
| 0495 | [嵌套等价守卫问题的计算复杂度](computational-complexity-zh/嵌套等价守卫问题的计算复杂度.pdf) | [The Computational Complexity of the Guarded Fragment with Nested Equivalences](<computational-complexity-en/0495 The Computational Complexity of the Guarded Fragment with Nested Equivalences.pdf>) |
| 0497 | [嵌套计数覆盖问题的计算复杂度](computational-complexity-zh/嵌套计数覆盖问题的计算复杂度.pdf) | [Computational Complexity of Nested Counter Coverability](<computational-complexity-en/0497 Computational Complexity of Nested Counter Coverability.pdf>) |
| 0503 | [布尔赋值逻辑问题的计算复杂度](computational-complexity-zh/布尔赋值逻辑问题的计算复杂度.pdf) | [Computational Complexity of Boolean Assignment Logic](<computational-complexity-en/0503 Computational Complexity of Boolean Assignment Logic.pdf>) |
| 0507 | [幂域阈值比较问题的计算复杂度](computational-complexity-zh/幂域阈值比较问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Thresholds on Powers of Two](<computational-complexity-en/0507 The Computational Complexity of Comparing Thresholds on Powers of Two.pdf>) |
| 0508 | [幂域阈值相等问题的计算复杂度](computational-complexity-zh/幂域阈值相等问题的计算复杂度.pdf) | [The Computational Complexity of Threshold Equality over Powers of Two](<computational-complexity-en/0508 The Computational Complexity of Threshold Equality over Powers of Two.pdf>) |
| 0522 | [广播状态覆盖问题的计算复杂度](computational-complexity-zh/广播状态覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Broadcast State Coverability](<computational-complexity-en/0522 The Computational Complexity of Broadcast State Coverability.pdf>) |
| 0532 | [异域阈值比较问题的计算复杂度](computational-complexity-zh/异域阈值比较问题的计算复杂度.pdf) | [The Computational Complexity of Heterogeneous-Domain Threshold Comparison](<computational-complexity-en/0532 The Computational Complexity of Heterogeneous-Domain Threshold Comparison.pdf>) |
| 0533 | [异域阈值相等问题的计算复杂度](computational-complexity-zh/异域阈值相等问题的计算复杂度.pdf) | [Computational Complexity of the Cross-Domain Threshold Equality Problem](<computational-complexity-en/0533 Computational Complexity of the Cross-Domain Threshold Equality Problem.pdf>) |
| 0538 | [弱单后继问题的计算复杂度](computational-complexity-zh/弱单后继问题的计算复杂度.pdf) | [The Computational Complexity of Weak Monadic Second-Order Logic of One Successor](<computational-complexity-en/0538 The Computational Complexity of Weak Monadic Second-Order Logic of One Successor.pdf>) |
| 0539 | [弱嵌套记忆问题的计算复杂度](computational-complexity-zh/弱嵌套记忆问题的计算复杂度.pdf) | [Computational Complexity of the Weak Nested Memory Problem](<computational-complexity-en/0539 Computational Complexity of the Weak Nested Memory Problem.pdf>) |
| 0566 | [截断量可达问题的计算复杂度](computational-complexity-zh/截断量可达问题的计算复杂度.pdf) | [The Computational Complexity of Monus Reachability](<computational-complexity-en/0566 The Computational Complexity of Monus Reachability.pdf>) |
| 0570 | [扩张分支系问题的计算复杂度](computational-complexity-zh/扩张分支系问题的计算复杂度.pdf) | [Computational Complexity of the Expansive Branching Systems Problem](<computational-complexity-en/0570 Computational Complexity of the Expansive Branching Systems Problem.pdf>) |
| 0572 | [扫掠计数网问题的计算复杂度](computational-complexity-zh/扫掠计数网问题的计算复杂度.pdf) | [The Computational Complexity of Sweeping Counter Nets](<computational-complexity-en/0572 The Computational Complexity of Sweeping Counter Nets.pdf>) |
| 0584 | [指数塔级及以上计算复杂度的数学问题](computational-complexity-zh/指数塔级及以上计算复杂度的数学问题.pdf) | [Computational Complexity at and Beyond Exponential-Tower Level](<computational-complexity-en/0584 Computational Complexity at and Beyond Exponential-Tower Level.pdf>) |
| 0598 | [插入信道终止问题的计算复杂度](computational-complexity-zh/插入信道终止问题的计算复杂度.pdf) | [Computational Complexity of Termination for Insertion Channel Machines](<computational-complexity-en/0598 Computational Complexity of Termination for Insertion Channel Machines.pdf>) |
| 0599 | [插入公平终止问题的计算复杂度](computational-complexity-zh/插入公平终止问题的计算复杂度.pdf) | [Computational Complexity of Fair Termination with Insertion Errors](<computational-complexity-en/0599 Computational Complexity of Fair Termination with Insertion Errors.pdf>) |
| 0601 | [收缩线性逻辑问题的计算复杂度](computational-complexity-zh/收缩线性逻辑问题的计算复杂度.pdf) | [Computational Complexity of Contractive Linear Logic](<computational-complexity-en/0601 Computational Complexity of Contractive Linear Logic.pdf>) |
| 0608 | [数据复位有界问题的计算复杂度](computational-complexity-zh/数据复位有界问题的计算复杂度.pdf) | [The Computational Complexity of Boundedness for Data Reset Nets](<computational-complexity-en/0608 The Computational Complexity of Boundedness for Data Reset Nets.pdf>) |
| 0610 | [数据自动机问题的计算复杂度](computational-complexity-zh/数据自动机问题的计算复杂度.pdf) | [The Computational Complexity of the Data Automaton Problem](<computational-complexity-en/0610 The Computational Complexity of the Data Automaton Problem.pdf>) |
| 0622 | [文法双模拟问题的计算复杂度](computational-complexity-zh/文法双模拟问题的计算复杂度.pdf) | [Computational Complexity of the Grammar Bisimilarity Problem](<computational-complexity-en/0622 Computational Complexity of the Grammar Bisimilarity Problem.pdf>) |
| 0627 | [新名网覆盖问题的计算复杂度](computational-complexity-zh/新名网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Coverability in Fresh-Name Nets](<computational-complexity-en/0627 The Computational Complexity of Coverability in Fresh-Name Nets.pdf>) |
| 0637 | [无序网终止问题的计算复杂度](computational-complexity-zh/无序网终止问题的计算复杂度.pdf) | [Computational Complexity of Termination for Unordered Data Nets](<computational-complexity-en/0637 Computational Complexity of Termination for Unordered Data Nets.pdf>) |
| 0638 | [无序网覆盖问题的计算复杂度](computational-complexity-zh/无序网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Coverability for Unordered Data Nets](<computational-complexity-en/0638 The Computational Complexity of Coverability for Unordered Data Nets.pdf>) |
| 0653 | [无限词寄存问题的计算复杂度](computational-complexity-zh/无限词寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Infinite-Word Register Problem](<computational-complexity-en/0653 The Computational Complexity of the Infinite-Word Register Problem.pdf>) |
| 0655 | [时弧网有界问题的计算复杂度](computational-complexity-zh/时弧网有界问题的计算复杂度.pdf) | [Computational Complexity of Boundedness for Timed-Arc Nets](<computational-complexity-en/0655 Computational Complexity of Boundedness for Timed-Arc Nets.pdf>) |
| 0656 | [时弧网终止问题的计算复杂度](computational-complexity-zh/时弧网终止问题的计算复杂度.pdf) | [The Computational Complexity of Termination for Timed-Arc Petri Nets](<computational-complexity-en/0656 The Computational Complexity of Termination for Timed-Arc Petri Nets.pdf>) |
| 0657 | [时弧网覆盖问题的计算复杂度](computational-complexity-zh/时弧网覆盖问题的计算复杂度.pdf) | [Computational Complexity of Coverability in Timed-Arc Petri Nets](<computational-complexity-en/0657 Computational Complexity of Coverability in Timed-Arc Petri Nets.pdf>) |
| 0658 | [普通网可达问题的计算复杂度](computational-complexity-zh/普通网可达问题的计算复杂度.pdf) | [The Computational Complexity of Reachability in Ordinary Petri Nets](<computational-complexity-en/0658 The Computational Complexity of Reachability in Ordinary Petri Nets.pdf>) |
| 0660 | [最大模型偶基问题的计算复杂度](computational-complexity-zh/最大模型偶基问题的计算复杂度.pdf) | [The Computational Complexity of Even Cardinality of a Largest Model](<computational-complexity-en/0660 The Computational Complexity of Even Cardinality of a Largest Model.pdf>) |
| 0661 | [最大模型唯一问题的计算复杂度](computational-complexity-zh/最大模型唯一问题的计算复杂度.pdf) | [Computational Complexity of the Unique Largest-Model Problem](<computational-complexity-en/0661 Computational Complexity of the Unique Largest-Model Problem.pdf>) |
| 0662 | [最大模型奇偶问题的计算复杂度](computational-complexity-zh/最大模型奇偶问题的计算复杂度.pdf) | [The Computational Complexity of Maximum-Model Parity](<computational-complexity-en/0662 The Computational Complexity of Maximum-Model Parity.pdf>) |
| 0663 | [最大模型比数问题的计算复杂度](computational-complexity-zh/最大模型比数问题的计算复杂度.pdf) | [Computational Complexity of Comparing Maximum-Model Counts](<computational-complexity-en/0663 Computational Complexity of Comparing Maximum-Model Counts.pdf>) |
| 0664 | [最大模型等数问题的计算复杂度](computational-complexity-zh/最大模型等数问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Maximum-Model Counts](<computational-complexity-en/0664 The Computational Complexity of Comparing Maximum-Model Counts.pdf>) |
| 0672 | [最左网控问题的计算复杂度](computational-complexity-zh/最左网控问题的计算复杂度.pdf) | [The Computational Complexity of the Leftmost Petri Net Control Problem](<computational-complexity-en/0672 The Computational Complexity of the Leftmost Petri Net Control Problem.pdf>) |
| 0686 | [有序培氏有界问题的计算复杂度](computational-complexity-zh/有序培氏有界问题的计算复杂度.pdf) | [The Computational Complexity of Boundedness for Ordered Petri Data Nets](<computational-complexity-en/0686 The Computational Complexity of Boundedness for Ordered Petri Data Nets.pdf>) |
| 0687 | [有序培氏终止问题的计算复杂度](computational-complexity-zh/有序培氏终止问题的计算复杂度.pdf) | [Computational Complexity of Termination in Ordered Petri Data Nets](<computational-complexity-en/0687 Computational Complexity of Termination in Ordered Petri Data Nets.pdf>) |
| 0688 | [有序培氏覆盖问题的计算复杂度](computational-complexity-zh/有序培氏覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Petri Data Net Coverability](<computational-complexity-en/0688 The Computational Complexity of Ordered Petri Data Net Coverability.pdf>) |
| 0689 | [有序数据终止问题的计算复杂度](computational-complexity-zh/有序数据终止问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Data Net Termination](<computational-complexity-en/0689 The Computational Complexity of Ordered Data Net Termination.pdf>) |
| 0690 | [有序数据覆盖问题的计算复杂度](computational-complexity-zh/有序数据覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Data Coverability](<computational-complexity-en/0690 The Computational Complexity of Ordered Data Coverability.pdf>) |
| 0692 | [有序猜散问题的计算复杂度](computational-complexity-zh/有序猜散问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Guess-and-Spread Emptiness](<computational-complexity-en/0692 The Computational Complexity of Ordered Guess-and-Spread Emptiness.pdf>) |
| 0694 | [有损信道可达问题的计算复杂度](computational-complexity-zh/有损信道可达问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Channel Reachability](<computational-complexity-en/0694 The Computational Complexity of Lossy Channel Reachability.pdf>) |
| 0695 | [有损信道终止问题的计算复杂度](computational-complexity-zh/有损信道终止问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Channel Termination](<computational-complexity-en/0695 The Computational Complexity of Lossy Channel Termination.pdf>) |
| 0696 | [有损分支系统问题的计算复杂度](computational-complexity-zh/有损分支系统问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Branching Systems](<computational-complexity-en/0696 The Computational Complexity of Lossy Branching Systems.pdf>) |
| 0699 | [有损机可达问题的计算复杂度](computational-complexity-zh/有损机可达问题的计算复杂度.pdf) | [Computational Complexity of Reachability in Lossy Counter Machines](<computational-complexity-en/0699 Computational Complexity of Reachability in Lossy Counter Machines.pdf>) |
| 0700 | [有损机终止问题的计算复杂度](computational-complexity-zh/有损机终止问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Counter Machine Termination](<computational-complexity-en/0700 The Computational Complexity of Lossy Counter Machine Termination.pdf>) |
| 0701 | [有损重写可达问题的计算复杂度](computational-complexity-zh/有损重写可达问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Rewrite Reachability](<computational-complexity-en/0701 The Computational Complexity of Lossy Rewrite Reachability.pdf>) |
| 0702 | [有损重写终止问题的计算复杂度](computational-complexity-zh/有损重写终止问题的计算复杂度.pdf) | [The Computational Complexity of Termination for Lossy Rewriting](<computational-complexity-en/0702 The Computational Complexity of Termination for Lossy Rewriting.pdf>) |
| 0704 | [有界路广播问题的计算复杂度](computational-complexity-zh/有界路广播问题的计算复杂度.pdf) | [The Computational Complexity of Bounded-Path Broadcast Coverability](<computational-complexity-en/0704 The Computational Complexity of Bounded-Path Broadcast Coverability.pdf>) |
| 0714 | [有限时序满足问题的计算复杂度](computational-complexity-zh/有限时序满足问题的计算复杂度.pdf) | [The Computational Complexity of Finite Timed Satisfiability](<computational-complexity-en/0714 The Computational Complexity of Finite Timed Satisfiability.pdf>) |
| 0715 | [有限时模态问题的计算复杂度](computational-complexity-zh/有限时模态问题的计算复杂度.pdf) | [Computational Complexity of the Finite-Time Modal Problem](<computational-complexity-en/0715 Computational Complexity of the Finite-Time Modal Problem.pdf>) |
| 0717 | [有限树寄存问题的计算复杂度](computational-complexity-zh/有限树寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Finite-Tree Register Problem](<computational-complexity-en/0717 The Computational Complexity of the Finite-Tree Register Problem.pdf>) |
| 0720 | [有限状态满足问题的计算复杂度](computational-complexity-zh/有限状态满足问题的计算复杂度.pdf) | [The Computational Complexity of Finite-State Satisfiability](<computational-complexity-en/0720 The Computational Complexity of Finite-State Satisfiability.pdf>) |
| 0724 | [有限类型集问题的计算复杂度](computational-complexity-zh/有限类型集问题的计算复杂度.pdf) | [The Computational Complexity of Finite-Type Sets](<computational-complexity-en/0724 The Computational Complexity of Finite-Type Sets.pdf>) |
| 0725 | [有限网包含问题的计算复杂度](computational-complexity-zh/有限网包含问题的计算复杂度.pdf) | [Computational Complexity of Finite Net Containment](<computational-complexity-en/0725 Computational Complexity of Finite Net Containment.pdf>) |
| 0726 | [有限网相等问题的计算复杂度](computational-complexity-zh/有限网相等问题的计算复杂度.pdf) | [The Computational Complexity of Finite Petri-Net Equality](<computational-complexity-en/0726 The Computational Complexity of Finite Petri-Net Equality.pdf>) |
| 0731 | [有限迹包含问题的计算复杂度](computational-complexity-zh/有限迹包含问题的计算复杂度.pdf) | [Computational Complexity of Finite Trace Inclusion](<computational-complexity-en/0731 Computational Complexity of Finite Trace Inclusion.pdf>) |
| 0736 | [未来冻结式问题的计算复杂度](computational-complexity-zh/未来冻结式问题的计算复杂度.pdf) | [The Computational Complexity of Future Freeze Satisfiability](<computational-complexity-en/0736 The Computational Complexity of Future Freeze Satisfiability.pdf>) |
| 0749 | [栈加向量系问题的计算复杂度](computational-complexity-zh/栈加向量系问题的计算复杂度.pdf) | [Computational Complexity of Pushdown Vector Addition Systems](<computational-complexity-en/0749 Computational Complexity of Pushdown Vector Addition Systems.pdf>) |
| 0750 | [栈同步检测问题的计算复杂度](computational-complexity-zh/栈同步检测问题的计算复杂度.pdf) | [The Computational Complexity of Stack-Synchronized Model Checking](<computational-complexity-en/0750 The Computational Complexity of Stack-Synchronized Model Checking.pdf>) |
| 0752 | [树序冻结问题的计算复杂度](computational-complexity-zh/树序冻结问题的计算复杂度.pdf) | [The Computational Complexity of Tree-Ordered Freeze Logic](<computational-complexity-en/0752 The Computational Complexity of Tree-Ordered Freeze Logic.pdf>) |
| 0760 | [格相干逻辑问题的计算复杂度](computational-complexity-zh/格相干逻辑问题的计算复杂度.pdf) | [Computational Complexity of the Lattice Relevance Logic Problem](<computational-complexity-en/0760 Computational Complexity of the Lattice Relevance Logic Problem.pdf>) |
| 0763 | [森林分离合取问题的计算复杂度](computational-complexity-zh/森林分离合取问题的计算复杂度.pdf) | [Computational Complexity of the Forest Separating Conjunction Problem](<computational-complexity-en/0763 Computational Complexity of the Forest Separating Conjunction Problem.pdf>) |
| 0764 | [概率终稳定问题的计算复杂度](computational-complexity-zh/概率终稳定问题的计算复杂度.pdf) | [The Computational Complexity of Probabilistic Eventual Stabilization](<computational-complexity-en/0764 The Computational Complexity of Probabilistic Eventual Stabilization.pdf>) |
| 0765 | [模态全局蕴问题的计算复杂度](computational-complexity-zh/模态全局蕴问题的计算复杂度.pdf) | [The Computational Complexity of Global Modal Entailment](<computational-complexity-en/0765 The Computational Complexity of Global Modal Entailment.pdf>) |
| 0766 | [模态堆分离问题的计算复杂度](computational-complexity-zh/模态堆分离问题的计算复杂度.pdf) | [Computational Complexity of the Modal Heap Separation Problem](<computational-complexity-en/0766 Computational Complexity of the Modal Heap Separation Problem.pdf>) |
| 0774 | [正则波斯特问题的计算复杂度](computational-complexity-zh/正则波斯特问题的计算复杂度.pdf) | [The Computational Complexity of the Regular Post Embedding Problem](<computational-complexity-en/0774 The Computational Complexity of the Regular Post Embedding Problem.pdf>) |
| 0775 | [正则补等价问题的计算复杂度](computational-complexity-zh/正则补等价问题的计算复杂度.pdf) | [Computational Complexity of Regular Expression Equivalence with Complement](<computational-complexity-en/0775 Computational Complexity of Regular Expression Equivalence with Complement.pdf>) |
| 0780 | [正数值规划问题的计算复杂度](computational-complexity-zh/正数值规划问题的计算复杂度.pdf) | [The Computational Complexity of Positive Numeric Planning](<computational-complexity-en/0780 The Computational Complexity of Positive Numeric Planning.pdf>) |

</details>

<details>
<summary>计算复杂度专题 · 0787–1106（69 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0787 | [歧义语含入问题的计算复杂度](computational-complexity-zh/歧义语含入问题的计算复杂度.pdf) | [Computational Complexity of Language Inclusion for Boundedly Ambiguous VASS](<computational-complexity-en/0787 Computational Complexity of Language Inclusion for Boundedly Ambiguous VASS.pdf>) |
| 0788 | [歧义语等价问题的计算复杂度](computational-complexity-zh/歧义语等价问题的计算复杂度.pdf) | [The Computational Complexity of Language Equivalence under Bounded Ambiguity](<computational-complexity-en/0788 The Computational Complexity of Language Equivalence under Bounded Ambiguity.pdf>) |
| 0796 | [消息群协议问题的计算复杂度](computational-complexity-zh/消息群协议问题的计算复杂度.pdf) | [Computational Complexity of the Message-Passing Population Protocol Problem](<computational-complexity-en/0796 Computational Complexity of the Message-Passing Population Protocol Problem.pdf>) |
| 0798 | [深度界进程问题的计算复杂度](computational-complexity-zh/深度界进程问题的计算复杂度.pdf) | [The Complexity of the Depth-Bounded Process Problem](<computational-complexity-en/0798 The Complexity of the Depth-Bounded Process Problem.pdf>) |
| 0812 | [猜散寄存问题的计算复杂度](computational-complexity-zh/猜散寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Guess-and-Spread Register Problem](<computational-complexity-en/0812 The Computational Complexity of the Guess-and-Spread Register Problem.pdf>) |
| 0837 | [相干合取问题的计算复杂度](computational-complexity-zh/相干合取问题的计算复杂度.pdf) | [Computational Complexity of the Relevant Conjunction Problem](<computational-complexity-en/0837 Computational Complexity of the Relevant Conjunction Problem.pdf>) |
| 0838 | [相邻一阶逻辑问题的计算复杂度](computational-complexity-zh/相邻一阶逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Satisfiability in Adjacent First-Order Logic](<computational-complexity-en/0838 The Computational Complexity of Satisfiability in Adjacent First-Order Logic.pdf>) |
| 0842 | [省略全类同问题的计算复杂度](computational-complexity-zh/省略全类同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Omission Classes](<computational-complexity-en/0842 The Computational Complexity of Equality of Omission Classes.pdf>) |
| 0843 | [省略全类含问题的计算复杂度](computational-complexity-zh/省略全类含问题的计算复杂度.pdf) | [Computational Complexity of Full Omission-Class Inclusion](<computational-complexity-en/0843 Computational Complexity of Full Omission-Class Inclusion.pdf>) |
| 0844 | [省略总数偶问题的计算复杂度](computational-complexity-zh/省略总数偶问题的计算复杂度.pdf) | [The Computational Complexity of Deciding Whether the Total Number of Avoiding Tables Is Even](<computational-complexity-en/0844 The Computational Complexity of Deciding Whether the Total Number of Avoiding Tables Is .pdf>) |
| 0845 | [省略总量同问题的计算复杂度](computational-complexity-zh/省略总量同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Omission Totals](<computational-complexity-en/0845 Computational Complexity of Equality of Omission Totals.pdf>) |
| 0846 | [省略总量比问题的计算复杂度](computational-complexity-zh/省略总量比问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Omission Totals](<computational-complexity-en/0846 The Computational Complexity of Comparing Omission Totals.pdf>) |
| 0847 | [省略最大偶阶问题的计算复杂度](computational-complexity-zh/省略最大偶阶问题的计算复杂度.pdf) | [Computational Complexity of the Even Maximum Omission Problem](<computational-complexity-en/0847 Computational Complexity of the Even Maximum Omission Problem.pdf>) |
| 0848 | [省略最大同问题的计算复杂度](computational-complexity-zh/省略最大同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Maximal Omission Families](<computational-complexity-en/0848 The Computational Complexity of Equality of Maximal Omission Families.pdf>) |
| 0849 | [省略最大含问题的计算复杂度](computational-complexity-zh/省略最大含问题的计算复杂度.pdf) | [Computational Complexity of Maximum Omission-Class Inclusion](<computational-complexity-en/0849 Computational Complexity of Maximum Omission-Class Inclusion.pdf>) |
| 0850 | [省略最大唯一问题的计算复杂度](computational-complexity-zh/省略最大唯一问题的计算复杂度.pdf) | [The Computational Complexity of Unique Maximum Avoidance](<computational-complexity-en/0850 The Computational Complexity of Unique Maximum Avoidance.pdf>) |
| 0851 | [省略最大谱问题的计算复杂度](computational-complexity-zh/省略最大谱问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Omission Spectra](<computational-complexity-en/0851 Computational Complexity of Equality of Maximum Omission Spectra.pdf>) |
| 0852 | [省略最大量偶问题的计算复杂度](computational-complexity-zh/省略最大量偶问题的计算复杂度.pdf) | [The Computational Complexity of Evenness at the Maximum Omission Level](<computational-complexity-en/0852 The Computational Complexity of Evenness at the Maximum Omission Level.pdf>) |
| 0853 | [省略最大量比问题的计算复杂度](computational-complexity-zh/省略最大量比问题的计算复杂度.pdf) | [Computational Complexity of Comparing Maximum Omission Counts](<computational-complexity-en/0853 Computational Complexity of Comparing Maximum Omission Counts.pdf>) |
| 0854 | [省略谱包含问题的计算复杂度](computational-complexity-zh/省略谱包含问题的计算复杂度.pdf) | [The Computational Complexity of Inclusion of Omission Spectra](<computational-complexity-en/0854 The Computational Complexity of Inclusion of Omission Spectra.pdf>) |
| 0855 | [省略谱等同问题的计算复杂度](computational-complexity-zh/省略谱等同问题的计算复杂度.pdf) | [Computational Complexity of Omission Spectrum Equality](<computational-complexity-en/0855 Computational Complexity of Omission Spectrum Equality.pdf>) |
| 0867 | [票据合取问题的计算复杂度](computational-complexity-zh/票据合取问题的计算复杂度.pdf) | [Computational Complexity of Conjunction in Ticket Entailment](<computational-complexity-en/0867 Computational Complexity of Conjunction in Ticket Entailment.pdf>) |
| 0885 | [等待全同步问题的计算复杂度](computational-complexity-zh/等待全同步问题的计算复杂度.pdf) | [The Computational Complexity of Wait-Only Full Synchronization](<computational-complexity-en/0885 The Computational Complexity of Wait-Only Full Synchronization.pdf>) |
| 0886 | [策略上下文问题的计算复杂度](computational-complexity-zh/策略上下文问题的计算复杂度.pdf) | [The Computational Complexity of Model Checking with Strategy Contexts](<computational-complexity-en/0886 The Computational Complexity of Model Checking with Strategy Contexts.pdf>) |
| 0891 | [类型约化问题的计算复杂度](computational-complexity-zh/类型约化问题的计算复杂度.pdf) | [The Computational Complexity of Typed Reduction](<computational-complexity-en/0891 The Computational Complexity of Typed Reduction.pdf>) |
| 0894 | [类记忆空性问题的计算复杂度](computational-complexity-zh/类记忆空性问题的计算复杂度.pdf) | [The Computational Complexity of Emptiness for Class Memory Automata](<computational-complexity-en/0894 The Computational Complexity of Emptiness for Class Memory Automata.pdf>) |
| 0906 | [紧树性质问题的计算复杂度](computational-complexity-zh/紧树性质问题的计算复杂度.pdf) | [The Computational Complexity of the Tight Tree Property](<computational-complexity-en/0906 The Computational Complexity of the Tight Tree Property.pdf>) |
| 0909 | [约束多集有界问题的计算复杂度](computational-complexity-zh/约束多集有界问题的计算复杂度.pdf) | [The Computational Complexity of Constrained Multiset Boundedness](<computational-complexity-en/0909 The Computational Complexity of Constrained Multiset Boundedness.pdf>) |
| 0910 | [约束多集终止问题的计算复杂度](computational-complexity-zh/约束多集终止问题的计算复杂度.pdf) | [The Computational Complexity of Constrained Multiset Termination](<computational-complexity-en/0910 The Computational Complexity of Constrained Multiset Termination.pdf>) |
| 0911 | [约束多集覆盖问题的计算复杂度](computational-complexity-zh/约束多集覆盖问题的计算复杂度.pdf) | [Computational Complexity of Constrained Multiset Coverability](<computational-complexity-en/0911 Computational Complexity of Constrained Multiset Coverability.pdf>) |
| 0913 | [纯线性序问题的计算复杂度](computational-complexity-zh/纯线性序问题的计算复杂度.pdf) | [Computational Complexity of the Pure Linear-Order Problem](<computational-complexity-en/0913 Computational Complexity of the Pure Linear-Order Problem.pdf>) |
| 0919 | [组件可实现问题的计算复杂度](computational-complexity-zh/组件可实现问题的计算复杂度.pdf) | [Computational Complexity of Component Achievability](<computational-complexity-en/0919 Computational Complexity of Component Achievability.pdf>) |
| 0927 | [网控文法问题的计算复杂度](computational-complexity-zh/网控文法问题的计算复杂度.pdf) | [The Computational Complexity of Net-Controlled Grammars](<computational-complexity-en/0927 The Computational Complexity of Net-Controlled Grammars.pdf>) |
| 0928 | [群协正确性问题的计算复杂度](computational-complexity-zh/群协正确性问题的计算复杂度.pdf) | [The Computational Complexity of Population-Protocol Correctness](<computational-complexity-en/0928 The Computational Complexity of Population-Protocol Correctness.pdf>) |
| 0929 | [群协良定义问题的计算复杂度](computational-complexity-zh/群协良定义问题的计算复杂度.pdf) | [Computational Complexity of Well-Specification for Population Protocols](<computational-complexity-en/0929 Computational Complexity of Well-Specification for Population Protocols.pdf>) |
| 0930 | [群协静默问题的计算复杂度](computational-complexity-zh/群协静默问题的计算复杂度.pdf) | [The Computational Complexity of Silence in Population Protocols](<computational-complexity-en/0930 The Computational Complexity of Silence in Population Protocols.pdf>) |
| 0941 | [自然序着色问题的计算复杂度](computational-complexity-zh/自然序着色问题的计算复杂度.pdf) | [Computational Complexity of Coloring the Natural Order](<computational-complexity-en/0941 Computational Complexity of Coloring the Natural Order.pdf>) |
| 0949 | [蕴涵合取问题的计算复杂度](computational-complexity-zh/蕴涵合取问题的计算复杂度.pdf) | [Computational Complexity of the Implication–Conjunction Problem](<computational-complexity-en/0949 Computational Complexity of the Implication Conjunction Problem.pdf>) |
| 0950 | [蕴涵指数证明问题的计算复杂度](computational-complexity-zh/蕴涵指数证明问题的计算复杂度.pdf) | [Computational Complexity of Provability with Implication and the Exponential](<computational-complexity-en/0950 1 Formal Problem and Main Results.pdf>) |
| 0955 | [衰老树可达问题的计算复杂度](computational-complexity-zh/衰老树可达问题的计算复杂度.pdf) | [Computational Complexity of Senescent-Tree Reachability](<computational-complexity-en/0955 Computational Complexity of Senescent-Tree Reachability.pdf>) |
| 0962 | [计数证明核验问题的计算复杂度](computational-complexity-zh/计数证明核验问题的计算复杂度.pdf) | [Computational Complexity of Counting-Proof Checking](<computational-complexity-en/0962 1 Main Results and Scope.pdf>) |
| 0963 | [计数迹全称问题的计算复杂度](computational-complexity-zh/计数迹全称问题的计算复杂度.pdf) | [The Computational Complexity of One-Counter Trace Universality](<computational-complexity-en/0963 The Computational Complexity of One-Counter Trace Universality.pdf>) |
| 0964 | [计算树检验问题的计算复杂度](computational-complexity-zh/计算树检验问题的计算复杂度.pdf) | [The Computational Complexity of Computation-Tree Model Checking](<computational-complexity-en/0964 The Computational Complexity of Computation-Tree Model Checking.pdf>) |
| 0980 | [超图总数奇偶问题的计算复杂度](computational-complexity-zh/超图总数奇偶问题的计算复杂度.pdf) | [Computational Complexity of the Total-Parity Problem for Hypergraphs](<computational-complexity-en/0980 Computational Complexity of the Total-Parity Problem for Hypergraphs.pdf>) |
| 0981 | [超图最大偶阶问题的计算复杂度](computational-complexity-zh/超图最大偶阶问题的计算复杂度.pdf) | [Computational Complexity of the Even Maximum Hypergraph Order Problem](<computational-complexity-en/0981 Computational Complexity of the Even Maximum Hypergraph Order Problem.pdf>) |
| 0982 | [超图最大包含问题的计算复杂度](computational-complexity-zh/超图最大包含问题的计算复杂度.pdf) | [The Computational Complexity of Hypergraph Maximum-Family Inclusion](<computational-complexity-en/0982 The Computational Complexity of Hypergraph Maximum-Family Inclusion.pdf>) |
| 0983 | [超图最大同问题的计算复杂度](computational-complexity-zh/超图最大同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Hypergraph Families](<computational-complexity-en/0983 Computational Complexity of Equality of Maximum Hypergraph Families.pdf>) |
| 0984 | [超图最大唯一问题的计算复杂度](computational-complexity-zh/超图最大唯一问题的计算复杂度.pdf) | [The Computational Complexity of Hypergraph Maximum Uniqueness](<computational-complexity-en/0984 The Computational Complexity of Hypergraph Maximum Uniqueness.pdf>) |
| 0985 | [超图最大奇偶问题的计算复杂度](computational-complexity-zh/超图最大奇偶问题的计算复杂度.pdf) | [Computational Complexity of the Maximum-Parity Problem for Hypergraphs](<computational-complexity-en/0985 Computational Complexity of the Maximum-Parity Problem for Hypergraphs.pdf>) |
| 0986 | [超图最大比数问题的计算复杂度](computational-complexity-zh/超图最大比数问题的计算复杂度.pdf) | [Computational Complexity of Comparing Maximum Hypergraph Counts](<computational-complexity-en/0986 Computational Complexity of Comparing Maximum Hypergraph Counts.pdf>) |
| 0987 | [超图最大谱同问题的计算复杂度](computational-complexity-zh/超图最大谱同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Hypergraph Spectra](<computational-complexity-en/0987 Computational Complexity of Equality of Maximum Hypergraph Spectra.pdf>) |
| 0989 | [超图比数问题的计算复杂度](computational-complexity-zh/超图比数问题的计算复杂度.pdf) | [Computational Complexity of the Hypergraph Counting Comparison Problem](<computational-complexity-en/0989 Computational Complexity of the Hypergraph Counting Comparison Problem.pdf>) |
| 0990 | [超图等数问题的计算复杂度](computational-complexity-zh/超图等数问题的计算复杂度.pdf) | [The Computational Complexity of Hypergraph Equinumerosity](<computational-complexity-en/0990 The Computational Complexity of Hypergraph Equinumerosity.pdf>) |
| 0991 | [超图规模谱同问题的计算复杂度](computational-complexity-zh/超图规模谱同问题的计算复杂度.pdf) | [Computational Complexity of Hypergraph Size-Spectrum Equality](<computational-complexity-en/0991 Computational Complexity of Hypergraph Size-Spectrum Equality.pdf>) |
| 0992 | [超图规模谱含问题的计算复杂度](computational-complexity-zh/超图规模谱含问题的计算复杂度.pdf) | [Computational Complexity of Size-Spectrum Inclusion for Hypergraphs](<computational-complexity-en/0992 Computational Complexity of Size-Spectrum Inclusion for Hypergraphs.pdf>) |
| 1010 | [路径比较查询问题的计算复杂度](computational-complexity-zh/路径比较查询问题的计算复杂度.pdf) | [Computational Complexity of Path-Comparison Queries](<computational-complexity-en/1010 Computational Complexity of Path-Comparison Queries.pdf>) |
| 1011 | [轨迹模型检测问题的计算复杂度](computational-complexity-zh/轨迹模型检测问题的计算复杂度.pdf) | [Computational Complexity of Trace Model Checking](<computational-complexity-en/1011 Computational Complexity of Trace Model Checking.pdf>) |
| 1012 | [转移网覆盖问题的计算复杂度](computational-complexity-zh/转移网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Coverability in Transfer Petri Nets](<computational-complexity-en/1012 The Computational Complexity of Coverability in Transfer Petri Nets.pdf>) |
| 1013 | [辅助森林逻辑问题的计算复杂度](computational-complexity-zh/辅助森林逻辑问题的计算复杂度.pdf) | [Computational Complexity of the Auxiliary Forest Logic Problem](<computational-complexity-en/1013 Computational Complexity of the Auxiliary Forest Logic Problem.pdf>) |
| 1047 | [递归轨迹逻辑问题的计算复杂度](computational-complexity-zh/递归轨迹逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Recursive Trace Logic](<computational-complexity-en/1047 The Computational Complexity of Recursive Trace Logic.pdf>) |
| 1055 | [配对函数问题的计算复杂度](computational-complexity-zh/配对函数问题的计算复杂度.pdf) | [Computational Complexity of the Pairing Function Problem](<computational-complexity-en/1055 Computational Complexity of the Pairing Function Problem.pdf>) |
| 1059 | [重置网覆盖问题的计算复杂度](computational-complexity-zh/重置网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Reset-Net Coverability](<computational-complexity-en/1059 The Computational Complexity of Reset-Net Coverability.pdf>) |
| 1061 | [量化时序满足问题的计算复杂度](computational-complexity-zh/量化时序满足问题的计算复杂度.pdf) | [Computational Complexity of Quantified Temporal Satisfiability](<computational-complexity-en/1061 Computational Complexity of Quantified Temporal Satisfiability.pdf>) |
| 1062 | [量化模态满足问题的计算复杂度](computational-complexity-zh/量化模态满足问题的计算复杂度.pdf) | [The Computational Complexity of Quantified Modal Satisfiability](<computational-complexity-en/1062 The Computational Complexity of Quantified Modal Satisfiability.pdf>) |
| 1066 | [间隙紧树问题的计算复杂度](computational-complexity-zh/间隙紧树问题的计算复杂度.pdf) | [The Computational Complexity of the Gap-Tight Tree Problem](<computational-complexity-en/1066 The Computational Complexity of the Gap-Tight Tree Problem.pdf>) |
| 1072 | [限缩查询推理问题的计算复杂度](computational-complexity-zh/限缩查询推理问题的计算复杂度.pdf) | [The Computational Complexity of Circumscribed Query Entailment](<computational-complexity-en/1072 The Computational Complexity of Circumscribed Query Entailment.pdf>) |
| 1078 | [非交换推导问题的计算复杂度](computational-complexity-zh/非交换推导问题的计算复杂度.pdf) | [The Computational Complexity of Noncommutative Deducibility](<computational-complexity-en/1078 The Computational Complexity of Noncommutative Deducibility.pdf>) |
| 1087 | [顶视双卵石问题的计算复杂度](computational-complexity-zh/顶视双卵石问题的计算复杂度.pdf) | [The Computational Complexity of the Top-View Two-Pebble Problem](<computational-complexity-en/1087 The Computational Complexity of the Top-View Two-Pebble Problem.pdf>) |
| 1106 | [高阶布尔量化问题的计算复杂度](computational-complexity-zh/高阶布尔量化问题的计算复杂度.pdf) | [Computational Complexity of Higher-Order Boolean Quantification](<computational-complexity-en/1106 1 Problem parameters and main results.pdf>) |

</details>

<details>
<summary>算法、归约与可计算性（30 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0136 | [万智牌强制残局问题](computational-complexity-zh/万智牌强制残局问题.pdf) | [Forced Endgames in Magic — The Gathering](<computational-complexity-en/0136 Forced Endgames in Magic The Gathering.pdf>) |
| 0141 | [三元齐次停机问题](computational-complexity-zh/三元齐次停机问题.pdf) | [The Homogeneous-Triple Halting Problem](<computational-complexity-en/0141 The Homogeneous-Triple Halting Problem.pdf>) |
| 0161 | [丢番图方程对非递归函数的表示能力](computational-complexity-zh/丢番图方程对非递归函数的表示能力.pdf) | [What Nonrecursive Functions Can Diophantine Equations Represent?](<computational-complexity-en/0161 What Nonrecursive Functions Can Diophantine Equations Represent.pdf>) |
| 0162 | [丢番图方程的图灵完备性](computational-complexity-zh/丢番图方程的图灵完备性.pdf) | [The Turing Completeness of Diophantine Equations](<computational-complexity-en/0162 The Turing Completeness of Diophantine Equations.pdf>) |
| 0163 | [两类极大输出问题](computational-complexity-zh/两类极大输出问题.pdf) | [Two Maximal-Output Problems](<computational-complexity-en/0163 Two Maximal-Output Problems.pdf>) |
| 0229 | [停机概率前缀问题](computational-complexity-zh/停机概率前缀问题.pdf) | [The Halting Probability Prefix Problem](<computational-complexity-en/0229 The Halting Probability Prefix Problem.pdf>) |
| 0281 | [分数表零检验问题](computational-complexity-zh/分数表零检验问题.pdf) | [The Zero-Test Problem for Fraction Tables](<computational-complexity-en/0281 The Zero-Test Problem for Fraction Tables.pdf>) |
| 0284 | [分段递推停机问题](computational-complexity-zh/分段递推停机问题.pdf) | [The Piecewise Recurrence Halting Problem](<computational-complexity-en/0284 The Piecewise Recurrence Halting Problem.pdf>) |
| 0290 | [初等表达式恒等问题](computational-complexity-zh/初等表达式恒等问题.pdf) | [The Identity Problem for Elementary Expressions](<computational-complexity-en/0290 The Identity Problem for Elementary Expressions.pdf>) |
| 0329 | [单调不可计算极限问题](computational-complexity-zh/单调不可计算极限问题.pdf) | [The Problem of Noncomputable Monotone Limits](<computational-complexity-en/0329 The Problem of Noncomputable Monotone Limits.pdf>) |
| 0335 | [压缩子序列问题](computational-complexity-zh/压缩子序列问题.pdf) | [The Compressed Subsequence Problem](<computational-complexity-en/0335 The Compressed Subsequence Problem.pdf>) |
| 0336 | [压缩连续匹配问题](computational-complexity-zh/压缩连续匹配问题.pdf) | [Compressed Substring Matching](<computational-complexity-en/0336 Compressed Substring Matching.pdf>) |
| 0412 | [圆周率跳位提取问题](computational-complexity-zh/圆周率跳位提取问题.pdf) | [The Problem of Extracting Distant Digits of Pi](<computational-complexity-en/0412 The Problem of Extracting Distant Digits of Pi.pdf>) |
| 0499 | [巨型幂积比较问题](computational-complexity-zh/巨型幂积比较问题.pdf) | [Comparing Huge Products of Powers](<computational-complexity-en/0499 Comparing Huge Products of Powers.pdf>) |
| 0510 | [幂塔求余分解问题](computational-complexity-zh/幂塔求余分解问题.pdf) | [Extracting Square Factors with Modular Power Towers](<computational-complexity-en/0510 Extracting Square Factors with Modular Power Towers.pdf>) |
| 0511 | [幂电路的比较问题](computational-complexity-zh/幂电路的比较问题.pdf) | [Comparing Power Circuits](<computational-complexity-en/0511 Comparing Power Circuits.pdf>) |
| 0586 | [指数恒等式判定问题](computational-complexity-zh/指数恒等式判定问题.pdf) | [The Exponential Identity Decision Problem](<computational-complexity-en/0586 The Exponential Identity Decision Problem.pdf>) |
| 0597 | [描述开销判据问题](computational-complexity-zh/描述开销判据问题.pdf) | [The Description Overhead Criterion](<computational-complexity-en/0597 The Description Overhead Criterion.pdf>) |
| 0605 | [数位奇偶换底问题](computational-complexity-zh/数位奇偶换底问题.pdf) | [Digit-Sum Parity under Change of Base](<computational-complexity-en/0605 Digit-Sum Parity under Change of Base.pdf>) |
| 0607 | [数对齐次避锥问题](computational-complexity-zh/数对齐次避锥问题.pdf) | [The Cone-Avoidance Problem for Homogeneous Sets of Pairs](<computational-complexity-en/0607 The Cone-Avoidance Problem for Homogeneous Sets of Pairs.pdf>) |
| 0628 | [方块描述复杂性问题](computational-complexity-zh/方块描述复杂性问题.pdf) | [The Description Complexity of Square Tile Patterns](<computational-complexity-en/0628 The Description Complexity of Square Tile Patterns.pdf>) |
| 0630 | [方程参数奇偶问题](computational-complexity-zh/方程参数奇偶问题.pdf) | [The Equation Parameter Parity Problem](<computational-complexity-en/0630 The Equation Parameter Parity Problem.pdf>) |
| 0650 | [无限棋有限步杀问题](computational-complexity-zh/无限棋有限步杀问题.pdf) | [The Mate-in-n Problem in Infinite Chess](<computational-complexity-en/0650 The Mate-in-n Problem in Infinite Chess.pdf>) |
| 0669 | [最小禁图去重问题](computational-complexity-zh/最小禁图去重问题.pdf) | [Deduplicating Minimal Forbidden Minors](<computational-complexity-en/0669 Deduplicating Minimal Forbidden Minors.pdf>) |
| 0762 | [棋局超算术对手问题](computational-complexity-zh/棋局超算术对手问题.pdf) | [The Problem of Hyperarithmetical Opponents in Infinite Chess](<computational-complexity-en/0762 The Problem of Hyperarithmetical Opponents in Infinite Chess.pdf>) |
| 0792 | [沙堆单点崩塌问题](computational-complexity-zh/沙堆单点崩塌问题.pdf) | [The Single-Site Toppling Problem for Sandpiles](<computational-complexity-en/0792 The Single-Site Toppling Problem for Sandpiles.pdf>) |
| 0828 | [生命游戏逆步问题](computational-complexity-zh/生命游戏逆步问题.pdf) | [The One-Step Preimage Problem in the Game of Life](<computational-complexity-en/0828 The One-Step Preimage Problem in the Game of Life.pdf>) |
| 0869 | [禁图停机计数问题](computational-complexity-zh/禁图停机计数问题.pdf) | [The Forbidden-Graph Halting Count Problem](<computational-complexity-en/0869 The Forbidden-Graph Halting Count Problem.pdf>) |
| 0870 | [禁图清单不可求问题](computational-complexity-zh/禁图清单不可求问题.pdf) | [The Noncomputability of Extracting Excluded-Minor Lists](<computational-complexity-en/0870 The Noncomputability of Extracting Excluded-Minor Lists.pdf>) |
| 1143 | [Laver表迭代阈值与大基数阶数的对角下界](computational-complexity-zh/Laver表迭代阈值与大基数阶数的对角下界.pdf) | [Diagonal Lower Bounds for Iterated Laver Thresholds](computational-complexity-en/Diagonal_Lower_Bounds_for_Iterated_Laver_Thresholds.pdf) |

</details>

### 记号良序性

<details>
<summary>良序证明、良基展开与良序初段（41 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0017 | [BEAF的良定义扩展](well-orderness-zh/BEAF的良定义扩展.pdf) | [BEAF beyond ε₀](<well-orderness-en/0017 BEAF beyond.pdf>) |
| 0024 | [BOCF序数记号](well-orderness-zh/BOCF序数记号.pdf) | [Recursive Ordinal Notations for the Extended Buchholz Collapsing Function up to EBO](<well-orderness-en/0024 Recursive Ordinal Notations for the Extended Buchholz Collapsing Function up to EBO.pdf>) |
| 0048 | [Hyper-E记号的良序性](well-orderness-zh/Hyper-E记号的良序性.pdf) | [Well-Foundedness and Separator Ordinals in Hyper-E Notation](<well-orderness-en/0048 Well-Foundedness and Separator Ordinals in Hyper-E Notation.pdf>) |
| 0068 | [MOCF序数记号](well-orderness-zh/MOCF序数记号.pdf) | [A Recursive Ordinal Notation for Madore's Collapsing Function with Ordinal Indices](<well-orderness-en/0068 A Recursive Ordinal Notation for Madore s Collapsing Function with Ordinal Indices.pdf>) |
| 0093 | [Skolem指数函数的良序型](well-orderness-zh/Skolem指数函数的良序型.pdf) | [The Well-Order Type of Skolem's Exponential Functions](<well-orderness-en/0093 The Well-Order Type of Skolem s Exponential Functions.pdf>) |
| 0123 | [ω次幂跳跃法序数超运算](well-orderness-zh/ω次幂跳跃法序数超运算.pdf) | [Ordinal Hyperoperations by the Power-ω Method](<well-orderness-en/0123 Ordinal Hyperoperations by the Power- omega Method Construction Limits and Well-Ordering.pdf>) |
| 0126 | [一元序数串记号](well-orderness-zh/一元序数串记号.pdf) | [Unary Ordinal Strings](<well-orderness-en/0126 Unary Ordinal Strings.pdf>) |
| 0175 | [乘ω法序数超运算](well-orderness-zh/乘ω法序数超运算.pdf) | [The ×ω Method for Ordinal Hyperoperations](<well-orderness-en/0175 The times omega Ordinal Hyperoperations Construction Limits and Well-Ordering.pdf>) |
| 0176 | [乘二法序数超运算](well-orderness-zh/乘二法序数超运算.pdf) | [The ×2 Method for Ordinal Hyperoperations](<well-orderness-en/0176 The 2 Method for Ordinal Hyperoperations Construction Limits and Well-Ordering.pdf>) |
| 0180 | [二元最小折叠记号](well-orderness-zh/二元最小折叠记号.pdf) | [A Minimal Binary Collapsing Notation](<well-orderness-en/0180 A Minimal Binary Collapsing Notation.pdf>) |
| 0191 | [二重四阶跳跃法序数超运算](well-orderness-zh/二重四阶跳跃法序数超运算.pdf) | [Ordinal Hyperoperations by the x ↦ xˣ Method](<well-orderness-en/0191 Ordinal Hyperoperations by the 2 Method Construction Limits and Well-Ordering.pdf>) |
| 0259 | [函子阿克曼项记号](well-orderness-zh/函子阿克曼项记号.pdf) | [Functorial Ackermann Term Notation](<well-orderness-en/0259 Functorial Ackermann Term Notation.pdf>) |
| 0273 | [分层折叠不动点记号](well-orderness-zh/分层折叠不动点记号.pdf) | [Layered Collapsing Fixed-Point Notation](<well-orderness-en/0273 Layered Collapsing Fixed-Point Notation.pdf>) |
| 0297 | [加ω法序数超运算](well-orderness-zh/加ω法序数超运算.pdf) | [The +ω Method for Ordinal Hyperoperations](<well-orderness-en/0297 The omega Method for Ordinal Hyperoperations Construction Limits and Well-Ordering.pdf>) |
| 0298 | [加一法序数超运算](well-orderness-zh/加一法序数超运算.pdf) | [The +1 Method for Ordinal Hyperoperations](<well-orderness-en/0298 1 Ordinal Hyperoperations Construction Limits and Well-Ordering.pdf>) |
| 0515 | [平方跳跃法序数超运算](well-orderness-zh/平方跳跃法序数超运算.pdf) | [Ordinal Hyperoperations by the Squaring Method](<well-orderness-en/0515 Ordinal Hyperoperations by the Squaring Method Construction Limits and Well-ordering.pdf>) |
| 0594 | [换底反推良序问题](well-orderness-zh/换底反推良序问题.pdf) | [The Converse Well-Ordering Problem for Base Change](<well-orderness-en/0594 The Converse Well-Ordering Problem for Base Change.pdf>) |
| 0626 | [斯科伦函数序型问题](well-orderness-zh/斯科伦函数序型问题.pdf) | [The Order Type of Skolem Functions](<well-orderness-en/0626 The Order Type of Skolem Functions.pdf>) |
| 0783 | [正规函子导数记号](well-orderness-zh/正规函子导数记号.pdf) | [Derivative Notation for Normal Functors](<well-orderness-en/0783 Derivative Notation for Normal Functors.pdf>) |
| 0829 | [用PoR方法证明1-Y序列良序](well-orderness-zh/用PoR方法证明1-Y序列良序.pdf) | [A Proof of the Well-Ordering of 1-Y Sequences Using Patterns of Resemblance](<well-orderness-en/0829 A Proof of the Well-Ordering of 1-Y Sequences Using Patterns of Resemblance.pdf>) |
| 0830 | [用PoR方法证明BMS良序](well-orderness-zh/用PoR方法证明BMS良序.pdf) | [A Proof of the Well-Orderedness of the Bashicu Matrix System via Multilevel Patterns of Resemblance](<well-orderness-en/0830 A Proof of the Well-Orderedness of the Bashicu Matrix System via Multilevel Patterns of .pdf>) |
| 0831 | [用PoR方法证明BTBMS良序](well-orderness-zh/用PoR方法证明BTBMS良序.pdf) | [Proving Well-Ordering of BTBMS Using Generalized Patterns of Resemblance](<well-orderness-en/0831 Proving Well-Ordering of BTBMS Using Generalized Patterns of Resemblance.pdf>) |
| 0832 | [用PoR方法证明ω-Y序列良序](well-orderness-zh/用PoR方法证明ω-Y序列良序.pdf) | [Proving Well-Ordering for Weak-Magma ω-Y Sequences via Generalized Patterns of Resemblance](<well-orderness-en/0832 Proving Well-Ordering for Weak-Magma omega -Y Sequences via Generalized Patterns of Rese.pdf>) |
| 0939 | [自治括号演算记号](well-orderness-zh/自治括号演算记号.pdf) | [Notation in the Autonomous Bracket Calculus](<well-orderness-en/0939 Notation in the Autonomous Bracket Calculus.pdf>) |
| 1035 | [逆换底终点记号](well-orderness-zh/逆换底终点记号.pdf) | [Notation for the Inverse Base-Change Endpoint](<well-orderness-en/1035 Notation for the Inverse Base-Change Endpoint.pdf>) |
| 1082 | [非递归BMS的定义](well-orderness-zh/非递归BMS的定义.pdf) | [A Rigorous Definition of Nonrecursive BMS](<well-orderness-en/1082 1 Problem and basic conventions.pdf>) |
| 1144 | [omega-Y三种magma的极限相同](well-orderness-zh/omega-Y三种magma的极限相同.pdf) | [Equality of the Limit Order Types of the Three Magma Variants of the ω-Y Sequence](<well-orderness-en/Equality of the Three Omega-Y Magma Limits.pdf>) |
| 1185 | [Sω平方DBMS原码所有成功轨迹的良基性](well-orderness-zh/Sω平方DBMS原码所有成功轨迹的良基性.pdf) | [Sω²DBMS - Well-Foundedness of All Successful Native Expansions](<well-orderness-en/Sω²DBMS - Well-Foundedness of All Successful Native Expansions.pdf>) |
| 1189 | [1MN的良序性](well-orderness-zh/1MN的良序性.pdf) | [The Well-Orderedness of 1MN](<well-orderness-en/The Well-Orderedness of 1MN.pdf>) |
| 1190 | [S1DBMS的良序性](well-orderness-zh/S1DBMS的良序性.pdf) | [The Well-Orderedness of S1DBMS](<well-orderness-en/The Well-Orderedness of S1DBMS.pdf>) |
| 1191 | [Sε₀DBMS的良序性](well-orderness-zh/Sε₀DBMS的良序性.pdf) | [The Well-Orderedness of Sε₀DBMS](<well-orderness-en/The Well-Orderedness of Sε₀DBMS.pdf>) |
| 1192 | [Sω加一DBMS的良序性](well-orderness-zh/Sω加一DBMS的良序性.pdf) | [The Well-Orderedness of Sω+1DBMS](<well-orderness-en/The Well-Orderedness of Sω+1DBMS.pdf>) |
| 1193 | [SωDBMS v1的良序性](<well-orderness-zh/SωDBMS v1的良序性.pdf>) | [The Well-Orderedness of SωDBMS v1](<well-orderness-en/The Well-Orderedness of SωDBMS v1.pdf>) |
| 1194 | [SωDBMS v2的良序性](<well-orderness-zh/SωDBMS v2的良序性.pdf>) | [The Well-Orderedness of SωDBMS v2](<well-orderness-en/The Well-Orderedness of SωDBMS v2.pdf>) |
| 1195 | [SωDBMS v3的良序性](<well-orderness-zh/SωDBMS v3的良序性.pdf>) | [The Well-Orderedness of SωDBMS v3](<well-orderness-en/The Well-Orderedness of SωDBMS v3.pdf>) |
| 1196 | [TSωDBMS标准数学规则的良序性](well-orderness-zh/TSωDBMS标准数学规则的良序性.pdf) | [The Well-Orderedness of TSωDBMS](<well-orderness-en/The Well-Orderedness of TSωDBMS.pdf>) |
| 1197 | [弱岩浆ω-Y的良序性](well-orderness-zh/弱岩浆ω-Y的良序性.pdf) | [The Well-Orderedness of Weak-Magma ω-Y](<well-orderness-en/The Well-Orderedness of Weak-Magma ω-Y.pdf>) |
| 1199 | [BSM的最大良序初段及其BMS表示](well-orderness-zh/BSM的最大良序初段及其BMS表示.pdf) | [The Maximal Well Ordered Initial Segment of BSM](well-orderness-en/The_Maximal_Well_Ordered_Initial_Segment_of_BSM.pdf) |
| 1201 | [Sω乘二DBMS原生成功标准域的良序性](well-orderness-zh/Sω乘二DBMS原生成功标准域的良序性.pdf) | [Well-Orderedness of the Native Successful Standard Domain of Sω·2DBMS](<well-orderness-en/Well-Orderedness of the Native Successful Standard Domain of Sω·2DBMS.pdf>) |
| 1207 | [ε₀MN 与 strong ε₀MN 的全标准域良序性](well-orderness-zh/两版ε₀MN全标准域的良序性.pdf) | [Well-Ordering of the Full Standard Domains of ε₀MN and Strong ε₀MN](well-orderness-en/Epsilon0MN_Full_Domains.pdf) |
| 2231 | [BT2SS 的精确序型与三行 Bashicu 矩阵](well-orderness-zh/BT2SS的精确序型与三行Bashicu矩阵.pdf) | [The Exact Order Type of BT2SS and Three-Row Bashicu Matrices](well-orderness-en/03_BT2SS_and_Three_Row_Bashicu_Matrices.pdf) |

</details>

<details>
<summary>无穷降链、不终止与不总性反例（29 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0097 | [SMON是非良序的](well-orderness-zh/SMON是非良序的.pdf) | [An Infinite Descending Chain of Standard SMON v3 Expressions and a Contradiction in the Ordinal Assignment](<well-orderness-en/0097 An Infinite Descending Chain of Standard SMON v3 Expressions and a Contradiction in the .pdf>) |
| 1113 | [Sω·2DBMS不完全性的标准反例](well-orderness-zh/Sω·2DBMS不完全性的标准反例.pdf) | [A Genuine Standard-Term Counterexample to Totality in Sω·2DBMS](<well-orderness-en/A Genuine Standard-Term Counterexample to Totality in Sω·2DBMS.pdf>) |
| 1114 | [Sω平方DBMS原码不总性的九列反例](well-orderness-zh/Sω平方DBMS原码不总性的九列反例.pdf) | [A Nine-Column Counterexample to Totality in Sω²DBMS](<well-orderness-en/A Nine-Column Counterexample to Totality in Sω²DBMS.pdf>) |
| 1115 | [ωMN的无穷降链](well-orderness-zh/ωMN的无穷降链.pdf) | [A Short Descending Chain in ωMN](<well-orderness-en/A Short Descending Chain in ωMN.pdf>) |
| 1117 | [Astral ω·2MN的无穷降链](<well-orderness-zh/Astral ω·2MN的无穷降链.pdf>) | [An Infinite Descending Chain in Astral ω·2MN](<well-orderness-en/An Infinite Descending Chain in Astral ω·2MN.pdf>) |
| 1118 | [Aω·2MN2的无穷降链](well-orderness-zh/Aω·2MN2的无穷降链.pdf) | [An Infinite Descending Chain in Aω·2MN2](<well-orderness-en/An Infinite Descending Chain in Aω·2MN2.pdf>) |
| 1119 | [Aω·2MN3的无穷降链](well-orderness-zh/Aω·2MN3的无穷降链.pdf) | [An Infinite Descending Chain in Aω·2MN3](<well-orderness-en/An Infinite Descending Chain in Aω·2MN3.pdf>) |
| 1120 | [Dω·2MN的无穷降链](well-orderness-zh/Dω·2MN的无穷降链.pdf) | [An Infinite Descending Chain in Dω·2MN](<well-orderness-en/An Infinite Descending Chain in Dω·2MN.pdf>) |
| 1121 | [Full ω·2MN的无穷降链](<well-orderness-zh/Full ω·2MN的无穷降链.pdf>) | [An Infinite Descending Chain in Full ω·2MN](<well-orderness-en/An Infinite Descending Chain in Full ω·2MN.pdf>) |
| 1122 | [SSS_Hydra的无穷降链](well-orderness-zh/SSS_Hydra的无穷降链.pdf) | [An Infinite Descending Chain in SSS Hydra](<well-orderness-en/An Infinite Descending Chain in SSS Hydra.pdf>) |
| 1123 | [Transfinite Dω^ωMN的无穷降链](<well-orderness-zh/Transfinite Dω%5EωMN的无穷降链.pdf>) | [An Infinite Descending Chain in Transfinite Dω^ωMN](<well-orderness-en/An Infinite Descending Chain in Transfinite Dω%5EωMN.pdf>) |
| 1124 | [TωMN的无穷降链](well-orderness-zh/TωMN的无穷降链.pdf) | [An Infinite Descending Chain in TωMN](<well-orderness-en/An Infinite Descending Chain in TωMN.pdf>) |
| 1125 | [UP1DBMS的无穷降链](well-orderness-zh/UP1DBMS的无穷降链.pdf) | [An Infinite Descending Chain in UP1DBMS](<well-orderness-en/An Infinite Descending Chain in UP1DBMS.pdf>) |
| 1126 | [UP1MN的无穷降链](well-orderness-zh/UP1MN的无穷降链.pdf) | [An Infinite Descending Chain in UP1MN](<well-orderness-en/An Infinite Descending Chain in UP1MN.pdf>) |
| 1127 | [UP2DBMS v1B+的无穷降链](<well-orderness-zh/UP2DBMS v1B+的无穷降链.pdf>) | [An Infinite Descending Chain in UP2DBMS v1B+](<well-orderness-en/An Infinite Descending Chain in UP2DBMS v1B+.pdf>) |
| 1128 | [UP2DBMS v1C的无穷降链](<well-orderness-zh/UP2DBMS v1C的无穷降链.pdf>) | [An Infinite Descending Chain in UP2DBMS v1C](<well-orderness-en/An Infinite Descending Chain in UP2DBMS v1C.pdf>) |
| 1129 | [UP2DBMS v2的无穷降链](<well-orderness-zh/UP2DBMS v2的无穷降链.pdf>) | [An Infinite Descending Chain in UP2DBMS v2](<well-orderness-en/An Infinite Descending Chain in UP2DBMS v2.pdf>) |
| 1130 | [UP2DBMS v2C的无穷降链](<well-orderness-zh/UP2DBMS v2C的无穷降链.pdf>) | [An Infinite Descending Chain in UP2DBMS v2C](<well-orderness-en/An Infinite Descending Chain in UP2DBMS v2C.pdf>) |
| 1131 | [UP2MN v1A的无穷降链](<well-orderness-zh/UP2MN v1A的无穷降链.pdf>) | [An Infinite Descending Chain in UP2MN v1A](<well-orderness-en/An Infinite Descending Chain in UP2MN v1A.pdf>) |
| 1132 | [UP2MN v1B+的无穷降链](<well-orderness-zh/UP2MN v1B+的无穷降链.pdf>) | [An Infinite Descending Chain in UP2MN v1B+](<well-orderness-en/An Infinite Descending Chain in UP2MN v1B+.pdf>) |
| 1133 | [UP2MN v1B的无穷降链](<well-orderness-zh/UP2MN v1B的无穷降链.pdf>) | [An Infinite Descending Chain in UP2MN v1B](<well-orderness-en/An Infinite Descending Chain in UP2MN v1B.pdf>) |
| 1134 | [弱Aω·2MN2的无穷降链](well-orderness-zh/弱Aω·2MN2的无穷降链.pdf) | [An Infinite Descending Chain in Weak Aω·2MN2](<well-orderness-en/An Infinite Descending Chain in Weak Aω·2MN2.pdf>) |
| 1135 | [弱Aω·2MN3的无穷降链](well-orderness-zh/弱Aω·2MN3的无穷降链.pdf) | [An Infinite Descending Chain in Weak Aω·2MN3](<well-orderness-en/An Infinite Descending Chain in Weak Aω·2MN3.pdf>) |
| 1136 | [受限传递九头蛇的一条无穷演化](well-orderness-zh/受限传递九头蛇的一条无穷演化.pdf) | [An Infinite Evolution of the Restricted-Transfer Hydra](<well-orderness-en/An Infinite Evolution of the Restricted-Transfer Hydra.pdf>) |
| 1141 | [BωMN的无穷降链](well-orderness-zh/BωMN的无穷降链.pdf) | [An Infinite Descending Chain in BωMN](well-orderness-en/BomegaMN_Infinite_Descending_Chain.pdf) |
| 1186 | [X-Y序列的非良序性](well-orderness-zh/X-Y序列的非良序性.pdf) | [The Non-Well-Orderedness of the X-Y Sequence](<well-orderness-en/The Non-Well-Orderedness of the X-Y Sequence.pdf>) |
| 1200 | [UPMS三种记号标准式的无穷降链](well-orderness-zh/UPMS三种记号标准式的无穷降链.pdf) | [UPMS Infinite Descending Chains](well-orderness-en/UPMS_Infinite_Descending_Chains.pdf) |
| 1205 | [UP2DBMS v1 的无穷降链](<well-orderness-zh/UP2DBMS v1的无穷降链.pdf>) | [An Infinite Descending Chain in UP2DBMS v1](well-orderness-en/UP2DBMS_v1_Descending_Chain.pdf) |
| 1206 | [UP2DBMS-v1 从注册 Limit 出发的纯短规则无穷降链](well-orderness-zh/UP2DBMS-v1纯短规则的无穷降链.pdf) | [An Infinite Descending Chain from the Registered Limit Using Only the Short Rule in UP2DBMS v1](well-orderness-en/UP2DBMS_v1_Short_Rule.pdf) |

</details>

#### 递归序数记号研究

本组按原清单的 0001–0597 排列。原序号对应文件名前四位，索引号对应仓库中的论文。标题链接到中文 PDF，右栏链接到英文版。文稿包括良序证明、无穷降链、定义缺口及不同版本的比较。

其中 591 对编入索引 1210–1800。下列 6 对沿用已有文件和索引号。

原序号 | 索引号 | 中文 | English
--- | --- | --- | ---
0224 | 1124 | [TωMN的无穷降链](well-orderness-zh/TωMN的无穷降链.pdf) | [An Infinite Descending Chain in TωMN](<well-orderness-en/An Infinite Descending Chain in TωMN.pdf>)
0225 | 1120 | [Dω·2MN的无穷降链](well-orderness-zh/Dω·2MN的无穷降链.pdf) | [An Infinite Descending Chain in Dω·2MN](<well-orderness-en/An Infinite Descending Chain in Dω·2MN.pdf>)
0226 | 1117 | [Astral ω·2MN的无穷降链](<well-orderness-zh/Astral ω·2MN的无穷降链.pdf>) | [An Infinite Descending Chain in Astral ω·2MN](<well-orderness-en/An Infinite Descending Chain in Astral ω·2MN.pdf>)
0227 | 1123 | [Transfinite Dω^ωMN的无穷降链](<well-orderness-zh/Transfinite Dω^ωMN的无穷降链.pdf>) | [An Infinite Descending Chain in Transfinite Dω^ωMN](<well-orderness-en/An Infinite Descending Chain in Transfinite Dω^ωMN.pdf>)
0260 | 1186 | [X-Y序列的非良序性](well-orderness-zh/X-Y序列的非良序性.pdf) | [The Non-Well-Orderedness of the X-Y Sequence](<well-orderness-en/The Non-Well-Orderedness of the X-Y Sequence.pdf>)
0309 | 1141 | [BωMN 默认基本列可达域中的无穷严格降链](well-orderness-zh/BωMN的无穷降链.pdf) | [An Infinite Strictly Descending Chain of BωMN Terms Reachable by the Default Fundamental Sequences](well-orderness-en/BomegaMN_Infinite_Descending_Chain.pdf)

<details>
<summary>序数折叠函数（一） · 原序号 0001–0090（90 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1210|0001|[UNOCF 原始版的基本列非唯一性与定义边界](<well-orderness-zh/0001-OCF-0001-UNOCF 原始版的基本列非唯一性与定义边界.pdf>)|[EN](<well-orderness-en/0001-OCF-0001-Nonuniqueness of fundamental sequences in the original UNOCF.pdf>)
1211|0002|[NIECF 超限有限下标版的比较降链与全合法单步](<well-orderness-zh/0002-OCF-0005-NIECF 超限有限下标版的比较降链与全合法单步.pdf>)|[EN](<well-orderness-en/0002-OCF-0005-Comparison descent and total legitimate single steps in NIECF Up to Ωω.pdf>)
1212|0003|[Pbot 扩展Buchholz正式词的全标准良序与真实可达](<well-orderness-zh/0003-OCF-0007-Pbot 扩展Buchholz正式词的全标准良序与真实可达.pdf>)|[EN](<well-orderness-en/0003-OCF-0007-Full standard well-ordering and genuine reachability of Pbot’s extended Buchholz formal notation.pdf>)
1213|0004|[Pbot 弱扩展Buchholz正规域良序与原G₂非终止](<well-orderness-zh/0004-OCF-0008-Pbot 弱扩展Buchholz正规域良序与原G₂非终止.pdf>)|[EN](<well-orderness-en/0004-OCF-0008-Well-ordering of Pbot’s weak extended Buchholz normal domain and nontermination of original G₂.pdf>)
1214|0005|[Hyp cos 弱Mahlo折叠的原零种子全ψ退化](<well-orderness-zh/0005-OCF-0010-Hyp cos 弱Mahlo折叠的原零种子全ψ退化.pdf>)|[EN](<well-orderness-en/0005-OCF-0010-Complete ordinary psi zero-seed degeneration in Hyp cos’s weak-Mahlo collapse.pdf>)
1215|0006|[CatIsFluffy M OCF 的弱Mahlo初值冲突](<well-orderness-zh/0006-OCF-0011-CatIsFluffy M OCF 的弱Mahlo初值冲突.pdf>)|[EN](<well-orderness-en/0006-OCF-0011-Low initial-value failure in CatIsFluffy’s M OCF.pdf>)
1216|0007|[CatIsFluffy K OCF 原等级定义的重叠与同级依赖](<well-orderness-zh/0007-OCF-0012-CatIsFluffy K OCF 原等级定义的重叠与同级依赖.pdf>)|[EN](<well-orderness-en/0007-OCF-0012-Overlapping grade definitions and same-stage dependency in CatIsFluffy’s K OCF.pdf>)
1217|0008|[Pbot 的 BMOCF 初始生成项的字面定义缺口](<well-orderness-zh/0008-OCF-0018-Pbot 的 BMOCF 初始生成项的字面定义缺口.pdf>)|[EN](<well-orderness-en/0008-OCF-0018-Literal definitional omissions at the initial terms of Pbot's BMOCF.pdf>)
1218|0009|[STON 第一版的标准前驱与展开定义缺口](<well-orderness-zh/0009-OCF-0023-STON 第一版的标准前驱与展开定义缺口.pdf>)|[EN](<well-orderness-en/0009-OCF-0023-Failure of the predecessor and expansion definitions in the original STON.pdf>)
1219|0010|[中文 Wiki BOCF 固定4943版的第一可数极限传播缺枝](<well-orderness-zh/0010-OCF-0027-中文 Wiki BOCF 固定4943版的第一可数极限传播缺枝.pdf>)|[EN](<well-orderness-en/0010-OCF-0027-A missing countable-limit propagation case in Chinese Wiki BOCF revision 4943.pdf>)
1220|0011|[单 Ω MOCF 的递归正规形与良序性](<well-orderness-zh/0011-OCF-0028-单 Ω MOCF 的递归正规形与良序性.pdf>)|[EN](<well-orderness-en/0011-OCF-0028-Recursive normal forms and well-ordering of single-Omega MOCF.pdf>)
1221|0012|[中文原MOCF自然数下标基本列的共尾矛盾与最小修读](well-orderness-zh/0012-OCF-0029-中文原MOCF自然数下标基本列的共尾矛盾与最小修读.pdf)|[EN](<well-orderness-en/0012-OCF-0029-A cofinality contradiction and minimal local correction in the natural-index MOCF.pdf>)
1222|0013|[中文原MOCF序数下标基本列的自由变量与缺失极限枝](well-orderness-zh/0013-OCF-0139-中文原MOCF序数下标基本列的自由变量与缺失极限枝.pdf)|[EN](<well-orderness-en/0013-OCF-0139-Free variables and the missing limit-index branch in the ordinal-index MOCF.pdf>)
1223|0014|[Stegert 2010 原 T(Ξ) 反射折叠记号的条件递归良序](<well-orderness-zh/0014-OCF-0141-Stegert 2010 原 T(Ξ) 反射折叠记号的条件递归良序.pdf>)|[EN](<well-orderness-en/0014-OCF-0141-Conditional recursive well-ordering of Stegert's 2010 reflection-collapsing notation T(Ξ).pdf>)
1224|0015|[Stegert 2010 原 T(Υ) 稳定性折叠记号的条件递归良序](<well-orderness-zh/0015-OCF-0142-Stegert 2010 原 T(Υ) 稳定性折叠记号的条件递归良序.pdf>)|[EN](<well-orderness-en/0015-OCF-0142-Conditional recursive well-ordering of Stegert’s original 2010 stability notation T(Υ).pdf>)
1225|0016|[Duchhardt 2008 原始稀薄算子折叠记号的条件良序](<well-orderness-zh/0016-OCF-0143-Duchhardt 2008 原始稀薄算子折叠记号的条件良序.pdf>)|[EN](<well-orderness-en/0016-OCF-0143-Conditional well-ordering of Duchhardt's original 2008 thinning-operator notation.pdf>)
1226|0017|[Jäger 1984 原始ρ不可达折叠的递归良序](<well-orderness-zh/0017-OCF-0144-Jäger 1984 原始ρ不可达折叠的递归良序.pdf>)|[EN](<well-orderness-en/0017-OCF-0144-Recursive well-ordering of Jäger's original 1984 rho-inaccessible collapsing notation.pdf>)
1227|0018|[C7X Bachmann ψ 原比较的标准项自回调](<well-orderness-zh/0018-OCF-0146-C7X Bachmann ψ 原比较的标准项自回调.pdf>)|[EN](<well-orderness-en/0018-OCF-0146-A self-calling comparison at standard terms in C7X's Bachmann ψ notation.pdf>)
1228|0019|[Binary198 Successor Cake 原始标准比较的缺分支](<well-orderness-zh/0019-OCF-0151-Binary198 Successor Cake 原始标准比较的缺分支.pdf>)|[EN](<well-orderness-en/0019-OCF-0151-A missing comparison branch for standard terms in Binary198's Successor Cake notation.pdf>)
1229|0020|[Pbot 忠诚折叠函数的语义良基与首层精确校准](<well-orderness-zh/0020-OCF-0153-Pbot 忠诚折叠函数的语义良基与首层精确校准.pdf>)|[EN](<well-orderness-en/0020-OCF-0153-Semantic well-foundedness and exact initial calibration of Pbot's Loyalty Collapsing Function.pdf>)
1230|0021|[TrialPurpleCube 折叠 φ 初稿的闭包与低值冲突](<well-orderness-zh/0021-OCF-0156-TrialPurpleCube 折叠 φ 初稿的闭包与低值冲突.pdf>)|[EN](<well-orderness-en/0021-OCF-0156-Closure and initial-value inconsistencies in TrialPurpleCube's collapsing phi.pdf>)
1231|0022|[Pbot 三函数原作者日文及固定英译的自由变量勘误与全基础递归](<well-orderness-zh/0022-OCF-0161-Pbot 三函数原作者日文及固定英译的自由变量勘误与全基础递归.pdf>)|[EN](<well-orderness-en/0022-OCF-0161-Binding corrections and total basic recursion in Pbot's original Japanese Three function and fixed E.pdf>)
1232|0023|[Hyp cos 弱紧致折叠：语义良基、对角饱和与平台精确公式](<well-orderness-zh/0023-OCF-0163-Hyp cos 弱紧致折叠：语义良基、对角饱和与平台精确公式.pdf>)|[EN](<well-orderness-en/0023-OCF-0163-Hyp cos's weakly compact collapse- semantic well-foundedness, diagonal saturation and exact plateaus.pdf>)
1233|0024|[经典 ε 函数有限表达式的递归正规良序](<well-orderness-zh/0024-OCF-0221-经典 ε 函数有限表达式的递归正规良序.pdf>)|[EN](<well-orderness-en/0024-OCF-0221-Recursive well-ordering of finite expressions with the classical epsilon function.pdf>)
1234|0025|[经典 ζ 函数有限表达式的递归正规良序](<well-orderness-zh/0025-OCF-0222-经典 ζ 函数有限表达式的递归正规良序.pdf>)|[EN](<well-orderness-en/0025-OCF-0222-Recursive well-ordering of finite expressions with the classical zeta function.pdf>)
1235|0026|[经典 η 函数有限表达式的递归正规良序](<well-orderness-zh/0026-OCF-0223-经典 η 函数有限表达式的递归正规良序.pdf>)|[EN](<well-orderness-en/0026-OCF-0223-Recursive well-ordering of finite expressions with the classical eta function.pdf>)
1236|0027|[经典 Γ 函数有限表达式的递归正规良序](<well-orderness-zh/0027-OCF-0224-经典 Γ 函数有限表达式的递归正规良序.pdf>)|[EN](<well-orderness-en/0027-OCF-0224-Recursive well-ordering of finite expressions with the classical Gamma function.pdf>)
1237|0028|[Deedlit11 第二篇单Ω ψ 的递归正规解释与语义范围](<well-orderness-zh/0028-OCF-0225-Deedlit11 第二篇单Ω ψ 的递归正规解释与语义范围.pdf>)|[EN](<well-orderness-en/0028-OCF-0225-Recursive normal interpretation and semantic scope of Deedlit11's second single-Omega psi system.pdf>)
1238|0029|[Fejfo 扩展 Veblen 原比较的自由变量](<well-orderness-zh/0029-OCF-0232-Fejfo 扩展 Veblen 原比较的自由变量.pdf>)|[EN](<well-orderness-en/0029-OCF-0232-Free variables in Fejfo's original extended Veblen comparison.pdf>)
1239|0030|[多维 Veblen 原始形式比较的自环反例](<well-orderness-zh/0030-OCF-0256-多维 Veblen 原始形式比较的自环反例.pdf>)|[EN](<well-orderness-en/0030-OCF-0256-A self-loop in the original formal comparison for multidimensional Veblen terms.pdf>)
1240|0031|[经典大 Veblen 序数的 θ 有限树标准良序](<well-orderness-zh/0031-OCF-0257-经典大 Veblen 序数的 θ 有限树标准良序.pdf>)|[EN](<well-orderness-en/0031-OCF-0257-A well-order of finite standard theta trees for the classical big Veblen ordinal.pdf>)
1241|0032|[二函数原始标准判定的未定义分支](well-orderness-zh/0032-OCF-0259-二函数原始标准判定的未定义分支.pdf)|[EN](<well-orderness-en/0032-OCF-0259-An undefined branch in the original standard-form test for Pbot's Two function.pdf>)
1242|0033|[Solarzone cOCF 原码的可达非法输出](<well-orderness-zh/0033-OCF-0261-Solarzone cOCF 原码的可达非法输出.pdf>)|[EN](<well-orderness-en/0033-OCF-0261-A reachable malformed output in Solarzone's original cOCF implementation.pdf>)
1243|0034|[经典 Howard–Bachmann 序数的全递归 θ 项正规良序](<well-orderness-zh/0034-OCF-0290-经典 Howard–Bachmann 序数的全递归 θ 项正规良序.pdf>)|[EN](<well-orderness-en/0034-OCF-0290-A full recursive normal form for the classical Howard--Bachmann theta notation.pdf>)
1244|0035|[Solarzone cOCF 2024年2月版的真实首种子扫描循环](<well-orderness-zh/0035-OCF-0291-Solarzone cOCF 2024年2月版的真实首种子扫描循环.pdf>)|[EN](<well-orderness-en/0035-OCF-0291-The genuine seed-scanning loop in the February 2024 version of Solarzone cOCF.pdf>)
1245|0036|[Solarzone cOCF 2024年4月27日版的真实后继非法输出](<well-orderness-zh/0036-OCF-0292-Solarzone cOCF 2024年4月27日版的真实后继非法输出.pdf>)|[EN](<well-orderness-en/0036-OCF-0292-A genuine malformed successor output in the April 27, 2024 version of Solarzone cOCF.pdf>)
1246|0037|[Solarzone cOCF 2024年4月28日根窗重写版的真实非法后继](<well-orderness-zh/0037-OCF-0293-Solarzone cOCF 2024年4月28日根窗重写版的真实非法后继.pdf>)|[EN](<well-orderness-en/0037-OCF-0293-A malformed genuine successor in the April 28 root-window rewrite of Solarzone cOCF.pdf>)
1247|0038|[KumaKuma 四变量 ψ 2021修订的全域单步总性与真实低锥](<well-orderness-zh/0038-OCF-0309-KumaKuma 四变量 ψ 2021修订的全域单步总性与真实低锥.pdf>)|[EN](<well-orderness-en/0038-OCF-0309-Total basic steps and a genuine low cone of the revised 2021 KumaKuma four-variable psi.pdf>)
1248|0039|[STON2 标准后继基本列的真实定义缺口](<well-orderness-zh/0039-OCF-0310-STON2 标准后继基本列的真实定义缺口.pdf>)|[EN](<well-orderness-en/0039-OCF-0310-An undefined standard-successor fundamental sequence in STON 2.pdf>)
1249|0040|[NIECF首层 Up to Ω 全原始自然数值的良基求值](<well-orderness-zh/0040-OCF-0311-NIECF首层 Up to Ω 全原始自然数值的良基求值.pdf>)|[EN](<well-orderness-en/0040-OCF-0311-Well-founded natural-number evaluation throughout NIECF's first layer (Up to Ω).pdf>)
1250|0041|[NIECF Up to Ω₂ 最低数值输入的类型缺口](<well-orderness-zh/0041-OCF-0312-NIECF Up to Ω₂ 最低数值输入的类型缺口.pdf>)|[EN](<well-orderness-en/0041-OCF-0312-The lowest numerical-input typing defect in NIECF Up to Ω₂.pdf>)
1251|0042|[NIECF Up to I 原自然数比较的碰撞](<well-orderness-zh/0042-OCF-0313-NIECF Up to I 原自然数比较的碰撞.pdf>)|[EN](<well-orderness-en/0042-OCF-0313-A collision of natural-number comparisons in NIECF Up to I.pdf>)
1252|0043|[NIECF-M 固定草案的数值入口缺枝与原正规比较碰撞](<well-orderness-zh/0043-OCF-0315-NIECF-M 固定草案的数值入口缺枝与原正规比较碰撞.pdf>)|[EN](<well-orderness-en/0043-OCF-0315-A missing numerical entry and a comparison collision in the fixed NIECF-M draft.pdf>)
1253|0044|[NIECF-SDO 固定高层草案的最低合法常量求值缺口](<well-orderness-zh/0044-OCF-0316-NIECF-SDO 固定高层草案的最低合法常量求值缺口.pdf>)|[EN](<well-orderness-en/0044-OCF-0316-A missing evaluation case for the least admissible constant of the fixed NIECF-SDO draft.pdf>)
1254|0045|[Hyp cos 单 Ω Bachmann 折叠与一般基本列的递归良序](<well-orderness-zh/0045-OCF-0317-Hyp cos 单 Ω Bachmann 折叠与一般基本列的递归良序.pdf>)|[EN](<well-orderness-en/0045-OCF-0317-Hyp cos's single-Omega Bachmann collapse and its recursive general fundamental sequences.pdf>)
1255|0046|[Hyp cos 升基数折叠的原零种子全退化](<well-orderness-zh/0046-OCF-0318-Hyp cos 升基数折叠的原零种子全退化.pdf>)|[EN](<well-orderness-en/0046-OCF-0318-Complete zero-seed degeneration in Hyp cos’s higher-cardinality collapse.pdf>)
1256|0047|[Hyp cos 多弱不可达折叠的原零种子全退化](<well-orderness-zh/0047-OCF-0319-Hyp cos 多弱不可达折叠的原零种子全退化.pdf>)|[EN](<well-orderness-en/0047-OCF-0319-Complete zero-seed degeneration in Hyp cos’s multiple weak-inaccessible collapse.pdf>)
1257|0048|[Hyp cos 第二页弱紧致带后备折叠的原零种子全ψ退化](<well-orderness-zh/0048-OCF-0320-Hyp cos 第二页弱紧致带后备折叠的原零种子全ψ退化.pdf>)|[EN](<well-orderness-en/0048-OCF-0320-Complete ordinary psi degeneration in Hyp cos’s weak-compact collapse with fallback.pdf>)
1258|0049|[Vel 的 Veblen–Bowers 有限入口与递归替代缺口](<well-orderness-zh/0049-OCF-0321-Vel 的 Veblen–Bowers 有限入口与递归替代缺口.pdf>)|[EN](<well-orderness-en/0049-OCF-0321-A finite input obstruction to Vel's recursive Veblen–Bowers replacement.pdf>)
1259|0050|[Mitsuki 多变量伪熊ψ的固定元数语法与真实巨大数缺口](<well-orderness-zh/0050-OCF-0327-Mitsuki 多变量伪熊ψ的固定元数语法与真实巨大数缺口.pdf>)|[EN](<well-orderness-en/0050-OCF-0327-The fixed-arity grammar and actual large-number entry defect of Mitsuki’s multivariable imitation be.pdf>)
1260|0051|[Mitsuki 超变量伪熊ψ的真实数值入口与基本列缺枝](<well-orderness-zh/0051-OCF-0328-Mitsuki 超变量伪熊ψ的真实数值入口与基本列缺枝.pdf>)|[EN](<well-orderness-en/0051-OCF-0328-A genuine numerical entry and missing fundamental-sequence case in Mitsuki’s transfinite-variable im.pdf>)
1261|0052|[NER BOCF 可变下标完整标准域的良序与精确序型](<well-orderness-zh/0052-OCF-0334-NER BOCF 可变下标完整标准域的良序与精确序型.pdf>)|[EN](<well-orderness-en/0052-OCF-0334-Well-ordering and exact order type of the full variable-subscript standard domain of NER BOCF.pdf>)
1262|0053|[NER NOCF 无加法可变下标完整标准域的良序与精确序型](<well-orderness-zh/0053-OCF-0335-NER NOCF 无加法可变下标完整标准域的良序与精确序型.pdf>)|[EN](<well-orderness-en/0053-OCF-0335-Well-ordering and exact order type of the full addition-free variable-subscript standard domain of N.pdf>)
1263|0054|[NER MOCF 可变下标完整标准域的良序及三实现精确等型](<well-orderness-zh/0054-OCF-0336-NER MOCF 可变下标完整标准域的良序及三实现精确等型.pdf>)|[EN](<well-orderness-en/0054-OCF-0336-Full variable-subscript standard-domain well-ordering of NER MOCF and exact equality of the three im.pdf>)
1264|0055|[CatIsFluffy 第一ψ原共享守卫的准确有限初值与修读](<well-orderness-zh/0055-OCF-0339-CatIsFluffy 第一ψ原共享守卫的准确有限初值与修读.pdf>)|[EN](<well-orderness-en/0055-OCF-0339-Exact finite initial values and a local reading of CatIsFluffy's first psi definition.pdf>)
1265|0056|[CatIsFluffy 教程的单Ω折叠初值冲突](<well-orderness-zh/0056-OCF-0340-CatIsFluffy 教程的单Ω折叠初值冲突.pdf>)|[EN](<well-orderness-en/0056-OCF-0340-The single-Omega initial-value conflict in CatIsFluffy’s tutorial.pdf>)
1266|0057|[CatIsFluffy 教程的双Ω折叠与χ首值冲突](<well-orderness-zh/0057-OCF-0341-CatIsFluffy 教程的双Ω折叠与χ首值冲突.pdf>)|[EN](<well-orderness-en/0057-OCF-0341-The double-Omega psi and chi initial-value conflict in CatIsFluffy’s tutorial.pdf>)
1267|0058|[CatIsFluffy 教程一般Ω下标的全部零实参退化](<well-orderness-zh/0058-OCF-0342-CatIsFluffy 教程一般Ω下标的全部零实参退化.pdf>)|[EN](<well-orderness-en/0058-OCF-0342-Zero-argument degeneration at every positive subscript in CatIsFluffy’s general-Omega tutorial.pdf>)
1268|0059|[CatIsFluffy 教程单I不可达折叠的零实参退化](<well-orderness-zh/0059-OCF-0343-CatIsFluffy 教程单I不可达折叠的零实参退化.pdf>)|[EN](<well-orderness-en/0059-OCF-0343-Zero-argument degeneration of CatIsFluffy’s single-inaccessible tutorial collapse.pdf>)
1269|0060|[CatIsFluffy 教程多不可达枚举折叠的原零初值](<well-orderness-zh/0060-OCF-0344-CatIsFluffy 教程多不可达枚举折叠的原零初值.pdf>)|[EN](<well-orderness-en/0060-OCF-0344-The literal zero initial value in CatIsFluffy’s multiple-inaccessible tutorial collapse.pdf>)
1270|0061|[CatIsFluffy 教程多弱Mahlo枚举的χ首值冲突](<well-orderness-zh/0061-OCF-0345-CatIsFluffy 教程多弱Mahlo枚举的χ首值冲突.pdf>)|[EN](<well-orderness-en/0061-OCF-0345-The initial chi-value conflict in CatIsFluffy’s multiple weak-Mahlo tutorial.pdf>)
1271|0062|[CatIsFluffy 第三弱Mahlo Ξ 原自由变量的真值歧义](<well-orderness-zh/0062-OCF-0346-CatIsFluffy 第三弱Mahlo Ξ 原自由变量的真值歧义.pdf>)|[EN](<well-orderness-en/0062-OCF-0346-A genuinely free variable in CatIsFluffy's third weak-Mahlo Xi formula.pdf>)
1272|0063|[CatIsFluffy 无K统一M原等级定义的低值冲突](<well-orderness-zh/0063-OCF-0347-CatIsFluffy 无K统一M原等级定义的低值冲突.pdf>)|[EN](<well-orderness-en/0063-OCF-0347-Low-level conflict in CatIsFluffy’s unified M definition without K.pdf>)
1273|0064|[Naruyoko 亚原始 ψ 实现的无界成员检测非终止](<well-orderness-zh/0064-OCF-0350-Naruyoko 亚原始 ψ 实现的无界成员检测非终止.pdf>)|[EN](<well-orderness-en/0064-OCF-0350-Nontermination of unbounded membership detection in Naruyoko's subspecies primitive psi implementati.pdf>)
1274|0065|[Naruyoko Iψ 固定实现的基本列全总性与无界检测缺口](<well-orderness-zh/0065-OCF-0351-Naruyoko Iψ 固定实现的基本列全总性与无界检测缺口.pdf>)|[EN](<well-orderness-en/0065-OCF-0351-Total single-step fundamental sequences and non-total unbounded membership in Naruyoko’s Iψ.pdf>)
1275|0066|[Naruyoko Strong 3-var ψ 固定实现的基本列全总性与无界检测缺口](<well-orderness-zh/0066-OCF-0352-Naruyoko Strong 3-var ψ 固定实现的基本列全总性与无界检测缺口.pdf>)|[EN](<well-orderness-en/0066-OCF-0352-Total single-step fundamental sequences and non-total unbounded membership in Naruyoko’s Strong 3-va.pdf>)
1276|0067|[Naruyoko Stronger 3-var ψ 固定实现的基本列全总性与无界检测缺口](<well-orderness-zh/0067-OCF-0353-Naruyoko Stronger 3-var ψ 固定实现的基本列全总性与无界检测缺口.pdf>)|[EN](<well-orderness-en/0067-OCF-0353-Total single-step fundamental sequences and non-total unbounded membership in Naruyoko’s Stronger 3-.pdf>)
1277|0068|[Naruyoko Even Stronger 3-var ψ 固定实现的基本列全总性与无界检测缺口](<well-orderness-zh/0068-OCF-0354-Naruyoko Even Stronger 3-var ψ 固定实现的基本列全总性与无界检测缺口.pdf>)|[EN](<well-orderness-en/0068-OCF-0354-Total single-step fundamental sequences and non-total unbounded membership in Naruyoko’s Even Strong.pdf>)
1278|0069|[Naruyoko 非受限三函数 固定计算器的真实低锥与无界成员检测障碍](<well-orderness-zh/0069-OCF-0355-Naruyoko 非受限三函数 固定计算器的真实低锥与无界成员检测障碍.pdf>)|[EN](<well-orderness-en/0069-OCF-0355-The actual low cone and unbounded membership-search obstruction in Naruyoko’s Nonrestricted Three.pdf>)
1279|0070|[Naruyoko 三函数 固定计算器的真实低锥与无界成员检测障碍](<well-orderness-zh/0070-OCF-0356-Naruyoko 三函数 固定计算器的真实低锥与无界成员检测障碍.pdf>)|[EN](<well-orderness-en/0070-OCF-0356-The actual low cone and unbounded membership-search obstruction in Naruyoko’s Three Function.pdf>)
1280|0071|[Naruyoko 一变量θψ 固定计算器的真实低锥与无界成员检测障碍](<well-orderness-zh/0071-OCF-0357-Naruyoko 一变量θψ 固定计算器的真实低锥与无界成员检测障碍.pdf>)|[EN](<well-orderness-en/0071-OCF-0357-The actual low cone and unbounded membership-search obstruction in Naruyoko’s One-variable theta-psi.pdf>)
1281|0072|[Naruyoko 弱二变量θψ 固定计算器的真实低锥与无界成员检测障碍](<well-orderness-zh/0072-OCF-0358-Naruyoko 弱二变量θψ 固定计算器的真实低锥与无界成员检测障碍.pdf>)|[EN](<well-orderness-en/0072-OCF-0358-The actual low cone and unbounded membership-search obstruction in Naruyoko’s Weak two-variable thet.pdf>)
1282|0073|[Naruyoko 旧强二变量θψ 固定计算器的真实低锥与无界成员检测障碍](<well-orderness-zh/0073-OCF-0359-Naruyoko 旧强二变量θψ 固定计算器的真实低锥与无界成员检测障碍.pdf>)|[EN](<well-orderness-en/0073-OCF-0359-The actual low cone and unbounded membership-search obstruction in Naruyoko’s Old strong two-variabl.pdf>)
1283|0074|[Naruyoko 超原始 ψ 实现的全双输入单步总性](<well-orderness-zh/0074-OCF-0360-Naruyoko 超原始 ψ 实现的全双输入单步总性.pdf>)|[EN](<well-orderness-en/0074-OCF-0360-Totality of every two-input basic step in Naruyoko's Hyperprimitive psi implementation.pdf>)
1284|0075|[Naruyoko TSS ψ 固定实现的全双输入总性与真实低锥](<well-orderness-zh/0075-OCF-0361-Naruyoko TSS ψ 固定实现的全双输入总性与真实低锥.pdf>)|[EN](<well-orderness-en/0075-OCF-0361-Full two-input step totality and a genuine low cone of Naruyoko TSS psi.pdf>)
1285|0076|[Naruyoko NAT ψ 固定实现的全双输入总性与真实低锥](<well-orderness-zh/0076-OCF-0362-Naruyoko NAT ψ 固定实现的全双输入总性与真实低锥.pdf>)|[EN](<well-orderness-en/0076-OCF-0362-Full two-input step totality and a genuine low cone of Naruyoko NAT psi.pdf>)
1286|0077|[Naruyoko NAW ψ 固定实现的全双输入总性与真实低锥](<well-orderness-zh/0077-OCF-0363-Naruyoko NAW ψ 固定实现的全双输入总性与真实低锥.pdf>)|[EN](<well-orderness-en/0077-OCF-0363-Full two-input step totality and a genuine low cone of Naruyoko NAW psi.pdf>)
1287|0078|[Aarex 原旧站 Introduction 的反向基本列零项](<well-orderness-zh/0078-OCF-0364-Aarex 原旧站 Introduction 的反向基本列零项.pdf>)|[EN](<well-orderness-en/0078-OCF-0364-A reversed zeroth fundamental-sequence term in Aarex’s original old-site Introduction.pdf>)
1288|0079|[Aarex 原旧站 AON 的基本列、极限指标与自由变量缺口](<well-orderness-zh/0079-OCF-0365-Aarex 原旧站 AON 的基本列、极限指标与自由变量缺口.pdf>)|[EN](<well-orderness-en/0079-OCF-0365-Basic-sequence, limit-index and free-variable gaps in Aarex’s original old-site AON.pdf>)
1289|0080|[Aarex 原旧站 SIDO 的极限前驱及重叠零项缺口](<well-orderness-zh/0080-OCF-0366-Aarex 原旧站 SIDO 的极限前驱及重叠零项缺口.pdf>)|[EN](<well-orderness-en/0080-OCF-0366-Limit-predecessor and overlapping zeroth-term gaps in Aarex’s original old-site SIDO.pdf>)
1290|0081|[Naruyoko Better 3-var ψ 固定实现的基本列全总性与无界检测缺口](<well-orderness-zh/0081-OCF-0369-Naruyoko Better 3-var ψ 固定实现的基本列全总性与无界检测缺口.pdf>)|[EN](<well-orderness-en/0081-OCF-0369-Total single-step fundamental sequences and non-total unbounded membership in Naruyoko’s Better 3-va.pdf>)
1291|0082|[Naruyoko Even Better 3-var ψ 固定实现的基本列全总性与无界检测缺口](<well-orderness-zh/0082-OCF-0370-Naruyoko Even Better 3-var ψ 固定实现的基本列全总性与无界检测缺口.pdf>)|[EN](<well-orderness-en/0082-OCF-0370-Total single-step fundamental sequences and non-total unbounded membership in Naruyoko’s Even Better.pdf>)
1292|0083|[Naruyoko 新强二变量θψ 固定计算器的真实低锥、无界成员检测与类型缺口](<well-orderness-zh/0083-OCF-0371-Naruyoko 新强二变量θψ 固定计算器的真实低锥、无界成员检测与类型缺口.pdf>)|[EN](<well-orderness-en/0083-OCF-0371-The actual low cone, unbounded membership-search and type-closure defects of Naruyoko’s new strong t.pdf>)
1293|0084|[Kino 1961 图作指标的全域递归良序](<well-orderness-zh/0084-OCF-0398-Kino 1961 图作指标的全域递归良序.pdf>)|[EN](<well-orderness-en/0084-OCF-0398-Recursive well-ordering of Kino's 1961 ordinal diagrams with diagram-valued indices.pdf>)
1294|0085|[Maksudov 2017-04-15 固定历史扩展Buchholz的首个平台与基本列反增](<well-orderness-zh/0085-OCF-0411-Maksudov 2017-04-15 固定历史扩展Buchholz的首个平台与基本列反增.pdf>)|[EN](<well-orderness-en/0085-OCF-0411-First plateau and increasing basic step in Maksudov’s fixed 2017-04-15 extended Buchholz system.pdf>)
1295|0086|[Maksudov 2017-05-03 固定历史扩展Buchholz的首个平台与基本列反增](<well-orderness-zh/0086-OCF-0412-Maksudov 2017-05-03 固定历史扩展Buchholz的首个平台与基本列反增.pdf>)|[EN](<well-orderness-en/0086-OCF-0412-First plateau and increasing basic step in Maksudov’s fixed 2017-05-03 extended Buchholz system.pdf>)
1296|0087|[Maksudov 扩展 Buchholz 原语义的首个平台及低基本列补完](<well-orderness-zh/0087-OCF-0413-Maksudov 扩展 Buchholz 原语义的首个平台及低基本列补完.pdf>)|[EN](<well-orderness-en/0087-OCF-0413-The first plateau of Maksudov's extended Buchholz semantics and a low fundamental-sequence completio.pdf>)
1297|0088|[Apotheosis 未形式化稿的一种受支撑折叠完成](<well-orderness-zh/0088-OCF-0414-Apotheosis 未形式化稿的一种受支撑折叠完成.pdf>)|[EN](<well-orderness-en/0088-OCF-0414-A supported collapsing completion of the unfinished Apotheosis sketch.pdf>)
1298|0089|[AxUNOCF 有限 Dollar 分隔层的一种多项式正规补全](<well-orderness-zh/0089-OCF-0415-AxUNOCF 有限 Dollar 分隔层的一种多项式正规补全.pdf>)|[EN](<well-orderness-en/0089-OCF-0415-A polynomial normal-form completion of the finite Dollar separator levels of AxUNOCF.pdf>)
1299|0090|[Wilken 逐层定义 θ 记号的递归正规形与有效类型基本列](<well-orderness-zh/0090-OCF-0416-Wilken 逐层定义 θ 记号的递归正规形与有效类型基本列.pdf>)|[EN](<well-orderness-en/0090-OCF-0416-Recursive normal forms and effective typed fundamental sequences of Wilken's stepwise theta notation.pdf>)

</details>

<details>
<summary>序数折叠函数（二） · 原序号 0091–0181（91 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1300|0091|[Wilken 同时定义 θ 记号的递归正规形与有效类型基本列](<well-orderness-zh/0091-OCF-0417-Wilken 同时定义 θ 记号的递归正规形与有效类型基本列.pdf>)|[EN](<well-orderness-en/0091-OCF-0417-Recursive normal forms and effective typed fundamental sequences of Wilken’s simultaneously defined .pdf>)
1301|0092|[KumaKuma三变量ψ修正前原稿的真实基本列缺枝](well-orderness-zh/0092-OCF-0024-KumaKuma三变量ψ修正前原稿的真实基本列缺枝.pdf)|[EN](<well-orderness-en/0092-OCF-0024-Genuine Missing Fundamental-Sequence Branch in KumaKuma Three-variable ψ, old30336.pdf>)
1302|0093|[KumaKuma三变量ψ日文重写版的单步全总性及真低锥](well-orderness-zh/0093-OCF-0025-KumaKuma三变量ψ日文重写版的单步全总性及真低锥.pdf)|[EN](<well-orderness-en/0093-OCF-0025-Totality and a Genuine Low Cone in the Rewritten Japanese KumaKuma Three-variable ψ.pdf>)
1303|0094|[KumaKuma三变量ψ修正草案的残留真实缺枝](well-orderness-zh/0094-OCF-0305-KumaKuma三变量ψ修正草案的残留真实缺枝.pdf)|[EN](<well-orderness-en/0094-OCF-0305-Remaining Genuine Branch Defect in KumaKuma Three-variable ψ Correction Draft old30752.pdf>)
1304|0095|[KumaKuma三变量ψ日文修正旧版的单步全总性及真低锥](well-orderness-zh/0095-OCF-0306-KumaKuma三变量ψ日文修正旧版的单步全总性及真低锥.pdf)|[EN](<well-orderness-en/0095-OCF-0306-Totality and a Genuine Low Cone in the Corrected Japanese KumaKuma Three-variable ψ.pdf>)
1305|0096|[KumaKuma三变量ψ固定英译的真实全参数失败](well-orderness-zh/0096-OCF-0307-KumaKuma三变量ψ固定英译的真实全参数失败.pdf)|[EN](<well-orderness-en/0096-OCF-0307-Genuine All-Parameter Failure in the Fixed English KumaKuma Three-variable ψ.pdf>)
1306|0097|[KumaKuma四变量ψ早期原稿的五步缺枝及后版修订](well-orderness-zh/0097-OCF-0308-KumaKuma四变量ψ早期原稿的五步缺枝及后版修订.pdf)|[EN](<well-orderness-en/0097-OCF-0308-Five-Step Genuine Defect in KumaKuma Four-variable ψ and Later Revision.pdf>)
1307|0098|[Traveling To The Infinity弱不可达折叠真种子的八步闭包障碍](<well-orderness-zh/0098-OCF-0372-Traveling To The Infinity弱不可达折叠真种子的八步闭包障碍.pdf>)|[EN](<well-orderness-en/0098-OCF-0372-Eight-Step Genuine Closure Obstruction in Traveling To The Infinity’s Weak-Inaccessible Notation.pdf>)
1308|0099|[Traveling To The Infinity弱Mahlo双图的零闭包与正规语义矛盾](<well-orderness-zh/0099-OCF-0373-Traveling To The Infinity弱Mahlo双图的零闭包与正规语义矛盾.pdf>)|[EN](<well-orderness-en/0099-OCF-0373-Zero-Closure and Normal Semantic Contradictions in Traveling To The Infinity’s Weak-Mahlo Pair of Di.pdf>)
1309|0100|[2017年8月Hypcos弱不可达图稿的零种子退化](well-orderness-zh/0100-OCF-0374-2017年8月Hypcos弱不可达图稿的零种子退化.pdf)|[EN](<well-orderness-en/0100-OCF-0374-Zero-seed Degeneracy in the August 2017 Hypcos Weak-inaccessible Diagram.pdf>)
1310|0101|[Traveling To The Infinity 2017年10月旧弱Mahlo图的字面不总性](<well-orderness-zh/0101-OCF-0375-Traveling To The Infinity 2017年10月旧弱Mahlo图的字面不总性.pdf>)|[EN](<well-orderness-en/0101-OCF-0375-Literal Non-totality in Traveling To The Infinity’s October 2017 Weak-Mahlo Diagram.pdf>)
1311|0102|[2017年11月M(a;b)折叠图稿的首个严格共尾基本列](<well-orderness-zh/0102-OCF-0376-2017年11月M(a;b)折叠图稿的首个严格共尾基本列.pdf>)|[EN](<well-orderness-en/0102-OCF-0376-The First Exact Cofinal Fundamental Sequence of the November 2017 M(a;b) Diagram.pdf>)
1312|0103|[Traveling To The Infinity竖线记号的完整真实生成域及Buchholz序型](<well-orderness-zh/0103-OCF-0377-Traveling To The Infinity竖线记号的完整真实生成域及Buchholz序型.pdf>)|[EN](<well-orderness-en/0103-OCF-0377-Complete Genuine Standard Domain and Buchholz Order Type of Traveling To The Infinity’s Vertical-bar.pdf>)
1313|0104|[Traveling To The Infinity扩展Buchholz正式词的全良序及语义版本边界](<well-orderness-zh/0104-OCF-0378-Traveling To The Infinity扩展Buchholz正式词的全良序及语义版本边界.pdf>)|[EN](<well-orderness-en/0104-OCF-0378-Whole Well-Ordering of Traveling To The Infinity’s Extended Buchholz Formal Terms and Semantic Versi.pdf>)
1314|0105|[2017年扩展Buchholz无守卫集合语义的有界存在性](well-orderness-zh/0105-OCF-0379-2017年扩展Buchholz无守卫集合语义的有界存在性.pdf)|[EN](<well-orderness-en/0105-OCF-0379-Bounded Semantic Existence for the 2017 Unguarded Extended Buchholz Functions.pdf>)
1315|0106|[超FGH的低层精确式及捕获点后的仿射比较障碍](well-orderness-zh/0106-OCF-0380-超FGH的低层精确式及捕获点后的仿射比较障碍.pdf)|[EN](<well-orderness-en/0106-OCF-0380-Exact Low Super-FGH Values and the Affine Obstruction after the Catching Point.pdf>)
1316|0107|[有限变量Veblen原图的单位表示缺口](well-orderness-zh/0107-OCF-0381-有限变量Veblen原图的单位表示缺口.pdf)|[EN](<well-orderness-en/0107-OCF-0381-The Unit Representation Gap in the Original Finitary Veblen Diagram.pdf>)
1317|0108|[超限位置Veblen原图的真实零系数列缺口](well-orderness-zh/0108-OCF-0382-超限位置Veblen原图的真实零系数列缺口.pdf)|[EN](<well-orderness-en/0108-OCF-0382-A Genuine Zero-Column Gap in the Original Transfinitary Veblen Diagram.pdf>)
1318|0109|[KBHPsi 固定实现的真 ε₀ 低锥及无界查找障碍](<well-orderness-zh/0109-OCF-0403-KBHPsi 固定实现的真 ε₀ 低锥及无界查找障碍.pdf>)|[EN](<well-orderness-en/0109-OCF-0403-The Genuine ε₀ Cone and Unbounded Search Obstruction in KBHPsi.pdf>)
1319|0110|[大 Φ₁(1)ψ 固定实现的真 ε₀ 低锥及缺口](<well-orderness-zh/0110-OCF-0404-大 Φ₁(1)ψ 固定实现的真 ε₀ 低锥及缺口.pdf>)|[EN](<well-orderness-en/0110-OCF-0404-The Genuine ε₀ Cone and Defects in Large Φ₁(1)ψ.pdf>)
1320|0111|[一元不可达ψ实验实现的真 ε₀ 低锥及无界查找](<well-orderness-zh/0111-OCF-0405-一元不可达ψ实验实现的真 ε₀ 低锥及无界查找.pdf>)|[EN](<well-orderness-en/0111-OCF-0405-The Genuine ε₀ Cone and Unbounded Search in the Inaccessible ψ Experiment.pdf>)
1321|0112|[强不可达ψ实验实现的真 ε₀ 低锥及无界查找](<well-orderness-zh/0112-OCF-0406-强不可达ψ实验实现的真 ε₀ 低锥及无界查找.pdf>)|[EN](<well-orderness-en/0112-OCF-0406-The Genuine ε₀ Cone and Unbounded Search in the Strong Inaccessible ψ Experiment.pdf>)
1322|0113|[Kanrokoti二元不可达ψ实现的真 ε₀ 低锥及无界查找](<well-orderness-zh/0113-OCF-0407-Kanrokoti二元不可达ψ实现的真 ε₀ 低锥及无界查找.pdf>)|[EN](<well-orderness-en/0113-OCF-0407-The Genuine ε₀ Cone and Unbounded Search in Kanrokoti Inaccessible ψ.pdf>)
1323|0114|[KumaKuma四变量ψ软件的真 ε₀ 低锥及无界查找](<well-orderness-zh/0114-OCF-0408-KumaKuma四变量ψ软件的真 ε₀ 低锥及无界查找.pdf>)|[EN](<well-orderness-en/0114-OCF-0408-The Genuine ε₀ Cone and Unbounded Search in KumaKuma Four-variable ψ.pdf>)
1324|0115|[Rathjen 1990 T(M)及1991 Z(M)固定原正规表示的良序考证](<well-orderness-zh/0115-OCF-0009-Rathjen 1990 T(M)及1991 Z(M)固定原正规表示的良序考证.pdf>)|[EN](<well-orderness-en/0115-OCF-0009-The distinct published normal-form systems T(M) and Z(M) of Rathjen.pdf>)
1325|0116|[Buchholz 1986原始有限下标正规记号的良序性](<well-orderness-zh/0116-OCF-0026-Buchholz 1986原始有限下标正规记号的良序性.pdf>)|[EN](<well-orderness-en/0116-OCF-0026-Well-ordering of Buchholz’s original 1986 notation system.pdf>)
1326|0117|[Arai固定有限反射阶ΠN原始正规记号的递归良序](well-orderness-zh/0117-OCF-0031-Arai固定有限反射阶ΠN原始正规记号的递归良序.pdf)|[EN](<well-orderness-en/0117-OCF-0031-Recursive normal forms for Arai’s fixed finite reflection level.pdf>)
1327|0118|[经典单Ω Bachmann折叠的现代递归正规表示](<well-orderness-zh/0118-OCF-0035-经典单Ω Bachmann折叠的现代递归正规表示.pdf>)|[EN](<well-orderness-en/0118-OCF-0035-Modern recursive normal representation of the classical single-Omega Bachmann collapse.pdf>)
1328|0119|[经典二元Veblen正规形的递归比较与精确Γ0界](well-orderness-zh/0119-OCF-0037-经典二元Veblen正规形的递归比较与精确Γ0界.pdf)|[EN](<well-orderness-en/0119-OCF-0037-Recursive comparison and exact Gamma-zero range of binary Veblen normal form.pdf>)
1329|0120|[Rathjen 1994弱紧致折叠T(K)的原正规形与良序范围](<well-orderness-zh/0120-OCF-0140-Rathjen 1994弱紧致折叠T(K)的原正规形与良序范围.pdf>)|[EN](<well-orderness-en/0120-OCF-0140-The original normal form and well-ordering scope of Rathjen’s T(K).pdf>)
1330|0121|[经典小Veblen有限多元记号的递归正规表示](well-orderness-zh/0121-OCF-0255-经典小Veblen有限多元记号的递归正规表示.pdf)|[EN](<well-orderness-en/0121-OCF-0255-Recursive canonical notation for the small Veblen ordinal.pdf>)
1331|0122|[mrna降下阶段数组原抄本的真实递归缺口](well-orderness-zh/0122-OCF-0329-mrna降下阶段数组原抄本的真实递归缺口.pdf)|[EN](<well-orderness-en/0122-OCF-0329-The genuine recursion defect of mrna’s descending stage arrays.pdf>)
1332|0123|[mrna多变量阶段数组原抄本的比较及求值缺口](well-orderness-zh/0123-OCF-0330-mrna多变量阶段数组原抄本的比较及求值缺口.pdf)|[EN](<well-orderness-en/0123-OCF-0330-Comparison and evaluation defects in mrna’s multivariable stage arrays.pdf>)
1333|0124|[mrna基础阶段数组的完整标准良序与真实可达](well-orderness-zh/0124-OCF-0331-mrna基础阶段数组的完整标准良序与真实可达.pdf)|[EN](<well-orderness-en/0124-OCF-0331-Complete standard well-ordering and genuine reachability for mrna’s basic stage arrays.pdf>)
1334|0125|[NER不可达OCF全标准单步总性、条件良序及精确低锥](well-orderness-zh/0125-OCF-0337-NER不可达OCF全标准单步总性、条件良序及精确低锥.pdf)|[EN](<well-orderness-en/0125-OCF-0337-NER inaccessible OCF- full single-step totality, conditional well-ordering and an exact lower cone.pdf>)
1335|0126|[NER有限Mahlo全有限层原生总性与完整精确真锥](well-orderness-zh/0126-OCF-0338-NER有限Mahlo全有限层原生总性与完整精确真锥.pdf)|[EN](<well-orderness-en/0126-OCF-0338-NER finite Mahlo- all finite level single-step totality and exact genuine cones.pdf>)
1336|0127|[IPD完整标准域的原发布良序证明](well-orderness-zh/0127-OCF-0400-IPD完整标准域的原发布良序证明.pdf)|[EN](<well-orderness-en/0127-OCF-0400-The published well-ordering theorem for the full standard IPD domain.pdf>)
1337|0128|[RPD全部真标准域及顶端的原发布良序证明](well-orderness-zh/0128-OCF-0401-RPD全部真标准域及顶端的原发布良序证明.pdf)|[EN](<well-orderness-en/0128-OCF-0401-The published well-order of RPD’s actual standard domain and top.pdf>)
1338|0129|[SRPD完整标准低锥的投影良序证明](well-orderness-zh/0129-OCF-0402-SRPD完整标准低锥的投影良序证明.pdf)|[EN](<well-orderness-en/0129-OCF-0402-The published transfer theorem for the complete SRPD cone.pdf>)
1339|0130|[Ubersketch弱Mahlo折叠原零下标缺口及有界修读](well-orderness-zh/0130-History-Ubersketch-361282-Ubersketch弱Mahlo折叠原零下标缺口及有界修读.pdf)|[EN](<well-orderness-en/0130-History-Ubersketch-361282-Ubersketch’s weak Mahlo collapse- zero-index failure and bounded partial-output completion.pdf>)
1340|0131|[弱Veblen 乘ω 版的高表同词异值冲突](<well-orderness-zh/0131-OCF-0039-弱Veblen 乘ω 版的高表同词异值冲突.pdf>)|[EN](<well-orderness-en/0131-OCF-0039-Weak Veblen times-omega- conflicting values for identical high expressions.pdf>)
1341|0132|[Pbot超限变量扩张Buchholz的有界递归与精确低位反校准](well-orderness-zh/0132-OCF-0145-Pbot超限变量扩张Buchholz的有界递归与精确低位反校准.pdf)|[EN](<well-orderness-en/0132-OCF-0145-Pbot’s transfinite-variable extended Buchholz function- bounded recursion and exact low countercalib.pdf>)
1342|0133|[Binary198 Shrewd原种子的语法缺陷与作者报告](<well-orderness-zh/0133-OCF-0152-Binary198 Shrewd原种子的语法缺陷与作者报告.pdf>)|[EN](<well-orderness-en/0133-OCF-0152-Binary198 Shrewd- literal seed-typing defects and the author report.pdf>)
1343|0134|[Deedlit IV单弱不可达I的ψ的原零实参缺陷](<well-orderness-zh/0134-OCF-0227-Deedlit IV单弱不可达I的ψ的原零实参缺陷.pdf>)|[EN](<well-orderness-en/0134-OCF-0227-Part IV single weakly inaccessible I; old56697- exact literal zero-argument failure.pdf>)
1344|0135|[Deedlit V弱Mahlo χ与ψ的原零实参缺陷](<well-orderness-zh/0135-OCF-0228-Deedlit V弱Mahlo χ与ψ的原零实参缺陷.pdf>)|[EN](<well-orderness-en/0135-OCF-0228-Part V weak Mahlo chi-psi; old119721- exact literal zero-argument failure.pdf>)
1345|0136|[Meson线性折叠函数原辅助定义域障碍](well-orderness-zh/0136-OCF-0260-Meson线性折叠函数原辅助定义域障碍.pdf)|[EN](<well-orderness-en/0136-OCF-0260-Meson’s linear collapsing functions- obstructions in the declared auxiliary domains.pdf>)
1346|0137|[Deedlit IV Φ及θ扩张的原零实参缺陷](<well-orderness-zh/0137-OCF-0322-Deedlit IV Φ及θ扩张的原零实参缺陷.pdf>)|[EN](<well-orderness-en/0137-OCF-0322-Part IV Phi-theta; old56697- exact literal zero-argument failure.pdf>)
1347|0138|[Deedlit V多弱不可达Iγ的ψ的原零实参缺陷](<well-orderness-zh/0138-OCF-0323-Deedlit V多弱不可达Iγ的ψ的原零实参缺陷.pdf>)|[EN](<well-orderness-en/0138-OCF-0323-Part V multiple weakly inaccessibles; old119721- exact literal zero-argument failure.pdf>)
1348|0139|[Deedlit V α阶弱不可达I(γ,δ)的ψ的原零实参缺陷](<well-orderness-zh/0139-OCF-0324-Deedlit V α阶弱不可达I(γ,δ)的ψ的原零实参缺陷.pdf>)|[EN](<well-orderness-en/0139-OCF-0324-Part V alpha-weakly inaccessible two-index I; old119721- exact literal zero-argument failure.pdf>)
1349|0140|[Deedlit V位置式超限弱不可达的ψ的原零实参缺陷](<well-orderness-zh/0140-OCF-0325-Deedlit V位置式超限弱不可达的ψ的原零实参缺陷.pdf>)|[EN](<well-orderness-en/0140-OCF-0325-Part V hyper-weakly inaccessible multi-position I; old119721- exact literal zero-argument failure.pdf>)
1350|0141|[弱Veblen 加1 版的高表同词异值冲突](<well-orderness-zh/0141-OCF-0326-弱Veblen 加1 版的高表同词异值冲突.pdf>)|[EN](<well-orderness-en/0141-OCF-0326-Weak Veblen plus-one- conflicting values for identical high expressions.pdf>)
1351|0142|[Hypcos 2019 Π₄反射实例有界递归与首值](<well-orderness-zh/0142-OCF-0383-Hypcos 2019 Π₄反射实例有界递归与首值.pdf>)|[EN](<well-orderness-en/0142-OCF-0383-Hyp cos 2019 Pi4 reflection-instance collapse- bounded recursion and exact first values.pdf>)
1352|0143|[Hypcos 2019 加常数稳定折叠的零一阶退化](<well-orderness-zh/0143-OCF-0384-Hypcos 2019 加常数稳定折叠的零一阶退化.pdf>)|[EN](<well-orderness-en/0143-OCF-0384-Hyp cos 2019 additive stability- degeneration at levels zero and one.pdf>)
1353|0144|[Hypcos 2019 多项式稳定折叠的零一阶退化](<well-orderness-zh/0144-OCF-0385-Hypcos 2019 多项式稳定折叠的零一阶退化.pdf>)|[EN](<well-orderness-en/0144-OCF-0385-Hyp cos 2019 polynomial stability- degeneration at levels zero and one.pdf>)
1354|0145|[Evin Γ阶稳定折叠原方案的零层与参数接口](<well-orderness-zh/0145-OCF-0386-Evin Γ阶稳定折叠原方案的零层与参数接口.pdf>)|[EN](<well-orderness-en/0145-OCF-0386-The first design aiming at lambda x. gamma_(x+1)-stable- literal zero layer and recursion interfaces.pdf>)
1355|0146|[Evin不可投射折叠原方案的零层与参数接口](well-orderness-zh/0146-OCF-0387-Evin不可投射折叠原方案的零层与参数接口.pdf)|[EN](<well-orderness-en/0146-OCF-0387-The second design for nonprojectible- literal zero layer and recursion interfaces.pdf>)
1356|0147|[Evin α稳定折叠原方案的零层与参数接口](<well-orderness-zh/0147-OCF-0388-Evin α稳定折叠原方案的零层与参数接口.pdf>)|[EN](<well-orderness-en/0147-OCF-0388-The third design for alpha-stable and beyond- literal zero layer and recursion interfaces.pdf>)
1357|0148|[Iψ 的原全单步递归与真低锥](<well-orderness-zh/0148-OCF-0157-Iψ 的原全单步递归与真低锥.pdf>)|[EN](<well-orderness-en/0148-OCF-0157-Kanrokoti Iψ- total single steps and exact low cone.pdf>)
1358|0149|[Strong 3-variable ψ 的原全单步递归与真低锥](<well-orderness-zh/0149-OCF-0158-Strong 3-variable ψ 的原全单步递归与真低锥.pdf>)|[EN](<well-orderness-en/0149-OCF-0158-Kanrokoti Strong 3-variable ψ- total single steps and exact low cone.pdf>)
1359|0150|[Stronger 3-variable ψ 的原全单步递归与真低锥](<well-orderness-zh/0150-OCF-0159-Stronger 3-variable ψ 的原全单步递归与真低锥.pdf>)|[EN](<well-orderness-en/0150-OCF-0159-Kanrokoti Stronger 3-variable ψ- total single steps and exact low cone.pdf>)
1360|0151|[Even Stronger 3-variable ψ 的原全单步递归与真低锥](<well-orderness-zh/0151-OCF-0160-Even Stronger 3-variable ψ 的原全单步递归与真低锥.pdf>)|[EN](<well-orderness-en/0151-OCF-0160-Kanrokoti Even Stronger 3-variable ψ- total single steps and exact low cone.pdf>)
1361|0152|[不受限三函数的全原语法单步递归与真低锥](well-orderness-zh/0152-OCF-0162-不受限三函数的全原语法单步递归与真低锥.pdf)|[EN](<well-orderness-en/0152-OCF-0162-Non-restricted three function- total raw single steps and exact low cone.pdf>)
1362|0153|[Feferman–Aczel 1976 Θ 正规域的递归良序](<well-orderness-zh/0153-OCF-0294-Feferman–Aczel 1976 Θ 正规域的递归良序.pdf>)|[EN](<well-orderness-en/0153-OCF-0294-Feferman–Aczel 1976 theta system- effective well-ordering.pdf>)
1363|0154|[Schütte–Pfeiffer 1976 Σ 及有限截断的递归良序](<well-orderness-zh/0154-OCF-0295-Schütte–Pfeiffer 1976 Σ 及有限截断的递归良序.pdf>)|[EN](<well-orderness-en/0154-OCF-0295-Schütte–Pfeiffer 1976 Sigma and finite restrictions.pdf>)
1364|0155|[Buchholz 1975 参数化 Θ(τ) 记号的递归良序](<well-orderness-zh/0155-OCF-0296-Buchholz 1975 参数化 Θ(τ) 记号的递归良序.pdf>)|[EN](<well-orderness-en/0155-OCF-0296-Buchholz 1975- the parameterized theta(tau) recursive well-order.pdf>)
1365|0156|[Buchholz 1975 内生基类 Θ({g}) 的递归良序](<well-orderness-zh/0156-OCF-0297-Buchholz 1975 内生基类 Θ({g}) 的递归良序.pdf>)|[EN](<well-orderness-en/0156-OCF-0297-Buchholz 1975- the internally generated theta(g) recursive well-order.pdf>)
1366|0157|[Buchholz–Schütte 1983 T(I) 的递归良序](<well-orderness-zh/0157-OCF-0304-Buchholz–Schütte 1983 T(I) 的递归良序.pdf>)|[EN](<well-orderness-en/0157-OCF-0304-Buchholz–Schütte 1983 T(I)- recursive well-ordering.pdf>)
1367|0158|[Schütte 1987 T(J) 的递归良序及完整有效类型基本列](<well-orderness-zh/0158-OCF-0389-Schütte 1987 T(J) 的递归良序及完整有效类型基本列.pdf>)|[EN](<well-orderness-en/0158-OCF-0389-Schütte 1987 T(J)- recursive well-ordering and effective typed fundamental sequences.pdf>)
1368|0159|[Schütte 1968 有限阶记号的全域递归良序](<well-orderness-zh/0159-OCF-0390-Schütte 1968 有限阶记号的全域递归良序.pdf>)|[EN](<well-orderness-en/0159-OCF-0390-Schütte 1968- recursive well-ordering at every finite stage bound.pdf>)
1369|0160|[Schütte 1969 无界并的无限降链及最大良序初段](<well-orderness-zh/0160-OCF-0391-Schütte 1969 无界并的无限降链及最大良序初段.pdf>)|[EN](<well-orderness-en/0160-OCF-0391-Schütte 1969- descending chain and largest well-ordered cut.pdf>)
1370|0161|[Pfeiffer 1969 阶段限制记号的递归良序](<well-orderness-zh/0161-OCF-0392-Pfeiffer 1969 阶段限制记号的递归良序.pdf>)|[EN](<well-orderness-en/0161-OCF-0392-Pfeiffer 1969- recursive well-ordering under the stage guard.pdf>)
1371|0162|[Pfeiffer 1970 广义良序算子与1974比较](<well-orderness-zh/0162-OCF-0393-Pfeiffer 1970 广义良序算子与1974比较.pdf>)|[EN](<well-orderness-en/0162-OCF-0393-Pfeiffer 1970- generalized well-ordering operator and the 1974 comparison.pdf>)
1372|0163|[Takeuti 1957 固定有限指标序数图的良序](<well-orderness-zh/0163-OCF-0394-Takeuti 1957 固定有限指标序数图的良序.pdf>)|[EN](<well-orderness-en/0163-OCF-0394-Takeuti 1957- well-ordering of finite-index ordinal diagrams.pdf>)
1373|0164|[Takeuti 1957 无界序数图的真实比较降链](<well-orderness-zh/0164-OCF-0395-Takeuti 1957 无界序数图的真实比较降链.pdf>)|[EN](<well-orderness-en/0164-OCF-0395-Takeuti 1957- a descending chain in the unbounded diagram union.pdf>)
1374|0165|[Takeuti 1960 狭义 O(I,A,S) 的递归良序](<well-orderness-zh/0165-OCF-0396-Takeuti 1960 狭义 O(I,A,S) 的递归良序.pdf>)|[EN](<well-orderness-en/0165-OCF-0396-Takeuti 1960- the narrow O(I,A,S) recursive well-order.pdf>)
1375|0166|[Takeuti 1960 完整 Od(I,A,S) 的递归良序](<well-orderness-zh/0166-OCF-0397-Takeuti 1960 完整 Od(I,A,S) 的递归良序.pdf>)|[EN](<well-orderness-en/0166-OCF-0397-Takeuti 1960- the full Od(I,A,S) recursive well-order.pdf>)
1376|0167|[Takeuti–Yasugi 1976 最大指标截面漏域及降链](<well-orderness-zh/0167-OCF-0399-Takeuti–Yasugi 1976 最大指标截面漏域及降链.pdf>)|[EN](<well-orderness-en/0167-OCF-0399-Takeuti–Yasugi 1976- maximal-index section gap and descending chain.pdf>)
1377|0168|[Takeuti 1976 原字面比较的精确良序分类](<well-orderness-zh/0168-OCF-0409-Takeuti 1976 原字面比较的精确良序分类.pdf>)|[EN](<well-orderness-en/0168-OCF-0409-Takeuti 1976- exact criterion for the literal comparison to be well-ordered.pdf>)
1378|0169|[Takeuti 1976 根截面最小补全的全域递归良序](<well-orderness-zh/0169-OCF-0410-Takeuti 1976 根截面最小补全的全域递归良序.pdf>)|[EN](<well-orderness-en/0169-OCF-0410-Takeuti 1976- full recursive well-ordering of the root-section completion.pdf>)
1379|0170|[Uncountably Nested Wfp原闭包的零参数退化](<well-orderness-zh/0170-OCF-0015-Uncountably Nested Wfp原闭包的零参数退化.pdf>)|[EN](<well-orderness-en/0170-OCF-0015-Zero-Parameter Collapse in the Original Uncountably Nested Wfp OCF.pdf>)
1380|0171|[Kanrokoti 旧版TSS-ψ的零升阶缺口、单步修复与真实ε₀后代锥](<well-orderness-zh/0171-OCF-0019-Kanrokoti 旧版TSS-ψ的零升阶缺口、单步修复与真实ε₀后代锥.pdf>)|[EN](<well-orderness-en/0171-OCF-0019-Kanrokoti’s Original TSS-Psi- Zero-Upgrade Defect, Single-Step Repair and Genuine Epsilon-Zero Cone.pdf>)
1381|0172|[Kanrokoti 单变量θψ的原类型缺陷与真实ε₀锥](<well-orderness-zh/0172-OCF-0020-Kanrokoti 单变量θψ的原类型缺陷与真实ε₀锥.pdf>)|[EN](<well-orderness-en/0172-OCF-0020-One-Variable Theta-Psi- Raw Defects and a Genuine Epsilon-Zero Descendant Cone.pdf>)
1382|0173|[Kanrokoti 双变量弱θψ的原类型缺陷与真实ε₀锥](<well-orderness-zh/0173-OCF-0021-Kanrokoti 双变量弱θψ的原类型缺陷与真实ε₀锥.pdf>)|[EN](<well-orderness-en/0173-OCF-0021-Weak Two-Variable Theta-Psi- Raw Defects and a Genuine Epsilon-Zero Descendant Cone.pdf>)
1383|0174|[Kanrokoti 双变量强θψ的原类型缺陷与真实ε₀锥](<well-orderness-zh/0174-OCF-0022-Kanrokoti 双变量强θψ的原类型缺陷与真实ε₀锥.pdf>)|[EN](<well-orderness-en/0174-OCF-0022-Strong Two-Variable Theta-Psi- Raw Defects and a Genuine Epsilon-Zero Descendant Cone.pdf>)
1384|0175|[Pbot四函数历史定义的原始比较无穷降列](well-orderness-zh/0175-OCF-0258-Pbot四函数历史定义的原始比较无穷降列.pdf)|[EN](<well-orderness-en/0175-OCF-0258-Raw-Order Ill-Foundedness in Pbot’s Historical Four-Function Definition.pdf>)
1385|0176|[Kanrokoti重写SPP基本列总性与ε₀真后代锥](well-orderness-zh/0176-OCF-0298-Kanrokoti重写SPP基本列总性与ε₀真后代锥.pdf)|[EN](<well-orderness-en/0176-OCF-0298-Rewritten Subspecies Primitive Psi- Total Basic-Sequence Recursion and Genuine Epsilon-Zero Descenda.pdf>)
1386|0177|[Kanrokoti重写HPP的真实标准cod缺值与ε₀低锥](well-orderness-zh/0177-OCF-0299-Kanrokoti重写HPP的真实标准cod缺值与ε₀低锥.pdf)|[EN](<well-orderness-en/0177-OCF-0299-Rewritten Hyper Primitive Psi- A Genuine Undefined Standard Successor Call and Complete Low Epsilon-.pdf>)
1387|0178|[Kanrokoti旧SPP全有限递归、合法严格步与ε₀真锥](well-orderness-zh/0178-OCF-0300-Kanrokoti旧SPP全有限递归、合法严格步与ε₀真锥.pdf)|[EN](<well-orderness-en/0178-OCF-0300-Kanrokoti’s Original Subspecies Primitive Psi- Full Finite Recursion, Strict Legal Steps and a True .pdf>)
1388|0179|[Kanrokoti旧HPP的真实七步定义缺口与ε₀低锥](well-orderness-zh/0179-OCF-0301-Kanrokoti旧HPP的真实七步定义缺口与ε₀低锥.pdf)|[EN](<well-orderness-en/0179-OCF-0301-Original Hyper Primitive Psi- A Genuine Seven-Step Standard Failure and Independent Epsilon-Zero Low.pdf>)
1389|0180|[Kanrokoti 重写版TSS-ψ的零升阶缺口、单步修复与真实ε₀后代锥](<well-orderness-zh/0180-OCF-0302-Kanrokoti 重写版TSS-ψ的零升阶缺口、单步修复与真实ε₀后代锥.pdf>)|[EN](<well-orderness-en/0180-OCF-0302-Kanrokoti’s Rewritten TSS-Psi- Zero-Upgrade Defect, Single-Step Repair and Genuine Epsilon-Zero Cone.pdf>)
1390|0181|[Deedlit第三篇首个ϑ标准项的基本列遗漏](well-orderness-zh/0181-OCF-0303-Deedlit第三篇首个ϑ标准项的基本列遗漏.pdf)|[EN](<well-orderness-en/0181-OCF-0303-The Missing Fundamental Sequence at Deedlit11’s First Enlarged Theta Standard Term.pdf>)

</details>

<details>
<summary>矩阵记号与 Hydra · 原序号 0182–0247（62 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1391|0182|[BM4的全标准域良序性](well-orderness-zh/0182-Matrix-Hydra-0001-BM4的全标准域良序性.pdf)|[EN](<well-orderness-en/0182-Matrix-Hydra-0001-Well-Orderedness of the Whole Standard BM4 Domain.pdf>)
1392|0183|[BM1的标准无穷降链](well-orderness-zh/0183-Matrix-Hydra-0002-BM1的标准无穷降链.pdf)|[EN](<well-orderness-en/0183-Matrix-Hydra-0002-Standard Infinite Descent in BM1.pdf>)
1393|0184|[BM2四行标准无穷降链与三行良序低域](well-orderness-zh/0184-Matrix-Hydra-0003-BM2四行标准无穷降链与三行良序低域.pdf)|[EN](<well-orderness-en/0184-Matrix-Hydra-0003-Four-Row Infinite Descent and Three-Row Well-Ordering in BM2.pdf>)
1394|0185|[BM2.1的真实六相无穷降链](well-orderness-zh/0185-Matrix-Hydra-0004-BM2.1的真实六相无穷降链.pdf)|[EN](<well-orderness-en/0185-Matrix-Hydra-0004-The Genuine Six-Phase Infinite Descent in BM2.1.pdf>)
1395|0186|[BM2.2共同祖先规则的反射秩及全标准域良序性](well-orderness-zh/0186-Matrix-Hydra-0005-BM2.2共同祖先规则的反射秩及全标准域良序性.pdf)|[EN](<well-orderness-en/0186-Matrix-Hydra-0005-Reflection Rank and Standard Well-Ordering for BM2.2.pdf>)
1396|0187|[BM2.3与BM4的逐步同构及全标准域良序性](well-orderness-zh/0187-Matrix-Hydra-0006-BM2.3与BM4的逐步同构及全标准域良序性.pdf)|[EN](<well-orderness-en/0187-Matrix-Hydra-0006-Stepwise Isomorphism of BM2.3 and BM4.pdf>)
1397|0188|[BM3三行标准无穷降链与双行良序低域](well-orderness-zh/0188-Matrix-Hydra-0007-BM3三行标准无穷降链与双行良序低域.pdf)|[EN](<well-orderness-en/0188-Matrix-Hydra-0007-Three-Row Infinite Descent and Two-Row Well-Ordering in BM3.pdf>)
1398|0189|[BM3.1历史标准域的真实三行无穷降链](well-orderness-zh/0189-Matrix-Hydra-0008-BM3.1历史标准域的真实三行无穷降链.pdf)|[EN](<well-orderness-en/0189-Matrix-Hydra-0008-A Genuine Three-Row Infinite Descent in Historical BM3.1.pdf>)
1399|0190|[BM3.3全有限行标准域的反射良序证明](well-orderness-zh/0190-Matrix-Hydra-0010-BM3.3全有限行标准域的反射良序证明.pdf)|[EN](<well-orderness-en/0190-Matrix-Hydra-0010-Reflection Well-Ordering of All Finite-Row Standard BM3.3 Matrices.pdf>)
1400|0191|[Pair Sequence System精确Buchholz序型与Naruyoko裸判定修补](<well-orderness-zh/0191-Matrix-Hydra-0011-Pair Sequence System精确Buchholz序型与Naruyoko裸判定修补.pdf>)|[EN](<well-orderness-en/0191-Matrix-Hydra-0011-Exact Buchholz Type of the Pair Sequence System and Naruyoko's Raw Decision-Procedure Repair.pdf>)
1401|0192|[三行Trio Sequence System（BM4）的完整标准锥良序](<well-orderness-zh/0192-Matrix-Hydra-0012-三行Trio Sequence System（BM4）的完整标准锥良序.pdf>)|[EN](<well-orderness-en/0192-Matrix-Hydra-0012-Well-Ordering of the Three-Row Trio Sequence System under BM4.pdf>)
1402|0193|[BM1.1的真实六相无穷降链](well-orderness-zh/0193-Matrix-Hydra-0014-BM1.1的真实六相无穷降链.pdf)|[EN](<well-orderness-en/0193-Matrix-Hydra-0014-The Genuine Six-Phase Infinite Descent in BM1.1.pdf>)
1403|0194|[rTSS固定三行规则的标准无穷降链](well-orderness-zh/0194-Matrix-Hydra-0015-rTSS固定三行规则的标准无穷降链.pdf)|[EN](<well-orderness-en/0194-Matrix-Hydra-0015-Standard Infinite Descent in rTSS.pdf>)
1404|0195|[Bubby3修正版的真实六相无穷降链](well-orderness-zh/0195-Matrix-Hydra-0016-Bubby3修正版的真实六相无穷降链.pdf)|[EN](<well-orderness-en/0195-Matrix-Hydra-0016-The Genuine Infinite Descent in Bubby3’s Fix.pdf>)
1405|0196|[BM3.1.1重建版的无界跳跃与真实无穷降链](well-orderness-zh/0196-Matrix-Hydra-0017-BM3.1.1重建版的无界跳跃与真实无穷降链.pdf)|[EN](<well-orderness-en/0196-Matrix-Hydra-0017-Unbounded Jumps and Genuine Infinite Descent in a Reconstruction of BM3.1.1.pdf>)
1406|0197|[PsiCubed2初版软边界矩阵的真实无穷降链](well-orderness-zh/0197-Matrix-Hydra-0020-PsiCubed2初版软边界矩阵的真实无穷降链.pdf)|[EN](<well-orderness-en/0197-Matrix-Hydra-0020-Genuine Infinite Descent in PsiCubed2’s Original Soft-Boundary Matrix.pdf>)
1407|0198|[SSS Hydra严格继承PSS语法的不封闭](<well-orderness-zh/0198-Matrix-Hydra-0021-SSS Hydra严格继承PSS语法的不封闭.pdf>)|[EN](<well-orderness-en/0198-Matrix-Hydra-0021-Failure of Closure for SSS Hydra Inheriting the PSS Grammar.pdf>)
1408|0199|[SSS Hydra放宽跳级语法的真实无穷降链](<well-orderness-zh/0199-Matrix-Hydra-0022-SSS Hydra放宽跳级语法的真实无穷降链.pdf>)|[EN](<well-orderness-en/0199-Matrix-Hydra-0022-Genuine Infinite Descent in SSS Hydra with Grade-Jump Syntax.pdf>)
1409|0200|[Phyrion IBMS的无穷降链](<well-orderness-zh/0200-Matrix-Hydra-0023-Phyrion IBMS的无穷降链.pdf>)|[EN](<well-orderness-en/0200-Matrix-Hydra-0023-An Infinite Descending Chain in Phyrion IBMS.pdf>)
1410|0201|[Bashicu急矩阵标准比较非良序的已知森林证书](well-orderness-zh/0201-Matrix-Hydra-0024-Bashicu急矩阵标准比较非良序的已知森林证书.pdf)|[EN](<well-orderness-en/0201-Matrix-Hydra-0024-A Known Forest Certificate for Ill-Founded Standard Comparison in Bashicu Sudden Matrices.pdf>)
1411|0202|[BTBMS全标准良序及BLBMS相对切点](well-orderness-zh/0202-Matrix-Hydra-0026-BTBMS全标准良序及BLBMS相对切点.pdf)|[EN](<well-orderness-en/0202-Matrix-Hydra-0026-Whole Standard Well-Ordering of BTBMS and Its Relative BLBMS Cut.pdf>)
1412|0203|[Kirby–Paris经典九头蛇的任意头终止性](well-orderness-zh/0203-Matrix-Hydra-0029-Kirby–Paris经典九头蛇的任意头终止性.pdf)|[EN](<well-orderness-en/0203-Matrix-Hydra-0029-Arbitrary-Head Termination of the Classical Kirby–Paris Hydra.pdf>)
1413|0204|[Buchholz经典九头蛇的任意头终止定理与范围](well-orderness-zh/0204-Matrix-Hydra-0030-Buchholz经典九头蛇的任意头终止定理与范围.pdf)|[EN](<well-orderness-en/0204-Matrix-Hydra-0030-The Arbitrary-Head Termination Theorem for the Classical Buchholz Hydra.pdf>)
1414|0205|[Polymations原始九头蛇的全参数终止与新增标记字典良序](well-orderness-zh/0205-Matrix-Hydra-0051-Polymations原始九头蛇的全参数终止与新增标记字典良序.pdf)|[EN](<well-orderness-en/0205-Matrix-Hydra-0051-All-Parameter Termination of Polymations' Original Hydra and an Explicit Tagged-Lex Well-Order.pdf>)
1415|0206|[Polymations扩展九头蛇的真实基本列非总反例](well-orderness-zh/0206-Matrix-Hydra-0183-Polymations扩展九头蛇的真实基本列非总反例.pdf)|[EN](<well-orderness-en/0206-Matrix-Hydra-0183-A Genuine Fundamental-Sequence Failure in Polymations' Extended Hydra.pdf>)
1416|0207|[压缩稀疏矩阵的原极限入口缺枝](well-orderness-zh/0207-Matrix-Hydra-0189-压缩稀疏矩阵的原极限入口缺枝.pdf)|[EN](<well-orderness-en/0207-Matrix-Hydra-0189-A Missing Limit-Entry Case in Compressing Sparse Matrix (CSM).pdf>)
1417|0208|[溢出稀疏矩阵的原极限入口缺枝](well-orderness-zh/0208-Matrix-Hydra-0190-溢出稀疏矩阵的原极限入口缺枝.pdf)|[EN](<well-orderness-en/0208-Matrix-Hydra-0190-A Missing Limit-Entry Case in Overflowing Sparse Matrix (OSM).pdf>)
1418|0209|[PSS九头蛇对角标准域的精确Buchholz序型](well-orderness-zh/0209-Matrix-Hydra-0196-PSS九头蛇对角标准域的精确Buchholz序型.pdf)|[EN](<well-orderness-en/0209-Matrix-Hydra-0196-Exact Buchholz Order Type of the Diagonal Standard PSS Hydra Domain.pdf>)
1419|0210|[旧MM3从Limit出发的纯默认无穷严格降链](well-orderness-zh/0210-Matrix-Hydra-0198-旧MM3从Limit出发的纯默认无穷严格降链.pdf)|[EN](<well-orderness-en/0210-Matrix-Hydra-0198-A Pure Default Infinite Strict Descent from Limit in Historical MM3.pdf>)
1420|0211|[UPMS原版的标准式无穷降链](well-orderness-zh/0211-Matrix-Hydra-0202-UPMS原版的标准式无穷降链.pdf)|[EN](<well-orderness-en/0211-Matrix-Hydra-0202-An Infinite Standard Descending Chain in Original UPMS.pdf>)
1421|0212|[UPMS edit的标准式无穷降链](<well-orderness-zh/0212-Matrix-Hydra-0203-UPMS edit的标准式无穷降链.pdf>)|[EN](<well-orderness-en/0212-Matrix-Hydra-0203-An Infinite Standard Descending Chain in UPMS edit.pdf>)
1422|0213|[UPMS edit 2的标准式无穷降链与不总性](<well-orderness-zh/0213-Matrix-Hydra-0204-UPMS edit 2的标准式无穷降链与不总性.pdf>)|[EN](<well-orderness-en/0213-Matrix-Hydra-0204-An Infinite Standard Descending Chain and Non-totality in UPMS edit 2.pdf>)
1423|0214|[BLBMS v2默认标准域良序证明的规则与依赖](<well-orderness-zh/0214-Matrix-Hydra-0205-BLBMS v2默认标准域良序证明的规则与依赖.pdf>)|[EN](<well-orderness-en/0214-Matrix-Hydra-0205-The Fixed Default BLBMS v2 Standard Well-Order- Rules and Proof Dependencies.pdf>)
1424|0215|[鹤矩阵CMS的精确嫁接公式及全标准域良序性](well-orderness-zh/0215-Matrix-Hydra-0206-鹤矩阵CMS的精确嫁接公式及全标准域良序性.pdf)|[EN](<well-orderness-en/0215-Matrix-Hydra-0206-Exact Grafting and Well-Ordering of the Crane Matrix System.pdf>)
1425|0216|[BBMS的全标准良序及与BTBMS同序型](well-orderness-zh/0216-Matrix-Hydra-0209-BBMS的全标准良序及与BTBMS同序型.pdf)|[EN](<well-orderness-en/0216-Matrix-Hydra-0209-Well-Ordering of BBMS and Equality of Its Type with BTBMS.pdf>)
1426|0217|[三角种子BM4的真正标准域良序](well-orderness-zh/0217-Matrix-Hydra-0212-三角种子BM4的真正标准域良序.pdf)|[EN](<well-orderness-en/0217-Matrix-Hydra-0212-Well-Ordering of the True Triangular BM4 Standard Domain.pdf>)
1427|0218|[Dropping Hydra原版的比较降链与参数重选](<well-orderness-zh/0218-Matrix-Hydra-0213-Dropping Hydra原版的比较降链与参数重选.pdf>)|[EN](<well-orderness-en/0218-Matrix-Hydra-0213-Descending Comparison Chains and Re-selected Parameters in the Original Dropping Hydra.pdf>)
1428|0219|[Dropping九头蛇中文异文的黑叶分支缺口](well-orderness-zh/0219-Matrix-Hydra-0214-Dropping九头蛇中文异文的黑叶分支缺口.pdf)|[EN](<well-orderness-en/0219-Matrix-Hydra-0214-The Black-Leaf Rule Defect in the Chinese Dropping Hydra Variant.pdf>)
1429|0220|[StepMS的全标准良序及到BBMS的序嵌入](well-orderness-zh/0220-Matrix-Hydra-0215-StepMS的全标准良序及到BBMS的序嵌入.pdf)|[EN](<well-orderness-en/0220-Matrix-Hydra-0215-Whole Standard Well-Ordering of StepMS and Its Embedding into BBMS.pdf>)
1430|0221|[GMS v1的原语法缺口与Large真实后代总性](<well-orderness-zh/0221-Matrix-Hydra-0217-GMS v1的原语法缺口与Large真实后代总性.pdf>)|[EN](<well-orderness-en/0221-Matrix-Hydra-0217-A Syntax Defect and Totality of the Large Descendant Cone in GMS v1.pdf>)
1431|0222|[普通TBMS的完整标准良序及BTBMS闭初段同构](well-orderness-zh/0222-Matrix-Hydra-0218-普通TBMS的完整标准良序及BTBMS闭初段同构.pdf)|[EN](<well-orderness-en/0222-Matrix-Hydra-0218-Full Standard Well-Ordering of Ordinary TBMS and Isomorphism to a Closed BTBMS Initial Segment.pdf>)
1432|0223|[ωMN的短降链](well-orderness-zh/0223-Matrix-Hydra-0300-ωMN的短降链.pdf)|[EN](<well-orderness-en/0223-Matrix-Hydra-0300-A Short Descending Chain in ωMN.pdf>)
1433|0228|[普通ε₀MN全实际标准域的良序性](well-orderness-zh/0228-Matrix-Hydra-0306-普通ε₀MN全实际标准域的良序性.pdf)|[EN](<well-orderness-en/0228-Matrix-Hydra-0306-Well-Orderedness of the Full Actual Standard Domain of Ordinary ε₀MN.pdf>)
1434|0229|[强ε₀MN原始返回域的良序性与声明语法不封闭](well-orderness-zh/0229-Matrix-Hydra-0307-强ε₀MN原始返回域的良序性与声明语法不封闭.pdf)|[EN](<well-orderness-en/0229-Matrix-Hydra-0307-Well-Orderedness of Strong ε₀MN Raw Returns and Non-closure of Its Declared Grammar.pdf>)
1435|0230|[Carlson–Wilken加法一阶初等模式的正规比较良序](well-orderness-zh/0230-Matrix-Hydra-0326-Carlson–Wilken加法一阶初等模式的正规比较良序.pdf)|[EN](<well-orderness-en/0230-Matrix-Hydra-0326-Well-Ordering of Canonical Comparison in Additive First-Order Patterns of Resemblance.pdf>)
1436|0231|[Carlson–Wilken纯二阶初等模式的正规比较良序及序型](well-orderness-zh/0231-Matrix-Hydra-0327-Carlson–Wilken纯二阶初等模式的正规比较良序及序型.pdf)|[EN](<well-orderness-en/0231-Matrix-Hydra-0327-Well-Ordering and Type of Canonical Pure Second-Order Patterns of Resemblance.pdf>)
1437|0232|[PsiCubed2更新一严格边界矩阵的真实无穷降链](well-orderness-zh/0232-Matrix-Hydra-0330-PsiCubed2更新一严格边界矩阵的真实无穷降链.pdf)|[EN](<well-orderness-en/0232-Matrix-Hydra-0330-Genuine Infinite Descent in PsiCubed2’s Strict Update 1 Matrix.pdf>)
1438|0233|[Madore双色九头蛇的任意砍头全参数终止定理](well-orderness-zh/0233-Matrix-Hydra-0333-Madore双色九头蛇的任意砍头全参数终止定理.pdf)|[EN](<well-orderness-en/0233-Matrix-Hydra-0333-Termination of Madore's Two-Color Hydra for Arbitrary Head Choices and Finite Copy Counts.pdf>)
1439|0234|[Madore树图与波兰码的Jervell精确序型](well-orderness-zh/0234-Matrix-Hydra-0334-Madore树图与波兰码的Jervell精确序型.pdf)|[EN](<well-orderness-en/0234-Matrix-Hydra-0334-The Exact Jervell Order Type of Madore's Tree Diagrams and Polish Codes.pdf>)
1440|0235|[Madore原始Haskell的精确Buchholz序型及数值基本列](well-orderness-zh/0235-Matrix-Hydra-0335-Madore原始Haskell的精确Buchholz序型及数值基本列.pdf)|[EN](<well-orderness-en/0235-Matrix-Hydra-0335-Exact Buchholz Order Type and Numerical Fundamental Sequences of Madore’s Original Haskell.pdf>)
1441|0236|[旧BDM的真实双行无穷降链与恒参不终止](well-orderness-zh/0236-Matrix-Hydra-0338-旧BDM的真实双行无穷降链与恒参不终止.pdf)|[EN](<well-orderness-en/0236-Matrix-Hydra-0338-Genuine Two-Row Infinite Descent and Constant-Parameter Nontermination in Historical BDM.pdf>)
1442|0237|[Hassium小超限行列数的原式缺口及严格祖先补全](well-orderness-zh/0237-Matrix-Hydra-0341-Hassium小超限行列数的原式缺口及严格祖先补全.pdf)|[EN](<well-orderness-en/0237-Matrix-Hydra-0341-Literal Defect and Proper-Ancestor Completion of Hassium’s Small Transfinite Matrix System.pdf>)
1443|0238|[非驼峰BMS的全标准域良序性与一行精确截点](well-orderness-zh/0238-Matrix-Hydra-0344-非驼峰BMS的全标准域良序性与一行精确截点.pdf)|[EN](<well-orderness-en/0238-Matrix-Hydra-0344-Well-Ordering of the Non-Hump BMS and its Exact One-Row Cut.pdf>)
1444|0239|[Vulcaniz原始Rust的真实标准基本列非总反例](well-orderness-zh/0239-Matrix-Hydra-0345-Vulcaniz原始Rust的真实标准基本列非总反例.pdf)|[EN](<well-orderness-en/0239-Matrix-Hydra-0345-A Genuine Standard-Domain Totality Failure in the Original Rust Vulcaniz.pdf>)
1445|0240|[复制一次当后继BMS的全标准良序与精确低截点](well-orderness-zh/0240-Matrix-Hydra-0349-复制一次当后继BMS的全标准良序与精确低截点.pdf)|[EN](<well-orderness-en/0240-Matrix-Hydra-0349-Whole Standard Well-Ordering and Exact Low Cut of the Copy-once-as-successor BMS.pdf>)
1446|0241|[+1ΔBMS固定首升块读法的全标准良序](well-orderness-zh/0241-Matrix-Hydra-0350-+1ΔBMS固定首升块读法的全标准良序.pdf)|[EN](<well-orderness-en/0241-Matrix-Hydra-0350-Whole Standard Well-Ordering of +1ΔBMS with Identically Repeated Once-raised Blocks.pdf>)
1447|0242|[SSS九头蛇纯内部复制的两种无限反增读法](well-orderness-zh/0242-Matrix-Hydra-0354-SSS九头蛇纯内部复制的两种无限反增读法.pdf)|[EN](<well-orderness-en/0242-Matrix-Hydra-0354-Two Infinite Increasing Runs under Interior-only SSS Hydra Copying.pdf>)
1448|0243|[Amiko九头蛇历史占位比较的降链及七月论证缺口](well-orderness-zh/0243-Matrix-Hydra-0356-Amiko九头蛇历史占位比较的降链及七月论证缺口.pdf)|[EN](<well-orderness-en/0243-Matrix-Hydra-0356-Descending Chains of Amiko’s Historical Placeholder Comparison and the July Proof Gap.pdf>)
1449|0244|[锚定行图ARD skyline的全标准良序及旧版精确同构](<well-orderness-zh/0244-Matrix-Hydra-0358-锚定行图ARD skyline的全标准良序及旧版精确同构.pdf>)|[EN](<well-orderness-en/0244-Matrix-Hydra-0358-Whole Standard Well-Ordering and Exact Legacy Isomorphism for ARD Skyline.pdf>)
1450|0245|[Kuma九头蛇的总基本列、递归标准域与绝对低截点](well-orderness-zh/0245-Matrix-Hydra-0362-Kuma九头蛇的总基本列、递归标准域与绝对低截点.pdf)|[EN](<well-orderness-en/0245-Matrix-Hydra-0362-Total Fundamental Sequences, Recursive Standard Membership and Absolute Low Cuts for Kuma Hydra.pdf>)
1451|0246|[Hexirp BM4.1原印规则的全有限行展开良基性](<well-orderness-zh/0246-Matrix-Hydra-0366-Hexirp BM4.1原印规则的全有限行展开良基性.pdf>)|[EN](<well-orderness-en/0246-Matrix-Hydra-0366-Well-Founded Expansions of Hexirp’s Literal BM4.1 Rule.pdf>)
1452|0247|[Hexirp BM4.1保第0份修读与全标准域良序性](<well-orderness-zh/0247-Matrix-Hydra-0367-Hexirp BM4.1保第0份修读与全标准域良序性.pdf>)|[EN](<well-orderness-en/0247-Matrix-Hydra-0367-Well-Ordering of the BM4.1 Revision Preserving Copy Zero.pdf>)

</details>

<details>
<summary>序列记号 · 原序号 0248–0308（60 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1453|0248|[Vulcaniz Waffle固定翻译的真标准基本列非总反例](<well-orderness-zh/0248-Sequence-0311-Vulcaniz Waffle固定翻译的真标准基本列非总反例.pdf>)|[EN](<well-orderness-en/0248-Sequence-0311-Genuine Standard Fundamental-Sequence Non-totality in Waffle Vulcaniz.pdf>)
1454|0249|[固定1-Y序列的原定义与全标准良序定理考证](well-orderness-zh/0249-Sequence-0001-固定1-Y序列的原定义与全标准良序定理考证.pdf)|[EN](<well-orderness-en/0249-Sequence-0001-The fixed 1-Y sequence- definition and established well-order theorem.pdf>)
1455|0250|[固定0-Y与BM4的公开全标准互译和良序](well-orderness-zh/0250-Sequence-0002-固定0-Y与BM4的公开全标准互译和良序.pdf)|[EN](<well-orderness-en/0250-Sequence-0002-Fixed 0-Y and BM4- established standard-domain conjugacy and well-ordering.pdf>)
1456|0251|[固定弱岩浆ω-Y的全标准良序与精确种子秩](well-orderness-zh/0251-Sequence-0003-固定弱岩浆ω-Y的全标准良序与精确种子秩.pdf)|[EN](<well-orderness-en/0251-Sequence-0003-Fixed Weak-Magma ω-Y- established well-ordering and exact seed ranks.pdf>)
1457|0252|[固定中岩浆ω-Y的全标准良序与精确种子秩](well-orderness-zh/0252-Sequence-0004-固定中岩浆ω-Y的全标准良序与精确种子秩.pdf)|[EN](<well-orderness-en/0252-Sequence-0004-Fixed Medium-Magma ω-Y- established well-ordering and exact seed ranks.pdf>)
1458|0253|[固定强岩浆ω-Y的全标准良序与精确种子秩](well-orderness-zh/0253-Sequence-0005-固定强岩浆ω-Y的全标准良序与精确种子秩.pdf)|[EN](<well-orderness-en/0253-Sequence-0005-Fixed Strong-Magma ω-Y- established well-ordering and exact seed ranks.pdf>)
1459|0254|[Naruyoko官方ω-Y的成功展开良基定理与边界](well-orderness-zh/0254-Sequence-0006-Naruyoko官方ω-Y的成功展开良基定理与边界.pdf)|[EN](<well-orderness-en/0254-Sequence-0006-Official Naruyoko ω-Y- well-foundedness of successful expansions and its limits.pdf>)
1460|0255|[初等序列系统PrSS的完整标准语法与ε₀序型](well-orderness-zh/0255-Sequence-0010-初等序列系统PrSS的完整标准语法与ε₀序型.pdf)|[EN](<well-orderness-en/0255-Sequence-0010-Primitive Sequence System- complete standard syntax and epsilon-zero order type.pdf>)
1461|0256|[祖先链HPrSS的正规标准式与固定Waffle精确共轭](well-orderness-zh/0256-Sequence-0011-祖先链HPrSS的正规标准式与固定Waffle精确共轭.pdf)|[EN](<well-orderness-en/0256-Sequence-0011-Ancestor-chain HPrSS- normal standard forms and exact Waffle conjugacy.pdf>)
1462|0257|[通常LPrSS的精确有限Veblen序型](well-orderness-zh/0257-Sequence-0012-通常LPrSS的精确有限Veblen序型.pdf)|[EN](<well-orderness-en/0257-Sequence-0012-The Exact Finite Veblen Order Type of Ordinary LPrSS.pdf>)
1463|0258|[负一Y的全展开良基性及精确PrSS同构](well-orderness-zh/0258-Sequence-0013-负一Y的全展开良基性及精确PrSS同构.pdf)|[EN](<well-orderness-en/0258-Sequence-0013-Full Expansion Well-Foundedness and Exact PrSS Isomorphism of Minus-One Y.pdf>)
1464|0259|[超限负一Y的递归良序与精确Γ₀序型](well-orderness-zh/0259-Sequence-0014-超限负一Y的递归良序与精确Γ₀序型.pdf)|[EN](<well-orderness-en/0259-Sequence-0014-Recursive Well-Ordering and Exact Γ₀ Order Type of Transfinite Minus-One Y.pdf>)
1465|0261|[有限弱亚配对序列全标准良序](well-orderness-zh/0261-Sequence-0016-有限弱亚配对序列全标准良序.pdf)|[EN](<well-orderness-en/0261-Sequence-0016-Well-Ordering of the Finite Weak Subspecies Pair Sequence System.pdf>)
1466|0262|[二移位LPrSS的标准总性及前缀阶梯](well-orderness-zh/0262-Sequence-0040-二移位LPrSS的标准总性及前缀阶梯.pdf)|[EN](<well-orderness-en/0262-Sequence-0040-Two-shifted LPrSS- totality and the true prefix ladder.pdf>)
1467|0263|[TrSS分组的精确消去和标准单步总性](well-orderness-zh/0263-Sequence-0041-TrSS分组的精确消去和标准单步总性.pdf)|[EN](<well-orderness-en/0263-Sequence-0041-Exact Elimination of Grouping and Standard Single-Step Totality in TrSS.pdf>)
1468|0264|[Weak FSS全标准域的反射良序性](<well-orderness-zh/0264-Sequence-0042-Weak FSS全标准域的反射良序性.pdf>)|[EN](<well-orderness-en/0264-Sequence-0042-Reflection Well-Ordering and Totality of the Complete Weak FSS Standard Domain.pdf>)
1469|0265|[FSS v1.1标准基本列的不终止及局部修补](<well-orderness-zh/0265-Sequence-0044-FSS v1.1标准基本列的不终止及局部修补.pdf>)|[EN](<well-orderness-en/0265-Sequence-0044-Nontermination of a Standard Fundamental Sequence in FSS v1.1 and a Conservative Local Repair.pdf>)
1470|0266|[BrSS的真实无穷降链](well-orderness-zh/0266-Sequence-0062-BrSS的真实无穷降链.pdf)|[EN](<well-orderness-en/0266-Sequence-0062-A Genuine Infinite Descending Chain in BrSS.pdf>)
1471|0267|[GpSS默认二代祖先版全标准良序与所有固定参数首切点](well-orderness-zh/0267-Sequence-0107-GpSS默认二代祖先版全标准良序与所有固定参数首切点.pdf)|[EN](<well-orderness-en/0267-Sequence-0107-Complete Well-Ordering of Default Grandparent GpSS and the Common First Cut for Fixed Parameters.pdf>)
1472|0268|[反Y v1.2的真实七步无穷循环](<well-orderness-zh/0268-Sequence-0122-反Y v1.2的真实七步无穷循环.pdf>)|[EN](<well-orderness-en/0268-Sequence-0122-A Genuine Seven-Step Infinite Cycle in Backwards Y v1.2.pdf>)
1473|0269|[Stepping-Down的全参数总性与两个完整良序截点](well-orderness-zh/0269-Sequence-0123-Stepping-Down的全参数总性与两个完整良序截点.pdf)|[EN](<well-orderness-en/0269-Sequence-0123-Stepping-Down- total natural-parameter steps and two complete well-ordered initial segments.pdf>)
1474|0270|[n-SuperSudden预览版的全合法词单步总性](well-orderness-zh/0270-Sequence-0128-n-SuperSudden预览版的全合法词单步总性.pdf)|[EN](<well-orderness-en/0270-Sequence-0128-Single-Step Totality on Legal Words in the n-SuperSudden Preview.pdf>)
1475|0271|[反Y后续版的全单步边界与旧循环隔离](well-orderness-zh/0271-Sequence-0131-反Y后续版的全单步边界与旧循环隔离.pdf)|[EN](<well-orderness-en/0271-Sequence-0131-Single-Step Boundaries of Later Backwards Y Versions and Isolation of the Old Cycle.pdf>)
1476|0272|[单行BHM（HSS）的正规语法与有限生成判定](well-orderness-zh/0272-Sequence-0166-单行BHM（HSS）的正规语法与有限生成判定.pdf)|[EN](<well-orderness-en/0272-Sequence-0166-One-row BHM (HSS)- syntactic standard forms and finite generation.pdf>)
1477|0273|[PPS1真实无穷降链与递归标准成员](well-orderness-zh/0273-Sequence-0177-PPS1真实无穷降链与递归标准成员.pdf)|[EN](<well-orderness-en/0273-Sequence-0177-Genuine Infinite Descent and Recursive Standard Membership in PPS1.pdf>)
1478|0274|[PPS4的完整地址块初段、相对运输及递归判定](well-orderness-zh/0274-Sequence-0181-PPS4的完整地址块初段、相对运输及递归判定.pdf)|[EN](<well-orderness-en/0274-Sequence-0181-PPS4- complete address-block initial segments, relative transport, and recursive recognition.pdf>)
1479|0275|[RRSS的历史阶商规则及已报道降链的精确边界](well-orderness-zh/0275-Sequence-0203-RRSS的历史阶商规则及已报道降链的精确边界.pdf)|[EN](<well-orderness-en/0275-Sequence-0203-RRSS- historical quotient rules and the limits of a reported descending chain.pdf>)
1480|0276|[连续父项序列的总性、成员判定及完整艾普西隆初段](well-orderness-zh/0276-Sequence-0295-连续父项序列的总性、成员判定及完整艾普西隆初段.pdf)|[EN](<well-orderness-en/0276-Sequence-0295-Continuous Parent Sequence- totality, membership, and complete epsilon initial segments.pdf>)
1481|0277|[SFSS完整艾普西隆初段至εω](well-orderness-zh/0277-Sequence-0297-SFSS完整艾普西隆初段至εω.pdf)|[EN](<well-orderness-en/0277-Sequence-0297-Complete Epsilon Initial Segments of SFSS through Epsilon-Omega.pdf>)
1482|0278|[NBrSS标准不总性与保守修补](well-orderness-zh/0278-Sequence-0309-NBrSS标准不总性与保守修补.pdf)|[EN](<well-orderness-en/0278-Sequence-0309-Standard Non-Totality and a Conservative Repair for NBrSS.pdf>)
1483|0279|[FSS v1.2的空前缀缺口及局部修补](<well-orderness-zh/0279-Sequence-0310-FSS v1.2的空前缀缺口及局部修补.pdf>)|[EN](<well-orderness-en/0279-Sequence-0310-The Empty-Prefix Failure in FSS v1.2 and a Conservative Local Repair.pdf>)
1484|0280|[有限标签worm的完整良序](well-orderness-zh/0280-Sequence-0312-有限标签worm的完整良序.pdf)|[EN](<well-orderness-en/0280-Sequence-0312-The Complete Well-Ordering of the Finite-Label Worm.pdf>)
1485|0281|[Shifted Weak FSS的全标准自然基本列总性](<well-orderness-zh/0281-Sequence-0313-Shifted Weak FSS的全标准自然基本列总性.pdf>)|[EN](<well-orderness-en/0281-Sequence-0313-Total natural fundamental sequences of the Shifted Weak FSS.pdf>)
1486|0282|[超限LPrSS的全标准良序与精确Γ₀](well-orderness-zh/0282-Sequence-0314-超限LPrSS的全标准良序与精确Γ₀.pdf)|[EN](<well-orderness-en/0282-Sequence-0314-Complete Standard Well-Ordering and Exact Γ₀ Type of Transfinite LPrSS.pdf>)
1487|0283|[Waffle L0-Y的单步总性与原比较器非全性](<well-orderness-zh/0283-Sequence-0315-Waffle L0-Y的单步总性与原比较器非全性.pdf>)|[EN](<well-orderness-en/0283-Sequence-0315-Waffle L0-Y- total steps and a defect in comparison totality.pdf>)
1488|0284|[TrSS worm全标准域的Veblen良序秩](<well-orderness-zh/0284-Sequence-0316-TrSS worm全标准域的Veblen良序秩.pdf>)|[EN](<well-orderness-en/0284-Sequence-0316-A Veblen Rank for the Complete Standard Domain of TrSS Worm.pdf>)
1489|0285|[三移位LPrSS的全真实标准单步总性](well-orderness-zh/0285-Sequence-0317-三移位LPrSS的全真实标准单步总性.pdf)|[EN](<well-orderness-en/0285-Sequence-0317-Three-shifted LPrSS- total standard steps and strict descent.pdf>)
1490|0286|[Shifted HPrSS的父链总性与严格下降](<well-orderness-zh/0286-Sequence-0318-Shifted HPrSS的父链总性与严格下降.pdf>)|[EN](<well-orderness-en/0286-Sequence-0318-Shifted HPrSS- finite parent search and total strictly decreasing steps.pdf>)
1491|0287|[Strong HPrSS的真实无穷降链与恒参不终止](<well-orderness-zh/0287-Sequence-0319-Strong HPrSS的真实无穷降链与恒参不终止.pdf>)|[EN](<well-orderness-en/0287-Sequence-0319-Genuine Infinite Descent and Constant-Parameter Nontermination in Strong HPrSS.pdf>)
1492|0288|[RCSS与Weak RCSS的全标准良序](<well-orderness-zh/0288-Sequence-0320-RCSS与Weak RCSS的全标准良序.pdf>)|[EN](<well-orderness-en/0288-Sequence-0320-Complete Standard Well-Ordering of RCSS and Weak RCSS.pdf>)
1493|0289|[Parent Sequence的展平动态及真实异形比较反例](<well-orderness-zh/0289-Sequence-0322-Parent Sequence的展平动态及真实异形比较反例.pdf>)|[EN](<well-orderness-en/0289-Sequence-0322-Parent Sequence- flattening conjugacy and a true failure of structural antisymmetry.pdf>)
1494|0290|[MSS默认全有理偏移的真实无穷降链](well-orderness-zh/0290-Sequence-0323-MSS默认全有理偏移的真实无穷降链.pdf)|[EN](<well-orderness-en/0290-Sequence-0323-Genuine Infinite Descent for Every Rational Default Offset in MSS.pdf>)
1495|0291|[Waffle LPSS数对序列的全标准单步总性](<well-orderness-zh/0291-Sequence-0324-Waffle LPSS数对序列的全标准单步总性.pdf>)|[EN](<well-orderness-en/0291-Sequence-0324-Totality and strictness of the fixed Waffle LPSS pair-sequence rule.pdf>)
1496|0292|[GPrSS-UPS星标分组的全单步总性](well-orderness-zh/0292-Sequence-0325-GPrSS-UPS星标分组的全单步总性.pdf)|[EN](<well-orderness-en/0292-Sequence-0325-All-Parameter Single-Step Totality of Star-Grouped GPrSS-UPS.pdf>)
1497|0293|[CHPrSS正规折叠森林的全标准良序与类型总性](well-orderness-zh/0293-Sequence-0326-CHPrSS正规折叠森林的全标准良序与类型总性.pdf)|[EN](<well-orderness-en/0293-Sequence-0326-Normal Collapsing Forests- Complete Standard Well-Ordering and Type Totality of CHPrSS.pdf>)
1498|0294|[QSeq原生展开的全定义性及精确EBO绝对初段](well-orderness-zh/0294-Sequence-0327-QSeq原生展开的全定义性及精确EBO绝对初段.pdf)|[EN](<well-orderness-en/0294-Sequence-0327-QSeq- total native steps and an exact absolute extended-Buchholz segment.pdf>)
1499|0295|[TQSeq的全参数总性、真实可达桥及正规候选编码](well-orderness-zh/0295-Sequence-0328-TQSeq的全参数总性、真实可达桥及正规候选编码.pdf)|[EN](<well-orderness-en/0295-Sequence-0328-TQSeq- total steps, reachability, and normal candidate coding.pdf>)
1500|0296|[LHSS真实无穷降链与递归成员判定](well-orderness-zh/0296-Sequence-0329-LHSS真实无穷降链与递归成员判定.pdf)|[EN](<well-orderness-en/0296-Sequence-0329-Genuine Infinite Descent and Recursive Membership in LHSS.pdf>)
1501|0297|[RFSS固定版的真实定义域缺口、严格性及局部修复](well-orderness-zh/0297-Sequence-0330-RFSS固定版的真实定义域缺口、严格性及局部修复.pdf)|[EN](<well-orderness-en/0297-Sequence-0330-A genuine domain defect in RFSS, strictness of successful steps, and a local repair.pdf>)
1502|0298|[WSS合法词缺口与真实标准单步总性](well-orderness-zh/0298-Sequence-0331-WSS合法词缺口与真实标准单步总性.pdf)|[EN](<well-orderness-en/0298-Sequence-0331-A Raw-Syntax Gap and Genuine Standard Single-Step Totality in WSS.pdf>)
1503|0299|[LPRRS的真实种子等址缺口](well-orderness-zh/0299-Sequence-0332-LPRRS的真实种子等址缺口.pdf)|[EN](<well-orderness-en/0299-Sequence-0332-A Reachable Equal-Address Gap in LPRRS.pdf>)
1504|0300|[负二Y的精确标准序型](well-orderness-zh/0300-Sequence-0334-负二Y的精确标准序型.pdf)|[EN](<well-orderness-en/0300-Sequence-0334-The Exact Standard Order Type of Finite Minus-Two Y.pdf>)
1505|0301|[RSS v2.0的全标准单步、递归成员与ε₀初段](<well-orderness-zh/0301-Sequence-0335-RSS v2.0的全标准单步、递归成员与ε₀初段.pdf>)|[EN](<well-orderness-en/0301-Sequence-0335-RSS v2.0- total standard steps, decidable membership, and the epsilon-zero initial segment.pdf>)
1506|0302|[Naruyoko固定0-Y三种实现的全单步及官方源界线](well-orderness-zh/0302-Sequence-0336-Naruyoko固定0-Y三种实现的全单步及官方源界线.pdf)|[EN](<well-orderness-en/0302-Sequence-0336-Naruyoko's three fixed 0-Y implementations- total single steps and version boundaries.pdf>)
1507|0303|[原Buchholz数列的全标准良序、命名全总与软件接口边界](well-orderness-zh/0303-Sequence-0338-原Buchholz数列的全标准良序、命名全总与软件接口边界.pdf)|[EN](<well-orderness-en/0303-Sequence-0338-Complete Standard Well-Ordering and Naming Totality of the Original Buchholz Sequence, with Software.pdf>)
1508|0304|[SPpSs原式终止与斜坡正规完成](well-orderness-zh/0304-Sequence-0339-SPpSs原式终止与斜坡正规完成.pdf)|[EN](<well-orderness-en/0304-Sequence-0339-SPpSs- Original Numerical Termination and the Slope-Prefix Completion.pdf>)
1509|0305|[新LPpS的原式缺陷与例一致补全](well-orderness-zh/0305-Sequence-0341-新LPpS的原式缺陷与例一致补全.pdf)|[EN](<well-orderness-en/0305-Sequence-0341-New LPpS- Printed Recursion Defects and an Example-Consistent Completion.pdf>)
1510|0306|[BOS有限欧米伽幂的正规完成](well-orderness-zh/0306-Sequence-0343-BOS有限欧米伽幂的正规完成.pdf)|[EN](<well-orderness-en/0306-Sequence-0343-A Normal Completion of the Finite Omega-Power Fragment of BOS.pdf>)
1511|0307|[Hexirp历史Y数列的构山接口缺口与DPN局部补全](well-orderness-zh/0307-Sequence-extra-HEXIRP-DPN-Hexirp历史Y数列的构山接口缺口与DPN局部补全.pdf)|[EN](<well-orderness-en/0307-Sequence-extra-HEXIRP-DPN-Historical Hexirp Y sequences- mountain-interface defects and a local DPN completion.pdf>)
1512|0308|[Polymations弱大配对数列的投影总性及与SPSS的区别](well-orderness-zh/0308-Sequence-extra-POLY-WLPS-Polymations弱大配对数列的投影总性及与SPSS的区别.pdf)|[EN](<well-orderness-en/0308-Sequence-extra-POLY-WLPS-Polymations' Weak Large Pair Sequence- projection totality and a distinction from SPSS.pdf>)

</details>

<details>
<summary>历史版本与原始定义 · 原序号 0310–0383（74 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1513|0310|[KPnd固定图稿的最高层步长分母缺口](well-orderness-zh/0310-H001-KPnd-KPnd固定图稿的最高层步长分母缺口.pdf)|[EN](<well-orderness-en/0310-H001-KPnd-The missing highest-level step length in KPnd.pdf>)
1514|0311|[pPMPN两固定历史版的坐标及复制接口审计](well-orderness-zh/0311-H002-pPMPN-20260209-pPMPN两固定历史版的坐标及复制接口审计.pdf)|[EN](<well-orderness-en/0311-H002-pPMPN-20260209-pPMPN- an audit of the coordinate and copying interfaces.pdf>)
1515|0312|[hPMPN原稿的自然坐标类型与自由提升参数](well-orderness-zh/0312-H003-hPMPN-20260215-hPMPN原稿的自然坐标类型与自由提升参数.pdf)|[EN](<well-orderness-en/0312-H003-hPMPN-20260215-hPMPN- natural-coordinate types and the free lifting parameter.pdf>)
1516|0313|[upPMPN：固定旧派生版的隐藏父项缺口](well-orderness-zh/0313-H004-upPMPN-upPMPN：固定旧派生版的隐藏父项缺口.pdf)|[EN](<well-orderness-en/0313-H004-upPMPN-upPMPN- the inherited hidden-parent ambiguity.pdf>)
1517|0314|[spPMPN：固定旧派生版的隐藏父项缺口](well-orderness-zh/0314-H005-spPMPN-spPMPN：固定旧派生版的隐藏父项缺口.pdf)|[EN](<well-orderness-en/0314-H005-spPMPN-spPMPN- the inherited hidden-parent ambiguity.pdf>)
1518|0315|[MpPMPN：固定旧派生版的隐藏父项缺口](well-orderness-zh/0315-H006-MpPMPN-MpPMPN：固定旧派生版的隐藏父项缺口.pdf)|[EN](<well-orderness-en/0315-H006-MpPMPN-MpPMPN- the inherited hidden-parent ambiguity.pdf>)
1519|0316|[Taranovsky递归不可达度原三元记号的裸降列与首ε0正规初段](well-orderness-zh/0316-H007-DoRI-2020-Taranovsky递归不可达度原三元记号的裸降列与首ε0正规初段.pdf)|[EN](<well-orderness-en/0316-H007-DoRI-2020-Taranovsky's degrees of recursive inaccessibility- raw comparison descent and the first epsilon cut.pdf>)
1520|0317|[DoRI 2020首ε0正规基本列补全](<well-orderness-zh/0317-H008-DoRI-low-completion-DoRI 2020首ε0正规基本列补全.pdf>)|[EN](<well-orderness-en/0317-H008-DoRI-low-completion-A complete low epsilon-zero fundamental-sequence language for DoRI.pdf>)
1521|0318|[FPT首个真实塔种子的展开缺口](well-orderness-zh/0318-H009-FPT-FPT首个真实塔种子的展开缺口.pdf)|[EN](<well-orderness-en/0318-H009-FPT-The unspecified expansion of FPT's first genuine tower.pdf>)
1522|0319|[CCF初稿的固定点指标与低极限接口](well-orderness-zh/0319-H010-CCF-old4908-CCF初稿的固定点指标与低极限接口.pdf)|[EN](<well-orderness-en/0319-H010-CCF-old4908-Fixed-point indices and the low limit interface in the first CCF draft.pdf>)
1523|0320|[IUN原数学图稿的双重索引缺口](well-orderness-zh/0320-H011-IUN-original-IUN原数学图稿的双重索引缺口.pdf)|[EN](<well-orderness-en/0320-H011-IUN-original-Two indexing defects in the first declared limit approximation of IUN.pdf>)
1524|0321|[IUN明确修补版的真实无穷降链与全标准域最大良序初段](well-orderness-zh/0321-H012-IUN-repaired-IUN明确修补版的真实无穷降链与全标准域最大良序初段.pdf)|[EN](<well-orderness-en/0321-H012-IUN-repaired-Actual infinite descent and the exact maximal well-ordered initial segment of repaired IUN.pdf>)
1525|0322|[FOS729首个极限入口的定义缺口](well-orderness-zh/0322-H013-FOS729-FOS729首个极限入口的定义缺口.pdf)|[EN](<well-orderness-en/0322-H013-FOS729-A literal definition gap at the first declared approximation of FOS729.pdf>)
1526|0323|[FOS729阉割版首个极限入口的定义缺口](well-orderness-zh/0323-H014-FOS729-cut-FOS729阉割版首个极限入口的定义缺口.pdf)|[EN](<well-orderness-en/0323-H014-FOS729-cut-A literal definition gap at the first declared approximation of FOS729 (cut-down edition).pdf>)
1527|0324|[zFOS首入口的低阶展开判据缺口](well-orderness-zh/0324-H015-zFOS-zFOS首入口的低阶展开判据缺口.pdf)|[EN](<well-orderness-en/0324-H015-zFOS-The missing low-order expansion criterion at the first declared approximation of zFOS.pdf>)
1528|0325|[FOS911原自然支系的精确校准及第二入口根集缺口](well-orderness-zh/0325-H016-FOS911-FOS911原自然支系的精确校准及第二入口根集缺口.pdf)|[EN](<well-orderness-en/0325-H016-FOS911-Exact natural-branch calibration and the second-approximation root-set gap in FOS911.pdf>)
1529|0326|[FOS910原自然支系的精确校准及第二入口根集缺口](well-orderness-zh/0326-H017-FOS910-FOS910原自然支系的精确校准及第二入口根集缺口.pdf)|[EN](<well-orderness-en/0326-H017-FOS910-Exact natural-branch calibration and the second-approximation root-set gap in FOS910.pdf>)
1530|0327|[三阶PAS第二个有限种子的父母项查找缺口](well-orderness-zh/0327-H018-PAS3-三阶PAS第二个有限种子的父母项查找缺口.pdf)|[EN](<well-orderness-en/0327-H018-PAS3-Failure of the parent-mother lookup at the second finite approximation of three-order PAS.pdf>)
1531|0328|[FOS812原自然支系的精确校准及第二入口低值折叠](well-orderness-zh/0328-H019-FOS812-FOS812原自然支系的精确校准及第二入口低值折叠.pdf)|[EN](<well-orderness-en/0328-H019-FOS812-Exact natural-branch calibration and collapse of the second approximation in FOS812.pdf>)
1532|0329|[bFOS20240304原稿自然支系的精确校准](well-orderness-zh/0329-H020-bFOS-20240304-bFOS20240304原稿自然支系的精确校准.pdf)|[EN](<well-orderness-en/0329-H020-bFOS-20240304-Exact natural-branch calibration of bFOS (2024-03-04 paper).pdf>)
1533|0330|[bFOSWiki oldid4733自然支系的精确校准与文法冲突](<well-orderness-zh/0330-H021-bFOS-Wiki4733-bFOSWiki oldid4733自然支系的精确校准与文法冲突.pdf>)|[EN](<well-orderness-en/0330-H021-bFOS-Wiki4733-Exact natural-branch calibration and grammar conflict of bFOS (wiki revision 4733).pdf>)
1534|0331|[弱DLON固定原定义的字面缺口](well-orderness-zh/0331-H022-DLON-weak-弱DLON固定原定义的字面缺口.pdf)|[EN](<well-orderness-en/0331-H022-DLON-weak-Literal definition gaps of the fixed weak DLON.pdf>)
1535|0332|[强DLON固定原定义的字面缺口](well-orderness-zh/0332-H023-DLON-strong-强DLON固定原定义的字面缺口.pdf)|[EN](<well-orderness-en/0332-H023-DLON-strong-Literal definition gaps of the fixed strong DLON.pdf>)
1536|0333|[中DLON固定原定义的字面缺口](well-orderness-zh/0333-H024-DLON-medium-中DLON固定原定义的字面缺口.pdf)|[EN](<well-orderness-en/0333-H024-DLON-medium-Literal definition gaps of the fixed medium DLON.pdf>)
1537|0334|[FOSnn 20240224去核还核的原始信息缺口](<well-orderness-zh/0334-H025-FOSnn-20240224-FOSnn 20240224去核还核的原始信息缺口.pdf>)|[EN](<well-orderness-en/0334-H025-FOSnn-20240224-Raw reconstruction ambiguity in FOSnn 20240224.pdf>)
1538|0335|[FOSnn 20240228去核还核的原始信息缺口与自然种子退化](<well-orderness-zh/0335-H026-FOSnn-20240228-FOSnn 20240228去核还核的原始信息缺口与自然种子退化.pdf>)|[EN](<well-orderness-en/0335-H026-FOSnn-20240228-Raw reconstruction ambiguity and the natural-limit semantic bottleneck in FOSnn 20240228.pdf>)
1539|0336|[M21的原始无穷降列与真实低域良序](well-orderness-zh/0336-H027-M21-M21的原始无穷降列与真实低域良序.pdf)|[EN](<well-orderness-en/0336-H027-M21-Raw infinite comparison descent and exact low-domain well-ordering of M21.pdf>)
1540|0337|[M22两函数限制的原始无穷降列与真实低域良序](well-orderness-zh/0337-H028-M22-M22两函数限制的原始无穷降列与真实低域良序.pdf)|[EN](<well-orderness-en/0337-H028-M22-Raw infinite comparison descent and exact low-domain well-ordering of M22两函数限制.pdf>)
1541|0338|[LMN的原始无穷降列与真实低域良序](well-orderness-zh/0338-H029-LMN-LMN的原始无穷降列与真实低域良序.pdf)|[EN](<well-orderness-en/0338-H029-LMN-Raw infinite comparison descent and exact low-domain well-ordering of LMN.pdf>)
1542|0339|[LON的原始无穷降列与真实低域良序](well-orderness-zh/0339-H030-LON-LON的原始无穷降列与真实低域良序.pdf)|[EN](<well-orderness-en/0339-H030-LON-Raw infinite comparison descent and exact low-domain well-ordering of LON.pdf>)
1543|0340|[Hypcos Catching旧层界的缺失转换](<well-orderness-zh/0340-H031-Catching-Hypcos-2018-Hypcos Catching旧层界的缺失转换.pdf>)|[EN](<well-orderness-en/0340-H031-Catching-Hypcos-2018-Missing cross-level conversion in Hypcos’s 2018 Catching attempt.pdf>)
1544|0341|[Ynought Catching历史草案的重叠基本列](<well-orderness-zh/0341-H032-Catching-Ynought-2019-Ynought Catching历史草案的重叠基本列.pdf>)|[EN](<well-orderness-en/0341-H032-Catching-Ynought-2019-Overlapping fundamental-sequence clauses in Ynought’s 2019 Catching attempt.pdf>)
1545|0342|[Strong FFFZ 2.5c旧定义的低阶两种缺口](<well-orderness-zh/0342-H033-FFFZ25c-Strong-Strong FFFZ 2.5c旧定义的低阶两种缺口.pdf>)|[EN](<well-orderness-en/0342-H033-FFFZ25c-Strong-Low-order definition gaps of Strong FFFZ 2.5c.pdf>)
1546|0343|[Actual FFFZ 2.5c旧定义的低阶两种缺口](<well-orderness-zh/0343-H034-FFFZ25c-Actual-Actual FFFZ 2.5c旧定义的低阶两种缺口.pdf>)|[EN](<well-orderness-en/0343-H034-FFFZ25c-Actual-Low-order definition gaps of Actual FFFZ 2.5c.pdf>)
1547|0344|[Weak FFFZ 2.5c旧定义的低阶两种缺口](<well-orderness-zh/0344-H035-FFFZ25c-Weak-Weak FFFZ 2.5c旧定义的低阶两种缺口.pdf>)|[EN](<well-orderness-en/0344-H035-FFFZ25c-Weak-Low-order definition gaps of Weak FFFZ 2.5c.pdf>)
1548|0345|[Strong FFFZ 2.5d旧定义的低阶两种缺口](<well-orderness-zh/0345-H036-FFFZ25d-Strong-Strong FFFZ 2.5d旧定义的低阶两种缺口.pdf>)|[EN](<well-orderness-en/0345-H036-FFFZ25d-Strong-Low-order definition gaps of Strong FFFZ 2.5d.pdf>)
1549|0346|[Actual FFFZ 2.5d旧定义的低阶两种缺口](<well-orderness-zh/0346-H037-FFFZ25d-Actual-Actual FFFZ 2.5d旧定义的低阶两种缺口.pdf>)|[EN](<well-orderness-en/0346-H037-FFFZ25d-Actual-Low-order definition gaps of Actual FFFZ 2.5d.pdf>)
1550|0347|[Weak FFFZ 2.5d旧定义的低阶两种缺口](<well-orderness-zh/0347-H038-FFFZ25d-Weak-Weak FFFZ 2.5d旧定义的低阶两种缺口.pdf>)|[EN](<well-orderness-en/0347-H038-FFFZ25d-Weak-Low-order definition gaps of Weak FFFZ 2.5d.pdf>)
1551|0348|[FFFZ新编1.0.0公审1a真低入口的原定义缺口](well-orderness-zh/0348-H039-FFFZ100-P-FFFZ新编1.0.0公审1a真低入口的原定义缺口.pdf)|[EN](<well-orderness-en/0348-H039-FFFZ100-P-FFFZ 1.0.0 (public review 1a)- literal low-entrance interface audit.pdf>)
1552|0349|[FFFZ新编1.0.1复审1真低入口的原定义缺口](well-orderness-zh/0349-H040-FFFZ101-R-FFFZ新编1.0.1复审1真低入口的原定义缺口.pdf)|[EN](<well-orderness-en/0349-H040-FFFZ101-R-FFFZ 1.0.1 (second review 1)- literal low-entrance interface audit.pdf>)
1553|0350|[FFFZ新编1.0.1公审2真低入口的原定义缺口](well-orderness-zh/0350-H041-FFFZ101-P-FFFZ新编1.0.1公审2真低入口的原定义缺口.pdf)|[EN](<well-orderness-en/0350-H041-FFFZ101-P-FFFZ 1.0.1 (public review 2)- literal low-entrance interface audit.pdf>)
1554|0351|[FFFZ新编1.0.2公审1首带标签低锥精确校准](well-orderness-zh/0351-H042-FFFZ102-P-FFFZ新编1.0.2公审1首带标签低锥精确校准.pdf)|[EN](<well-orderness-en/0351-H042-FFFZ102-P-FFFZ 1.0.2 (public review 1)- exact first labeled low cone.pdf>)
1555|0352|[FFFZ real英文提案的确切单标签低模型及原兼容接口缺口](<well-orderness-zh/0352-H043-FFFZ-real-FFFZ real英文提案的确切单标签低模型及原兼容接口缺口.pdf>)|[EN](<well-orderness-en/0352-H043-FFFZ-real-The exact one-label low model and composite-argument gap of the English FFFZ real proposal.pdf>)
1556|0353|[DcN扩展记号的Γ₀递归正规补全与两级低语法](well-orderness-zh/0353-H044-DcN-completion-DcN扩展记号的Γ₀递归正规补全与两级低语法.pdf)|[EN](<well-orderness-en/0353-H044-DcN-completion-Recursive normal completion of extended DcN through Γ₀.pdf>)
1557|0354|[Stage Array固定定义的原接口与低域分析](<well-orderness-zh/0354-H045-Stage-Stage Array固定定义的原接口与低域分析.pdf>)|[EN](<well-orderness-en/0354-H045-Stage-Exact interfaces and low-domain analysis of Stage Array.pdf>)
1558|0355|[Descending Stage Array固定定义的原接口与低域分析](<well-orderness-zh/0355-H046-DescendingStage-Descending Stage Array固定定义的原接口与低域分析.pdf>)|[EN](<well-orderness-en/0355-H046-DescendingStage-Exact interfaces and low-domain analysis of Descending Stage Array.pdf>)
1559|0356|[Side Nesting Stage Array固定定义的原接口与低域分析](<well-orderness-zh/0356-H047-SideNestingStage-Side Nesting Stage Array固定定义的原接口与低域分析.pdf>)|[EN](<well-orderness-en/0356-H047-SideNestingStage-Exact interfaces and low-domain analysis of Side Nesting Stage Array.pdf>)
1560|0357|[Stage纯零正规完成固定定义的原接口与低域分析](well-orderness-zh/0357-H048-Stage-zero-completion-Stage纯零正规完成固定定义的原接口与低域分析.pdf)|[EN](<well-orderness-en/0357-H048-Stage-zero-completion-Exact interfaces and low-domain analysis of Stage纯零正规完成.pdf>)
1561|0358|[Strong FFFZ 20250726固定规则的核与兼容接口及低锥](<well-orderness-zh/0358-H049-FFFZ4560-Strong-Strong FFFZ 20250726固定规则的核与兼容接口及低锥.pdf>)|[EN](<well-orderness-en/0358-H049-FFFZ4560-Strong-Kernel, compatibility and actual low cone of the fixed 2025-07-26 Strong FFFZ.pdf>)
1562|0359|[Actual FFFZ 20250726固定规则的核与兼容接口及低锥](<well-orderness-zh/0359-H050-FFFZ4560-Actual-Actual FFFZ 20250726固定规则的核与兼容接口及低锥.pdf>)|[EN](<well-orderness-en/0359-H050-FFFZ4560-Actual-Kernel, compatibility and actual low cone of the fixed 2025-07-26 Actual FFFZ.pdf>)
1563|0360|[Weak FFFZ 20250726固定规则的核与兼容接口及低锥](<well-orderness-zh/0360-H051-FFFZ4560-Weak-Weak FFFZ 20250726固定规则的核与兼容接口及低锥.pdf>)|[EN](<well-orderness-en/0360-H051-FFFZ4560-Weak-Kernel, compatibility and actual low cone of the fixed 2025-07-26 Weak FFFZ.pdf>)
1564|0361|[FFFZ早期兼容修订稿的有指标后继分支缺口](well-orderness-zh/0361-H052-FFFZ-early-FFFZ早期兼容修订稿的有指标后继分支缺口.pdf)|[EN](<well-orderness-en/0361-H052-FFFZ-early-The missing indexed successor-argument branch in the early FFFZ compatibility revision.pdf>)
1565|0362|[TON普通Passthrough扩展非良序](well-orderness-zh/0362-H053-TON-MP-TON普通Passthrough扩展非良序.pdf)|[EN](<well-orderness-en/0362-H053-TON-MP-Non-well-ordering of the ordinary passthrough extension of Taranovsky's main notation.pdf>)
1566|0363|[TON(M)固定实现的缓存接口与真实ε₀低域](<well-orderness-zh/0363-H054-TON-M-TON(M)固定实现的缓存接口与真实ε₀低域.pdf>)|[EN](<well-orderness-en/0363-H054-TON-M-TON(M)- fixed software query interface and true ε₀ low domain.pdf>)
1567|0364|[TON(MC)固定实现的缓存接口与真实ε₀低域](<well-orderness-zh/0364-H055-TON-MC-TON(MC)固定实现的缓存接口与真实ε₀低域.pdf>)|[EN](<well-orderness-en/0364-H055-TON-MC-TON(MC)- fixed software query interface and true ε₀ low domain.pdf>)
1568|0365|[TON(MPC)固定实现的缓存接口与真实ε₀低域](<well-orderness-zh/0365-H056-TON-MPC-TON(MPC)固定实现的缓存接口与真实ε₀低域.pdf>)|[EN](<well-orderness-en/0365-H056-TON-MPC-TON(MPC)- fixed software query interface and true ε₀ low domain.pdf>)
1569|0366|[TON(I)固定实现的缓存接口与真实ε₀低域](<well-orderness-zh/0366-H057-TON-I-TON(I)固定实现的缓存接口与真实ε₀低域.pdf>)|[EN](<well-orderness-en/0366-H057-TON-I-TON(I)- fixed software query interface and true ε₀ low domain.pdf>)
1570|0367|[TON(IBP)固定实现的缓存接口与真实ε₀低域](<well-orderness-zh/0367-H058-TON-IBP-TON(IBP)固定实现的缓存接口与真实ε₀低域.pdf>)|[EN](<well-orderness-en/0367-H058-TON-IBP-TON(IBP)- fixed software query interface and true ε₀ low domain.pdf>)
1571|0368|[TON(DR)固定原实现的缓存、绝对低域与反射截点](<well-orderness-zh/0368-H059-TON-DR-TON(DR)固定原实现的缓存、绝对低域与反射截点.pdf>)|[EN](<well-orderness-en/0368-H059-TON-DR-TON(DR)- fixed implementation, actual low segment and reflection cutpoints.pdf>)
1572|0369|[TON(DRC)固定原实现的缓存、绝对低域与反射截点](<well-orderness-zh/0369-H060-TON-DRC-TON(DRC)固定原实现的缓存、绝对低域与反射截点.pdf>)|[EN](<well-orderness-en/0369-H060-TON-DRC-TON(DRC)- fixed implementation, actual low segment and reflection cutpoints.pdf>)
1573|0370|[TON(DRP)固定原实现的缓存、绝对低域与反射截点](<well-orderness-zh/0370-H061-TON-DRP-TON(DRP)固定原实现的缓存、绝对低域与反射截点.pdf>)|[EN](<well-orderness-en/0370-H061-TON-DRP-TON(DRP)- fixed implementation, actual low segment and reflection cutpoints.pdf>)
1574|0371|[TON(DRPC)固定原实现的缓存、绝对低域与反射截点](<well-orderness-zh/0371-H062-TON-DRPC-TON(DRPC)固定原实现的缓存、绝对低域与反射截点.pdf>)|[EN](<well-orderness-en/0371-H062-TON-DRPC-TON(DRPC)- fixed implementation, actual low segment and reflection cutpoints.pdf>)
1575|0372|[TON四种DR的共同证明附卷：从艾普西隆到Γω绝对截点](well-orderness-zh/0372-H063-TON-DR-shared-TON四种DR的共同证明附卷：从艾普西隆到Γω绝对截点.pdf)|[EN](<well-orderness-en/0372-H063-TON-DR-shared-Common proof volume for four TON reflection variants- absolute epsilon through Gamma-omega cuts.pdf>)
1576|0373|[strict fz旧规则与首标签的ε₀低锥](<well-orderness-zh/0373-H064-strict-fz-strict fz旧规则与首标签的ε₀低锥.pdf>)|[EN](<well-orderness-en/0373-H064-strict-fz-Historical strict fz and the ε₀ first-label cone.pdf>)
1577|0374|[qwerty BOS的原定义义务](<well-orderness-zh/0374-H065-BOS-qwerty BOS的原定义义务.pdf>)|[EN](<well-orderness-en/0374-H065-BOS-Definitional obligations of qwerty BOS.pdf>)
1578|0375|[Alice TMS2.1.121100比较的父图盲点](<well-orderness-zh/0375-H066-TMS-Alice TMS2.1.121100比较的父图盲点.pdf>)|[EN](<well-orderness-en/0375-H066-TMS-Alice TMS 2.1.121100 comparison omits a parent pointer.pdf>)
1579|0376|[FFFZ两代一般I条件的精确长度与扩展秩](well-orderness-zh/0376-H067-FFFZ-I-shared-FFFZ两代一般I条件的精确长度与扩展秩.pdf)|[EN](<well-orderness-en/0376-H067-FFFZ-I-shared-Two generations of FFFZ condition I- exact lengths and extension ranks.pdf>)
1580|0377|[FFFZ山峰补丁的无限路径判据及精确低秩](well-orderness-zh/0377-H068-FFFZ-mountain-patch-FFFZ山峰补丁的无限路径判据及精确低秩.pdf)|[EN](<well-orderness-en/0377-H068-FFFZ-mountain-patch-The FFFZ mountain patch- infinite paths and exact low rank.pdf>)
1581|0378|[Catching全扩展的坍缩参数与唯一列障碍](well-orderness-zh/0378-H069-Catching-full-Catching全扩展的坍缩参数与唯一列障碍.pdf)|[EN](<well-orderness-en/0378-H069-Catching-full-Full Catching extension- collapse parameter and unique-sequence obstructions.pdf>)
1582|0379|[原DcN无r简写的不同值碰撞](well-orderness-zh/0379-H070-DcN-original-原DcN无r简写的不同值碰撞.pdf)|[EN](<well-orderness-en/0379-H070-DcN-original-Distinct ordinal values sharing a single historical r-free DcN word.pdf>)
1583|0380|[TON(M)第一层主系统的BH文献良序定界](<well-orderness-zh/0380-H071-TON-M1-paper-TON(M)第一层主系统的BH文献良序定界.pdf>)|[EN](<well-orderness-en/0380-H071-TON-M1-paper-TON(M) first main-system level- Bachmann–Howard literature scope.pdf>)
1584|0381|[TON(BP)基本C₀、C₁、C₂的ZFC良序定理](<well-orderness-zh/0381-H072-TON-BP-C012-TON(BP)基本C₀、C₁、C₂的ZFC良序定理.pdf>)|[EN](<well-orderness-en/0381-H072-TON-BP-C012-TON(BP) basic C0, C1 and C2- the ZFC well-order theorem.pdf>)
1585|0382|[TON(BP)无反射配置全指标系的条件良序](<well-orderness-zh/0382-H073-TON-BP-full-TON(BP)无反射配置全指标系的条件良序.pdf>)|[EN](<well-orderness-en/0382-H073-TON-BP-full-TON(BP) full indexed system without configurations- conditional well-order.pdf>)
1586|0383|[TON(BP)反射配置每个有限层的文献良序](<well-orderness-zh/0383-H074-TON-BP-reflective-finite-TON(BP)反射配置每个有限层的文献良序.pdf>)|[EN](<well-orderness-en/0383-H074-TON-BP-reflective-finite-TON(BP) reflection configurations- the literature theorem at each fixed finite level.pdf>)

</details>

<details>
<summary>基本列、比较规则与实现 · 原序号 0384–0460（77 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1587|0384|[非限制三的全双输入基本列总性与合法下降](well-orderness-zh/0384-Address-google-0031-非限制三的全双输入基本列总性与合法下降.pdf)|[EN](<well-orderness-en/0384-Address-google-0031-Non-Restricted Three- Complete Expansion and Admissible Decrease.pdf>)
1588|0385|[Rpakr地址记号的原比较降链、全实际终止与递归后锥](well-orderness-zh/0385-Address-google-0106-Rpakr地址记号的原比较降链、全实际终止与递归后锥.pdf)|[EN](<well-orderness-en/0385-Address-google-0106-Rpakr Address- Raw Descending Chain, Complete Expansion Termination, and Recursive Cones.pdf>)
1589|0386|[二移位ψ原数学的全基本列总性与合法下降](well-orderness-zh/0386-Address-google-0107-二移位ψ原数学的全基本列总性与合法下降.pdf)|[EN](<well-orderness-en/0386-Address-google-0107-Historical Two-Shifted Psi- Complete Expansion and Admissible Decrease.pdf>)
1590|0387|[二移位Ωψ原数学的类型边界与Γ₀以前完整标准截点](well-orderness-zh/0387-Address-google-0108-二移位Ωψ原数学的类型边界与Γ₀以前完整标准截点.pdf)|[EN](<well-orderness-en/0387-Address-google-0108-Historical Two-Shifted Omega-Psi- Type Boundary and Complete Standard Cuts through Gamma Zero.pdf>)
1591|0388|[弱超强二元记号I的原始比较降链](well-orderness-zh/0388-Address-google-0111-弱超强二元记号I的原始比较降链.pdf)|[EN](<well-orderness-en/0388-Address-google-0111-Weak Superstrong Binary Notation I- Raw Comparison Descending Chain.pdf>)
1592|0389|[弱超强二元记号II的原始比较降链](well-orderness-zh/0389-Address-google-0112-弱超强二元记号II的原始比较降链.pdf)|[EN](<well-orderness-en/0389-Address-google-0112-Weak Superstrong Binary Notation II- Raw Comparison Descending Chain.pdf>)
1593|0390|[弱超强二元记号III的原始比较降链](well-orderness-zh/0390-Address-google-0113-弱超强二元记号III的原始比较降链.pdf)|[EN](<well-orderness-en/0390-Address-google-0113-Weak Superstrong Binary Notation III- Raw Comparison Descending Chain.pdf>)
1594|0391|[有限Address公式的明确截尾完成及PrSS序型](well-orderness-zh/0391-Address-google-0126-有限Address公式的明确截尾完成及PrSS序型.pdf)|[EN](<well-orderness-en/0391-Address-google-0126-Finite Address Formula- Explicit Prefix Completion and PrSS Order Type.pdf>)
1595|0392|[Gaoji第2级G序列的定义障碍](well-orderness-zh/0392-Address-google-0127-Gaoji第2级G序列的定义障碍.pdf)|[EN](<well-orderness-en/0392-Address-google-0127-Definition Obstructions in Gaoji’s Level-2 G Sequence.pdf>)
1596|0393|[三变量三函数标准基本列的真实定义缺口](well-orderness-zh/0393-Address-google-0128-三变量三函数标准基本列的真实定义缺口.pdf)|[EN](<well-orderness-en/0393-Address-google-0128-A Genuine Missing Standard Fundamental-Sequence Clause in the Three-Variable San Function.pdf>)
1597|0394|[LLAH零级Climbing分析的两个校准冲突](well-orderness-zh/0394-Address-google-0135-LLAH零级Climbing分析的两个校准冲突.pdf)|[EN](<well-orderness-en/0394-Address-google-0135-LLAH-0 Climbing Method- Two Calibration Inconsistencies.pdf>)
1598|0395|[有限Basic @的全求值及动态终止](<well-orderness-zh/0395-Address-google-0141-有限Basic @的全求值及动态终止.pdf>)|[EN](<well-orderness-en/0395-Address-google-0141-Finite Basic @- Complete Evaluation and Dynamic Termination.pdf>)
1599|0396|[旧双变量〇函数原展开与比较守卫](well-orderness-zh/0396-Address-google-0142-旧双变量〇函数原展开与比较守卫.pdf)|[EN](<well-orderness-en/0396-Address-google-0142-Earlier Two-Variable 〇- Expansion and Comparison Guard.pdf>)
1600|0397|[双变量〇函数的完整ζ₀正规形](well-orderness-zh/0397-Address-google-0143-双变量〇函数的完整ζ₀正规形.pdf)|[EN](<well-orderness-en/0397-Address-google-0143-Two-Variable 〇- Complete Zeta-Zero Normal Forms.pdf>)
1601|0398|[双变量〇数列的完整ζ₀互译](well-orderness-zh/0398-Address-google-0144-双变量〇数列的完整ζ₀互译.pdf)|[EN](<well-orderness-en/0398-Address-google-0144-Two-Variable 〇 Sequence- Complete Zeta-Zero Conjugacy.pdf>)
1602|0399|[旧版超限变量〇的完整Γ₀标准良序](well-orderness-zh/0399-Address-google-0145-旧版超限变量〇的完整Γ₀标准良序.pdf)|[EN](<well-orderness-en/0399-Address-google-0145-Earlier Transfinite-Variable 〇- Complete Gamma-Zero Standard Well-Order.pdf>)
1603|0400|[主修订版超限变量〇的完整Γ₀标准良序](well-orderness-zh/0400-Address-google-0146-主修订版超限变量〇的完整Γ₀标准良序.pdf)|[EN](<well-orderness-en/0400-Address-google-0146-Revised Transfinite-Variable 〇- Complete Gamma-Zero Standard Well-Order.pdf>)
1604|0401|[一变量〇的完整递归良序与精确序型](well-orderness-zh/0401-Address-google-0147-一变量〇的完整递归良序与精确序型.pdf)|[EN](<well-orderness-en/0401-Address-google-0147-One-Variable 〇- Complete Recursive Well-Ordering and Exact Order Type.pdf>)
1605|0402|[早期原稿多变量〇的真实缺口及有限Veblen修补](well-orderness-zh/0402-Address-google-0148-早期原稿多变量〇的真实缺口及有限Veblen修补.pdf)|[EN](<well-orderness-en/0402-Address-google-0148-Earlier Manuscript Multivariable 〇- Genuine Defect and Finite-Veblen Completion.pdf>)
1606|0403|[后续主词条多变量〇的真实缺口及有限Veblen修补](well-orderness-zh/0403-Address-google-0149-后续主词条多变量〇的真实缺口及有限Veblen修补.pdf)|[EN](<well-orderness-en/0403-Address-google-0149-Later Main Article Multivariable 〇- Genuine Defect and Finite-Veblen Completion.pdf>)
1607|0404|[Patcail平坦地址矩阵的源码缺口及BM4严格补全](well-orderness-zh/0404-Address-google-0156-Patcail平坦地址矩阵的源码缺口及BM4严格补全.pdf)|[EN](<well-orderness-en/0404-Address-google-0156-Patcail Flat Address Matrices- Source Defects and Exact BM4 Completion.pdf>)
1608|0405|[NON正规二叉记号的全域良序](well-orderness-zh/0405-Address-google-0157-NON正规二叉记号的全域良序.pdf)|[EN](<well-orderness-en/0405-Address-google-0157-Well-Ordering the Standard Binary Syntax of NON.pdf>)
1609|0406|[AlexJN修改上箭头的有限全求值及历史边界](well-orderness-zh/0406-Address-google-0158-AlexJN修改上箭头的有限全求值及历史边界.pdf)|[EN](<well-orderness-en/0406-Address-google-0158-AlexJN Modified Up-Arrows- Complete Finite Evaluation and Historical Boundaries.pdf>)
1610|0407|[问号记号Multi-Basic的真实求值循环](well-orderness-zh/0407-Address-google-0159-问号记号Multi-Basic的真实求值循环.pdf)|[EN](<well-orderness-en/0407-Address-google-0159-A Genuine Evaluation Cycle in Multi-Basic QMN.pdf>)
1611|0408|[维数问号记号的原接口缺口](well-orderness-zh/0408-Address-google-0160-维数问号记号的原接口缺口.pdf)|[EN](<well-orderness-en/0408-Address-google-0160-Original Interface Gaps in Dimensional QMN.pdf>)
1612|0409|[Yus v1固定历史谱表的精确校准冲突](<well-orderness-zh/0409-Address-google-0161-Yus v1固定历史谱表的精确校准冲突.pdf>)|[EN](<well-orderness-en/0409-Address-google-0161-Yus v1- Exact Conflict in the Historical Calibration Table.pdf>)
1613|0410|[Yus v1-integrated固定历史谱表的精确校准冲突](<well-orderness-zh/0410-Address-google-0162-Yus v1-integrated固定历史谱表的精确校准冲突.pdf>)|[EN](<well-orderness-en/0410-Address-google-0162-Yus v1-integrated- Exact Conflict in the Historical Calibration Table.pdf>)
1614|0411|[Yus v2-part1固定历史谱表的精确校准冲突](<well-orderness-zh/0411-Address-google-0163-Yus v2-part1固定历史谱表的精确校准冲突.pdf>)|[EN](<well-orderness-en/0411-Address-google-0163-Yus v2-part1- Exact Conflict in the Historical Calibration Table.pdf>)
1615|0412|[Yus v3-part1固定历史谱表的精确校准冲突](<well-orderness-zh/0412-Address-google-0165-Yus v3-part1固定历史谱表的精确校准冲突.pdf>)|[EN](<well-orderness-en/0412-Address-google-0165-Yus v3-part1- Exact Conflict in the Historical Calibration Table.pdf>)
1616|0413|[OCAOAC原词名校准冲突与明确括号树完成](well-orderness-zh/0413-Address-google-0167-OCAOAC原词名校准冲突与明确括号树完成.pdf)|[EN](<well-orderness-en/0413-Address-google-0167-OCAOAC- Name Calibration Conflict and Explicit Bracket-Tree Completion.pdf>)
1617|0414|[二移位Ωψ固定实现的真实单步与无界检测](well-orderness-zh/0414-Address-google-0168-二移位Ωψ固定实现的真实单步与无界检测.pdf)|[EN](<well-orderness-en/0414-Address-google-0168-Fixed Two-Shifted Omega-Psi- Genuine Expansion and Unbounded Search.pdf>)
1618|0415|[二移位ψ固定实现的全双输入总性与无界检测](well-orderness-zh/0415-Address-google-0169-二移位ψ固定实现的全双输入总性与无界检测.pdf)|[EN](<well-orderness-en/0415-Address-google-0169-Fixed Two-Shifted Psi- Complete Expansion and Unbounded Search.pdf>)
1619|0416|[PPCN全标准良序及精确艾普西隆极限](well-orderness-zh/0416-Address-google-0170-PPCN全标准良序及精确艾普西隆极限.pdf)|[EN](<well-orderness-en/0416-Address-google-0170-The Exact Epsilon Limit and Standard Well-Ordering of PPCN.pdf>)
1620|0417|[WPCN全标准良序及递归零分隔正规形](well-orderness-zh/0417-Address-google-0171-WPCN全标准良序及递归零分隔正规形.pdf)|[EN](<well-orderness-en/0417-Address-google-0171-The Full Standard Well-Ordering and Recursive Zero-Delimited Grammar of WPCN.pdf>)
1621|0418|[NotCollapsing I的真实低锥与无界查找缺口](<well-orderness-zh/0418-Address-google-0172-NotCollapsing I的真实低锥与无界查找缺口.pdf>)|[EN](<well-orderness-en/0418-Address-google-0172-Exact Low Cone and Unbounded Membership Failure in NotCollapsing I.pdf>)
1622|0419|[NotCollapsing II的真实低锥与无界查找缺口](<well-orderness-zh/0419-Address-google-0173-NotCollapsing II的真实低锥与无界查找缺口.pdf>)|[EN](<well-orderness-en/0419-Address-google-0173-Exact Low Cone and Unbounded Membership Failure in NotCollapsing II.pdf>)
1623|0420|[一阶上升ψ固定软件的真实比较非线性](well-orderness-zh/0420-Address-google-0174-一阶上升ψ固定软件的真实比较非线性.pdf)|[EN](<well-orderness-en/0420-Address-google-0174-Fixed 1AscendingPsi- Genuine Standard Comparison Failure.pdf>)
1624|0421|[二阶探索ψ固定软件的全双输入总性与查找非总](well-orderness-zh/0421-Address-google-0175-二阶探索ψ固定软件的全双输入总性与查找非总.pdf)|[EN](<well-orderness-en/0421-Address-google-0175-Fixed 2OrderSearchPsi- Complete Two-Input Expansion and Nontotal Search.pdf>)
1625|0422|[三变量虫ψ固定软件的和式缺口与无界查找](well-orderness-zh/0422-Address-google-0176-三变量虫ψ固定软件的和式缺口与无界查找.pdf)|[EN](<well-orderness-en/0422-Address-google-0176-Fixed Three-Variable Worm Psi- List Defect and Unbounded Search.pdf>)
1626|0423|[二阶探索ψ原数学的全基本列与数值漏支](well-orderness-zh/0423-Address-google-0177-二阶探索ψ原数学的全基本列与数值漏支.pdf)|[EN](<well-orderness-en/0423-Address-google-0177-Historical 2025 Two-Order Search Psi- Complete Expansion and Numerical Boundary.pdf>)
1627|0424|[三变量虫ψ原数学的全双输入基本列总性](well-orderness-zh/0424-Address-google-0178-三变量虫ψ原数学的全双输入基本列总性.pdf)|[EN](<well-orderness-en/0424-Address-google-0178-Historical Three-Variable Worm Psi- Full Two-Input Expansion Totality.pdf>)
1628|0425|[真正Upgrading原数学的安全标准子语法及原接口缺口](well-orderness-zh/0425-Address-google-0179-真正Upgrading原数学的安全标准子语法及原接口缺口.pdf)|[EN](<well-orderness-en/0425-Address-google-0179-Historical Upgrading Psi- Safe Standard Syntax and Original Interface Defect.pdf>)
1629|0426|[真正Upgrading固定软件的安全标准子语法及原接口缺口](well-orderness-zh/0426-Address-google-0180-真正Upgrading固定软件的安全标准子语法及原接口缺口.pdf)|[EN](<well-orderness-en/0426-Address-google-0180-Fixed Software Upgrading Psi- Safe Standard Syntax and Original Interface Defect.pdf>)
1630|0427|[较早英文修订弱升级ψ的全基本列总性与真低锥](well-orderness-zh/0427-Address-google-0181-较早英文修订弱升级ψ的全基本列总性与真低锥.pdf)|[EN](<well-orderness-en/0427-Address-google-0181-Earlier English Weakly Upgrading Psi- Totality and the Genuine Low Cone.pdf>)
1631|0428|[稍后日文及同式实际实现弱升级ψ的全基本列总性与真低锥](well-orderness-zh/0428-Address-google-0182-稍后日文及同式实际实现弱升级ψ的全基本列总性与真低锥.pdf)|[EN](<well-orderness-en/0428-Address-google-0182-Later Japanese and Matching Software Weakly Upgrading Psi- Totality and the Genuine Low Cone.pdf>)
1632|0429|[Subspecies primitive K-worm ψ的真实种子无界查找缺口](<well-orderness-zh/0429-Address-google-0183-Subspecies primitive K-worm ψ的真实种子无界查找缺口.pdf>)|[EN](<well-orderness-en/0429-Address-google-0183-A Genuine Seed-Based Unbounded Search Failure in Subspecies primitive K-worm ψ.pdf>)
1633|0430|[Subspecies primitive P-worm ψ的真实种子无界查找缺口](<well-orderness-zh/0430-Address-google-0184-Subspecies primitive P-worm ψ的真实种子无界查找缺口.pdf>)|[EN](<well-orderness-en/0430-Address-google-0184-A Genuine Seed-Based Unbounded Search Failure in Subspecies primitive P-worm ψ.pdf>)
1634|0431|[Unrestricted P-worm ψ的真实种子无界查找缺口](<well-orderness-zh/0431-Address-google-0185-Unrestricted P-worm ψ的真实种子无界查找缺口.pdf>)|[EN](<well-orderness-en/0431-Address-google-0185-A Genuine Seed-Based Unbounded Search Failure in Unrestricted P-worm ψ.pdf>)
1635|0432|[亚原始阶差数列的最大良序部及完整定理](well-orderness-zh/0432-Address-google-0186-亚原始阶差数列的最大良序部及完整定理.pdf)|[EN](<well-orderness-en/0432-Address-google-0186-Subspecies Primitive Difference Sequences- Exact Good Domain, Termination and Order-Type Bounds.pdf>)
1636|0433|[亚原始阶差ψ原数学定义的辅助接口缺口](well-orderness-zh/0433-Address-google-0187-亚原始阶差ψ原数学定义的辅助接口缺口.pdf)|[EN](<well-orderness-en/0433-Address-google-0187-Subspecies Primitive Difference Psi- Auxiliary Interface Defects in the Mathematical Definition.pdf>)
1637|0434|[亚原始阶差ψ固定软件的接口缺口与真实种子扫描](well-orderness-zh/0434-Address-google-0188-亚原始阶差ψ固定软件的接口缺口与真实种子扫描.pdf)|[EN](<well-orderness-en/0434-Address-google-0188-Subspecies Primitive Difference Psi- Software Interfaces and Genuine Seed Search.pdf>)
1638|0435|[早期英文弱xψ的基本列类型与纯参数总性](well-orderness-zh/0435-Address-google-0189-早期英文弱xψ的基本列类型与纯参数总性.pdf)|[EN](<well-orderness-en/0435-Address-google-0189-Early English Weak x-Psi- Type Closure and Pure-Parameter Totality.pdf>)
1639|0436|[稍后日文弱xψ的基本列类型与纯参数总性](well-orderness-zh/0436-Address-google-0190-稍后日文弱xψ的基本列类型与纯参数总性.pdf)|[EN](<well-orderness-en/0436-Address-google-0190-Later Japanese Weak x-Psi- Type Closure and Pure-Parameter Totality.pdf>)
1640|0437|[固定实际软件弱xψ的基本列类型与纯参数总性](well-orderness-zh/0437-Address-google-0191-固定实际软件弱xψ的基本列类型与纯参数总性.pdf)|[EN](<well-orderness-en/0437-Address-google-0191-Fixed Software Weak x-Psi- Type Closure and Pure-Parameter Totality.pdf>)
1641|0438|[Double-ψ固定实现的真实塔列与无界查找缺口](well-orderness-zh/0438-Address-google-0192-Double-ψ固定实现的真实塔列与无界查找缺口.pdf)|[EN](<well-orderness-en/0438-Address-google-0192-Exact Seed Towers and an Unbounded Search Failure in Double-ψ.pdf>)
1642|0439|[Embedded exponentiation ψ固定实现的真实塔列与无界查找缺口](<well-orderness-zh/0439-Address-google-0193-Embedded exponentiation ψ固定实现的真实塔列与无界查找缺口.pdf>)|[EN](<well-orderness-en/0439-Address-google-0193-Exact Seed Towers and an Unbounded Search Failure in Embedded exponentiation ψ.pdf>)
1643|0440|[Weak Kψ的真实低锥、无界查询与保守补全](<well-orderness-zh/0440-Address-google-0194-Weak Kψ的真实低锥、无界查询与保守补全.pdf>)|[EN](<well-orderness-en/0440-Address-google-0194-Weak K-ψ- Seed Cone, Membership Search and Conservative Completion.pdf>)
1644|0441|[Strong Kψ的真实低锥、无界查询与保守补全](<well-orderness-zh/0441-Address-google-0195-Strong Kψ的真实低锥、无界查询与保守补全.pdf>)|[EN](<well-orderness-en/0441-Address-google-0195-Strong K-ψ- Seed Cone, Membership Search and Conservative Completion.pdf>)
1645|0442|[虫ψ真实生成域的比较无穷降列](well-orderness-zh/0442-Address-google-0196-虫ψ真实生成域的比较无穷降列.pdf)|[EN](<well-orderness-en/0442-Address-google-0196-An Infinite Comparison Descent in the Generated Domain of Worm ψ.pdf>)
1646|0443|[二阶探索再定式化数列的真入口循环及最小补全](well-orderness-zh/0443-Address-google-0197-二阶探索再定式化数列的真入口循环及最小补全.pdf)|[EN](<well-orderness-en/0443-Address-google-0197-The Entry-Point Cycle and Minimal Repair of the 2026 Search Sequence.pdf>)
1647|0444|[二阶探索再定式化ψ的真缺枝及保守补全](well-orderness-zh/0444-Address-google-0198-二阶探索再定式化ψ的真缺枝及保守补全.pdf)|[EN](<well-orderness-en/0444-Address-google-0198-A Genuine Missing Clause and Explicit Completion of the 2026 Search ψ.pdf>)
1648|0445|[CTN的Church–Kleene最大良序部](well-orderness-zh/0445-Address-google-0199-CTN的Church–Kleene最大良序部.pdf)|[EN](<well-orderness-en/0445-Address-google-0199-The Church–Kleene Well-Ordered Part of CTN.pdf>)
1649|0446|[Laver Table Yarn 条件有效良预序考证](<well-orderness-zh/0446-Address-google-0200-Laver Table Yarn 条件有效良预序考证.pdf>)|[EN](<well-orderness-en/0446-Address-google-0200-Laver Table Yarn- Conditional Effective Well-Preorder.pdf>)
1650|0447|[Basic Laver Pattern指定母项的条件秩考证](<well-orderness-zh/0447-Address-google-0201-Basic Laver Pattern指定母项的条件秩考证.pdf>)|[EN](<well-orderness-en/0447-Address-google-0201-Basic Laver Pattern- Conditional Rank at the Specified Root.pdf>)
1651|0448|[无限Basic Laver Pattern的条件根良基与裸复制接口](<well-orderness-zh/0448-Address-google-0202-无限Basic Laver Pattern的条件根良基与裸复制接口.pdf>)|[EN](<well-orderness-en/0448-Address-google-0202-Infinite Basic Laver Pattern- Conditional Root Termination and Raw Copy Interface.pdf>)
1652|0449|[Freighter首版探索ψ的真实自然域和原裸递归缺口](well-orderness-zh/0449-Address-google-0203-Freighter首版探索ψ的真实自然域和原裸递归缺口.pdf)|[EN](<well-orderness-en/0449-Address-google-0203-Freighter’s First Search Psi- Genuine Natural Domain and Raw Recursion Defect.pdf>)
1653|0450|[Indexed Extended Buchholz 固定探索ψ的真实极限递归缺口与种子修补](<well-orderness-zh/0450-Address-google-0204-Indexed Extended Buchholz 固定探索ψ的真实极限递归缺口与种子修补.pdf>)|[EN](<well-orderness-en/0450-Address-google-0204-Indexed Extended Buchholz Search Psi- Genuine Limit Recursion Defect and Seed Completion.pdf>)
1654|0451|[First-Level Two-Search 固定探索ψ的真实极限递归缺口与种子修补](<well-orderness-zh/0451-Address-google-0205-First-Level Two-Search 固定探索ψ的真实极限递归缺口与种子修补.pdf>)|[EN](<well-orderness-en/0451-Address-google-0205-First-Level Two-Search Search Psi- Genuine Limit Recursion Defect and Seed Completion.pdf>)
1655|0452|[First-Level One-to-Two-Search 固定探索ψ的真实极限递归缺口与种子修补](<well-orderness-zh/0452-Address-google-0206-First-Level One-to-Two-Search 固定探索ψ的真实极限递归缺口与种子修补.pdf>)|[EN](<well-orderness-en/0452-Address-google-0206-First-Level One-to-Two-Search Search Psi- Genuine Limit Recursion Defect and Seed Completion.pdf>)
1656|0453|[Matthew低正自然片段的求值总性](well-orderness-zh/0453-Address-qq-0097-Matthew低正自然片段的求值总性.pdf)|[EN](<well-orderness-en/0453-Address-qq-0097-Matthew’s Function- Total Evaluation of the Low Positive-Natural Fragment.pdf>)
1657|0454|[Fish的S映射全正自然计算及精确FGH校准](well-orderness-zh/0454-Address-qq-0098-Fish的S映射全正自然计算及精确FGH校准.pdf)|[EN](<well-orderness-en/0454-Address-qq-0098-Fish’s S Operator- Total Natural Evaluation and Exact FGH Calibration.pdf>)
1658|0455|[C函数固定转录的全正自然数求值](well-orderness-zh/0455-Address-qq-0099-C函数固定转录的全正自然数求值.pdf)|[EN](<well-orderness-en/0455-Address-qq-0099-Hurford C- Complete Positive Natural Evaluation.pdf>)
1659|0456|[CG普通同色链的全正自然数求值](well-orderness-zh/0456-Address-qq-0100-CG普通同色链的全正自然数求值.pdf)|[EN](<well-orderness-en/0456-Address-qq-0100-CG Same-Level Chains- Complete Positive Natural Evaluation.pdf>)
1660|0457|[Xrjxj基础P的全自然数递归](well-orderness-zh/0457-Address-qq-0105-Xrjxj基础P的全自然数递归.pdf)|[EN](<well-orderness-en/0457-Address-qq-0105-Xrjxj Basic P- Total Natural Recursion.pdf>)
1661|0458|[有限下降蠕虫的原比较非良序与两级真实终止](well-orderness-zh/0458-Address-qq-0107-有限下降蠕虫的原比较非良序与两级真实终止.pdf)|[EN](<well-orderness-en/0458-Address-qq-0107-Finite Dropping Worm- Raw Non-Well-Ordering and Two-Level Termination.pdf>)
1662|0459|[Forcal第二自然递归的总性与第一版接口区分](well-orderness-zh/0459-Address-qq-0108-Forcal第二自然递归的总性与第一版接口区分.pdf)|[EN](<well-orderness-en/0459-Address-qq-0108-Forcal Second Definition- Total Natural Recursion and First-Version Boundary.pdf>)
1663|0460|[Forcal第一数组转录的真实数值缺支与尾1补全](well-orderness-zh/0460-Address-qq-0109-Forcal第一数组转录的真实数值缺支与尾1补全.pdf)|[EN](<well-orderness-en/0460-Address-qq-0109-Forcal First Array Transcription- Numerical Defect and Terminal-One Completion.pdf>)

</details>

<details>
<summary>数组及相关记号（一） · 原序号 0461–0527（67 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1664|0461|[exAN的分隔符精确序型及全有限求值](well-orderness-zh/0461-Array-core-0003-exAN的分隔符精确序型及全有限求值.pdf)|[EN](<well-orderness-en/0461-Array-core-0003-Exact Separator Order Type and Total Finite Evaluation in exAN.pdf>)
1665|0462|[aSAN-3.1正常比较的最大良序初段、左脊终止与ε₀增长](well-orderness-zh/0462-Array-core-0026-aSAN-3.1正常比较的最大良序初段、左脊终止与ε₀增长.pdf)|[EN](<well-orderness-en/0462-Array-core-0026-The Maximal Well-Ordered Initial Segment, Left-Spine Termination, and Epsilon-Zero Growth of aSAN-3..pdf>)
1666|0463|[Bird嵌套数组的全有限求值与ε₀分隔符正规形](well-orderness-zh/0463-Array-core-0087-Bird嵌套数组的全有限求值与ε₀分隔符正规形.pdf)|[EN](<well-orderness-en/0463-Array-core-0087-Total Evaluation and Epsilon-Zero Separator Normal Forms in Bird’s Nested Arrays.pdf>)
1667|0464|[Somewhat Weak Array嵌套分隔符的原始比较降链](<well-orderness-zh/0464-Array-core-0091-Somewhat Weak Array嵌套分隔符的原始比较降链.pdf>)|[EN](<well-orderness-en/0464-Array-core-0091-A Raw Separator Comparison Descent in Somewhat Weak Array Nesting.pdf>)
1668|0465|[PsiCubed2 Q解析器的数组等级良序与原始比较降链](<well-orderness-zh/0465-Array-extra-0012-PsiCubed2 Q解析器的数组等级良序与原始比较降链.pdf>)|[EN](<well-orderness-en/0465-Array-extra-0012-Well-ordering of Array Labels and a Raw Comparison Descent in PsiCubed2 Q.pdf>)
1669|0466|[Hyper-B线性三入口的真实无穷递归依赖](well-orderness-zh/0466-Array-extra-0071-Hyper-B线性三入口的真实无穷递归依赖.pdf)|[EN](<well-orderness-en/0466-Array-extra-0071-Genuine Infinite Recursive Dependence in the Three-Entry Hyper-B Linear Arrays.pdf>)
1670|0467|[魔塔数阵2021-07-28版的两处字面缺陷](well-orderness-zh/0467-Array-extra-0184-魔塔数阵2021-07-28版的两处字面缺陷.pdf)|[EN](<well-orderness-en/0467-Array-extra-0184-Two Literal Definition Defects in the 28 July 2021 MOTAN Revision.pdf>)
1671|0468|[Aarex基础多类型箭头的完整自然数求值](well-orderness-zh/0468-Array-extra-0205-Aarex基础多类型箭头的完整自然数求值.pdf)|[EN](<well-orderness-en/0468-Array-extra-0205-Total Positive-Integer Evaluation of Aarex’s Basic Multi-Type Up-Arrows.pdf>)
1672|0469|[Saibian原Hyper-E有限求值的终止性](well-orderness-zh/0469-Array-extra-0229-Saibian原Hyper-E有限求值的终止性.pdf)|[EN](<well-orderness-en/0469-Array-extra-0229-Termination of Saibian’s Original Finite Hyper-E.pdf>)
1673|0470|[原Extended Hyper-E有限号串全求值](<well-orderness-zh/0470-Array-extra-0230-原Extended Hyper-E有限号串全求值.pdf>)|[EN](<well-orderness-en/0470-Array-extra-0230-A Separator-Word Proof of Totality for Original Extended Hyper-E.pdf>)
1674|0471|[原Cascading-E规则表的有限漏项](well-orderness-zh/0471-Array-extra-0231-原Cascading-E规则表的有限漏项.pdf)|[EN](<well-orderness-en/0471-Array-extra-0231-A Missing Finite Expansion Case in the Original Cascading-E Rule List.pdf>)
1675|0472|[修正末分隔符条件后的Cascading-E全求值](well-orderness-zh/0472-Array-extra-0232-修正末分隔符条件后的Cascading-E全求值.pdf)|[EN](<well-orderness-en/0472-Array-extra-0232-Well-Founded Evaluation of Cascading-E With the Corrected Final-Delimiter Guard.pdf>)
1676|0473|[+ω法序数超运算原文的有限底数规则缺口](well-orderness-zh/0473-Array-extra-0262-+ω法序数超运算原文的有限底数规则缺口.pdf)|[EN](<well-orderness-en/0473-Array-extra-0262-A Missing Finite-Base Rule in the +ω Ordinal Hyperoperation.pdf>)
1677|0474|[Tilde记号的全标准良序、递归结构判定与精确初段](well-orderness-zh/0474-Array-extra-0266-Tilde记号的全标准良序、递归结构判定与精确初段.pdf)|[EN](<well-orderness-en/0474-Array-extra-0266-Tilde Notation- Full Standard Well-Ordering, Effective Structure, and Exact Initial Segments.pdf>)
1678|0475|[广义E撇记号原规则的无限求值](well-orderness-zh/0475-Array-extra-0275-广义E撇记号原规则的无限求值.pdf)|[EN](<well-orderness-en/0475-Array-extra-0275-Infinite Evaluation in the Original Generalized E-Prime Notation.pdf>)
1679|0476|[Randomtuba E+原低级语言的自然数求值终止性](<well-orderness-zh/0476-Array-extra-0307-Randomtuba E+原低级语言的自然数求值终止性.pdf>)|[EN](<well-orderness-en/0476-Array-extra-0307-Termination of Natural-Number Evaluation in Randomtuba’s E-Plus.pdf>)
1680|0477|[Randomtuba E-Operator原混合运算符的定义缺口](<well-orderness-zh/0477-Array-extra-0308-Randomtuba E-Operator原混合运算符的定义缺口.pdf>)|[EN](<well-orderness-en/0477-Array-extra-0308-A Missing Ordinary Mixed-Operator Rule in Randomtuba’s E-Operator.pdf>)
1681|0478|[Randomtuba E-Prime普通处理过程的合法分支缺口](<well-orderness-zh/0478-Array-extra-0309-Randomtuba E-Prime普通处理过程的合法分支缺口.pdf>)|[EN](<well-orderness-en/0478-Array-extra-0309-A Missing Ordinary Mixed-Operator Rule in Randomtuba’s E-Prime.pdf>)
1682|0479|[UNAN Pre-alpha I–V有限维数阵的良基求值](<well-orderness-zh/0479-Array-extra-0330-UNAN Pre-alpha I–V有限维数阵的良基求值.pdf>)|[EN](<well-orderness-en/0479-Array-extra-0330-Well-Founded Numerical Evaluation of Finite-Dimensional UNAN Pre-alpha I–V.pdf>)
1683|0480|[Diamboy非通用数组第二阶段的真实二括号定义缺口](well-orderness-zh/0480-Array-extra-0332-Diamboy非通用数组第二阶段的真实二括号定义缺口.pdf)|[EN](<well-orderness-en/0480-Array-extra-0332-A Reachable Two-Bracket Definition Gap in Diamboy’s Non-Generic Notation.pdf>)
1684|0481|[Bowers早期加法基式五规则线性数阵全求值](well-orderness-zh/0481-Array-extra-0346-Bowers早期加法基式五规则线性数阵全求值.pdf)|[EN](<well-orderness-en/0481-Array-extra-0346-Well-Founded Evaluation of Bowers’ Historical Five-Rule Linear Arrays with the Addition Base.pdf>)
1685|0482|[Bowers后期幂基式五规则线性数阵全求值](well-orderness-zh/0482-Array-extra-0347-Bowers后期幂基式五规则线性数阵全求值.pdf)|[EN](<well-orderness-en/0482-Array-extra-0347-Well-Founded Evaluation of Bowers’ Historical Five-Rule Linear Arrays with the Exponentiation Base.pdf>)
1686|0483|[Phenol第一扩展的非负整数全求值](well-orderness-zh/0483-Array-extra-0352-Phenol第一扩展的非负整数全求值.pdf)|[EN](<well-orderness-en/0483-Array-extra-0352-Total Evaluation of the Original First Phenol Extension.pdf>)
1687|0484|[Phenol原线性与任意有限维数阵的全求值](well-orderness-zh/0484-Array-extra-0353-Phenol原线性与任意有限维数阵的全求值.pdf)|[EN](<well-orderness-en/0484-Array-extra-0353-Termination of Phenol’s Original Linear and Finite-Dimensional Arrays.pdf>)
1688|0485|[Phenol原超维数阵的全零分隔符缺口](well-orderness-zh/0485-Array-extra-0354-Phenol原超维数阵的全零分隔符缺口.pdf)|[EN](<well-orderness-en/0485-Array-extra-0354-A Genuine Finite Zero-Vector Rule Gap in Phenol Hyperdimensional Arrays.pdf>)
1689|0486|[Phenol有限超维向量规范化完成的全求值](well-orderness-zh/0486-Array-extra-0355-Phenol有限超维向量规范化完成的全求值.pdf)|[EN](<well-orderness-en/0486-Array-extra-0355-Totality of a Specified Finite Hyperdimensional Phenol Completion.pdf>)
1690|0487|[Phenol历史嵌套阶段的不完整递归接口](well-orderness-zh/0487-Array-extra-0356-Phenol历史嵌套阶段的不完整递归接口.pdf)|[EN](<well-orderness-en/0487-Array-extra-0356-The Historical Phenol Nested Stage and Its Incomplete Local Interfaces.pdf>)
1691|0488|[Phenol第一阶初稿的三处字面接口缺陷](well-orderness-zh/0488-Array-extra-0357-Phenol第一阶初稿的三处字面接口缺陷.pdf)|[EN](<well-orderness-en/0488-Array-extra-0357-Three Literal Interface Defects of the Original First-Order Phenol Draft.pdf>)
1692|0489|[Phenol任意有限嵌套补完的全求值与精确秩范围](well-orderness-zh/0489-Array-extra-0358-Phenol任意有限嵌套补完的全求值与精确秩范围.pdf)|[EN](<well-orderness-en/0489-Array-extra-0358-Total Evaluation and Exact Epsilon-Zero Auxiliary Rank of Completed Finite Nested Phenol.pdf>)
1693|0490|[Phenol第一阶无斜线片段的全求值补完](well-orderness-zh/0490-Array-extra-0359-Phenol第一阶无斜线片段的全求值补完.pdf)|[EN](<well-orderness-en/0490-Array-extra-0359-A Total Slash-Free Completion of the First-Order Phenol Process.pdf>)
1694|0491|[xCE系统2的两个低分解接口缺口](well-orderness-zh/0491-Array-extra-0360-xCE系统2的两个低分解接口缺口.pdf)|[EN](<well-orderness-en/0491-Array-extra-0360-Two Concrete Low-Decomposition Gaps in Extended Collapsing-E System 2.pdf>)
1695|0492|[Superdimensional Zenith第三方V3的单项展开缺口](<well-orderness-zh/0492-Array-extra-0361-Superdimensional Zenith第三方V3的单项展开缺口.pdf>)|[EN](<well-orderness-en/0492-Array-extra-0361-The Single-term Expansion Gap in the Third-party Superdimensional Zenith V3.pdf>)
1696|0493|[Ascending Zenith V1原规则的合法单项缺口及低域补完](<well-orderness-zh/0493-Array-extra-0364-Ascending Zenith V1原规则的合法单项缺口及低域补完.pdf>)|[EN](<well-orderness-en/0493-Array-extra-0364-The Single-Term Gap and a Flat Completion of Ascending Zenith V1.pdf>)
1697|0494|[Rgetar Base-Booster零层固定原程序的精确序型](<well-orderness-zh/0494-Array-extra-0365-Rgetar Base-Booster零层固定原程序的精确序型.pdf>)|[EN](<well-orderness-en/0494-Array-extra-0365-The Exact Order Type of Rgetar’s Base-Booster at Level Zero (April 2023).pdf>)
1698|0495|[Rgetar Base-Booster 2024原始语法比较的非良序性](<well-orderness-zh/0495-Array-extra-0366-Rgetar Base-Booster 2024原始语法比较的非良序性.pdf>)|[EN](<well-orderness-en/0495-Array-extra-0366-Ill-Foundedness of the Raw Comparison in Rgetar’s 2024 Base-Booster Description.pdf>)
1699|0496|[Rgetar Base-Booster 2026年十月零层更新版的精确序型](<well-orderness-zh/0496-Array-extra-0368-Rgetar Base-Booster 2026年十月零层更新版的精确序型.pdf>)|[EN](<well-orderness-en/0496-Array-extra-0368-Exact Order Type of Rgetar’s October 2026 Base-Booster at Level Zero.pdf>)
1700|0497|[Rgetar Base-Booster一级的全标准良序与精确初段](<well-orderness-zh/0497-Array-extra-0370-Rgetar Base-Booster一级的全标准良序与精确初段.pdf>)|[EN](<well-orderness-en/0497-Array-extra-0370-Rgetar Base-Booster at Level One- Full Standard Well-Ordering and Exact Initial Segments.pdf>)
1701|0498|[中文改进线性数阵与ω进制快速增长的精确等式](well-orderness-zh/0498-Array-extra-0372-中文改进线性数阵与ω进制快速增长的精确等式.pdf)|[EN](<well-orderness-en/0498-Array-extra-0372-Exact Fast-Growing Calibration of the Modified Chinese Linear Array Notation.pdf>)
1702|0499|[Sidereal第一版的正数组类型缺口与二入口精确求值](well-orderness-zh/0499-Array-extra-0375-Sidereal第一版的正数组类型缺口与二入口精确求值.pdf)|[EN](<well-orderness-en/0499-Array-extra-0375-A Positive-Array Type Defect and Exact Low Values in Sidereal v1.pdf>)
1703|0500|[Sidereal后期Linear版正数组的一种全求值补完](well-orderness-zh/0500-Array-extra-0376-Sidereal后期Linear版正数组的一种全求值补完.pdf)|[EN](<well-orderness-en/0500-Array-extra-0376-Total Evaluation of a Specified Completion of Later Linear Sidereal Notation.pdf>)
1704|0501|[Naruyoko KBHψ实验的真实低锥与原接口缺口](<well-orderness-zh/0501-Array-extra-0382-Naruyoko KBHψ实验的真实低锥与原接口缺口.pdf>)|[EN](<well-orderness-en/0501-Array-extra-0382-Genuine Low Cones and Interface Defects in KBHPsiExperimental.pdf>)
1705|0502|[Naruyoko Nψ实验的真实低锥与全基本列总性](<well-orderness-zh/0502-Array-extra-0383-Naruyoko Nψ实验的真实低锥与全基本列总性.pdf>)|[EN](<well-orderness-en/0502-Array-extra-0383-Genuine Low Cones and Total Raw Fundamental Sequences in NPsiExperimental.pdf>)
1706|0503|[Naruyoko OFP三变量ψ实验的真实低锥与全基本列总性](<well-orderness-zh/0503-Array-extra-0384-Naruyoko OFP三变量ψ实验的真实低锥与全基本列总性.pdf>)|[EN](<well-orderness-en/0503-Array-extra-0384-Genuine Low Cones and Total Raw Fundamental Sequences in OFP3varPsi.pdf>)
1707|0504|[Naruyoko Ωψ实验的真实低锥与原接口缺口](<well-orderness-zh/0504-Array-extra-0385-Naruyoko Ωψ实验的真实低锥与原接口缺口.pdf>)|[EN](<well-orderness-en/0504-Array-extra-0385-Genuine Low Cones and Interface Defects in omegaPsiExperimental.pdf>)
1708|0505|[KBHψ实验的对称补支与全基本列总性](well-orderness-zh/0505-Array-extra-0386-KBHψ实验的对称补支与全基本列总性.pdf)|[EN](<well-orderness-en/0505-Array-extra-0386-A Conservative Symmetric Completion of KBH-Psi Experimental.pdf>)
1709|0506|[Ωψ实验递归自然下标完成域的全基本列总性](well-orderness-zh/0506-Array-extra-0387-Ωψ实验递归自然下标完成域的全基本列总性.pdf)|[EN](<well-orderness-en/0506-Array-extra-0387-Total Fundamental Sequences on the Completed Natural-Subscript Domain of Omega-Psi Experimental.pdf>)
1710|0507|[Aarex数组箭头的同形校准冲突](well-orderness-zh/0507-S-Aarex-Array-218180-Aarex数组箭头的同形校准冲突.pdf)|[EN](<well-orderness-en/0507-S-Aarex-Array-218180-Incompatible Level Assignments for the Same Aarex Array-Arrow Expression.pdf>)
1711|0508|[Aarex扩展超运算表的有限扩张与爆炸层](well-orderness-zh/0508-S-Aarex-Hyperoperators-Expansion-Aarex扩展超运算表的有限扩张与爆炸层.pdf)|[EN](<well-orderness-en/0508-S-Aarex-Hyperoperators-Expansion-Finite Expansion and Explosion Families in Aarex’s Extensive Hyperoperator List.pdf>)
1712|0509|[AxAN历史箭头表的一个重复赋值与版本区别](well-orderness-zh/0509-S-AxAN-2024-simplified-table-AxAN历史箭头表的一个重复赋值与版本区别.pdf)|[EN](<well-orderness-en/0509-S-AxAN-2024-simplified-table-A Duplicated Calibration in the 2024 Simplified AxAN Table.pdf>)
1713|0510|[Bird有限超层数组的一种递归正规完成](well-orderness-zh/0510-S-BBNA-finite-completed-Bird有限超层数组的一种递归正规完成.pdf)|[EN](<well-orderness-en/0510-S-BBNA-finite-completed-A Recursive Normal Completion of Bird’s Finite Superlevels.pdf>)
1714|0511|[Bird首超分隔符片段的全求值终止性](well-orderness-zh/0511-S-BBNAI-bareE-Bird首超分隔符片段的全求值终止性.pdf)|[EN](<well-orderness-en/0511-S-BBNAI-bareE-Termination of Bird’s First Bare Superseparator Fragment.pdf>)
1715|0512|[保留结构基数的BEAF ε₀坐标完成](<well-orderness-zh/0512-S-BEAF-epsilon0-completion-保留结构基数的BEAF ε₀坐标完成.pdf>)|[EN](<well-orderness-en/0512-S-BEAF-epsilon0-completion-A Recursive Epsilon-Zero Coordinate Completion Preserving BEAF Prime-Block Cardinalities.pdf>)
1716|0513|[BEAF结构左参只取自然值时的不可能保真定理](well-orderness-zh/0513-S-BEAF-numerical-erasure-obstruction-BEAF结构左参只取自然值时的不可能保真定理.pdf)|[EN](<well-orderness-en/0513-S-BEAF-numerical-erasure-obstruction-Why Numeric Erasure Cannot Preserve the Structural BEAF Prime-Block Interface.pdf>)
1717|0514|[Bowers原BEAF有限维三规则的自然数求值终止性](well-orderness-zh/0514-S-BEAF-three-finite-Bowers原BEAF有限维三规则的自然数求值终止性.pdf)|[EN](<well-orderness-en/0514-S-BEAF-three-finite-Termination of Bowers’ Generalized Three-Rule BEAF in Ordinary Finite Dimensions.pdf>)
1718|0515|[Bird二零零六年原嵌套数组的联合递归终止](well-orderness-zh/0515-S-Bird2006-NAN-Bird二零零六年原嵌套数组的联合递归终止.pdf)|[EN](<well-orderness-en/0515-S-Bird2006-NAN-Joint Recursive Termination of Bird’s Original 2006 Nested Arrays.pdf>)
1719|0516|[Bowers早期2002扩展数阵七规则的有限坐标完成](well-orderness-zh/0516-S-Bowers2002-seven-completion-Bowers早期2002扩展数阵七规则的有限坐标完成.pdf)|[EN](<well-orderness-en/0516-S-Bowers2002-seven-completion-A Finite-Coordinate Completion of Bowers’ Early Seven-Rule Extended Arrays.pdf>)
1720|0517|[DPAN内部零指数缺口、纯全角终止性与不共尾](well-orderness-zh/0517-S-DPAN-4359-DPAN内部零指数缺口、纯全角终止性与不共尾.pdf)|[EN](<well-orderness-en/0517-S-DPAN-4359-DPAN’s Implicit Zero-Exponent Cleanup and a Noncofinal Low CNF Sequence.pdf>)
1721|0518|[Deedlit2013五阶数阵的代表依赖与低基本列障碍](well-orderness-zh/0518-S-Deedlit-pentational-25883-Deedlit2013五阶数阵的代表依赖与低基本列障碍.pdf)|[EN](<well-orderness-en/0518-S-Deedlit-pentational-25883-Representative-Dependent Comparison and Noncofinal Low Sequences in Deedlit11’s 2013 Pentational Arr.pdf>)
1722|0519|[Ikosarakt1早期四阶数阵的有限阵长与末系数缺口](well-orderness-zh/0519-S-Ikosarakt1-tetrational-29735-Ikosarakt1早期四阶数阵的有限阵长与末系数缺口.pdf)|[EN](<well-orderness-en/0519-S-Ikosarakt1-tetrational-29735-Array Lengths and the Last-Coefficient Comparison Gap in Ikosarakt1’s Early Tetrational Arrays.pdf>)
1723|0520|[Inner Argument、Nothing及PAN V1三表的同词异值](<well-orderness-zh/0520-S-Inner-Nothing-PAN-tables-Inner Argument、Nothing及PAN V1三表的同词异值.pdf>)|[EN](<well-orderness-en/0520-S-Inner-Nothing-PAN-tables-Exact Duplicate Calibration Conflicts in Inner Argument, Nothing, and PAN Version 1.pdf>)
1724|0521|[Ordinal BEAF早期Prime-blocks草稿的零基与数组编码偏差](<well-orderness-zh/0521-S-OrdinalBEAF-89403-Ordinal BEAF早期Prime-blocks草稿的零基与数组编码偏差.pdf>)|[EN](<well-orderness-en/0521-S-OrdinalBEAF-89403-The Early Prime Blocks Draft- Zero-Based Blocks and Array-Encoding Discrepancies.pdf>)
1725|0522|[Ordinal BEAF原式的递归终止与两处线性偏差](<well-orderness-zh/0522-S-OrdinalBEAF-89535-Ordinal BEAF原式的递归终止与两处线性偏差.pdf>)|[EN](<well-orderness-en/0522-S-OrdinalBEAF-89535-Termination and Two Exact Low-Value Discrepancies in Historical Ordinal BEAF.pdf>)
1726|0523|[Pikakid10两份历史数阵分析表的同词异值](well-orderness-zh/0523-S-Pikakid-analysis-two-Pikakid10两份历史数阵分析表的同词异值.pdf)|[EN](<well-orderness-en/0523-S-Pikakid-analysis-two-Duplicate Incompatible Ordinal Calibrations in Two Pika_kid10 Array Analysis Tables.pdf>)
1727|0524|[Rgetar二级首c类型祖支配的真实障碍](well-orderness-zh/0524-S-Rgetar-Oct2026-level2-obstruction-Rgetar二级首c类型祖支配的真实障碍.pdf)|[EN](<well-orderness-en/0524-S-Rgetar-Oct2026-level2-obstruction-A Genuine Level-Two Obstruction to Transferring the Base-Booster Ancestor-Order Proof.pdf>)
1728|0525|[Ultra SSS表注与实际序列的编码差异及相互译码](<well-orderness-zh/0525-S-UltraSSS-table-code-Ultra SSS表注与实际序列的编码差异及相互译码.pdf>)|[EN](<well-orderness-en/0525-S-UltraSSS-table-code-Ultra SSS Table Encodings of Normal aSAN- Recursive Inverses and Corrected Transport.pdf>)
1729|0526|[Unsudden Zenith四固定历史章节的平坦低域与有限FGH](<well-orderness-zh/0526-S-Unsudden-Zenith-flat-Unsudden Zenith四固定历史章节的平坦低域与有限FGH.pdf>)|[EN](<well-orderness-en/0526-S-Unsudden-Zenith-flat-The Common Flat Fragment of Four Historical Unsudden Zenith Chapters.pdf>)
1730|0527|[普通Zenith V6两历史章节的平坦片段终止性与扫描歧义](<well-orderness-zh/0527-S-Zenith-V6-flat-普通Zenith V6两历史章节的平坦片段终止性与扫描歧义.pdf>)|[EN](<well-orderness-en/0527-S-Zenith-V6-flat-Termination and Scan-Order Ambiguity in the Ordinary Zenith V6 Flat Fragment.pdf>)

</details>

<details>
<summary>数组及相关记号（二） · 原序号 0528–0597（70 对）</summary>

索引号 | 原序号 | 中文论文 | English
--- | --- | --- | ---
1731|0528|[EAN原始比较及精确定义边界](well-orderness-zh/0528-Array-core-0004-EAN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0528-Array-core-0004-EAN- original comparison and exact definition boundaries.pdf>)
1732|0529|[mEAN原始比较及精确定义边界](well-orderness-zh/0529-Array-core-0005-mEAN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0529-Array-core-0005-mEAN- original comparison and exact definition boundaries.pdf>)
1733|0530|[pDAN原始比较及精确定义边界](well-orderness-zh/0530-Array-core-0006-pDAN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0530-Array-core-0006-pDAN- original comparison and exact definition boundaries.pdf>)
1734|0531|[sDAN原始比较及精确定义边界](well-orderness-zh/0531-Array-core-0007-sDAN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0531-Array-core-0007-sDAN- original comparison and exact definition boundaries.pdf>)
1735|0532|[DAN原始比较及精确定义边界](well-orderness-zh/0532-Array-core-0008-DAN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0532-Array-core-0008-DAN- original comparison and exact definition boundaries.pdf>)
1736|0533|[NDAN-old原始比较及精确定义边界](well-orderness-zh/0533-Array-core-0009-NDAN-old原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0533-Array-core-0009-NDAN-old- original comparison and exact definition boundaries.pdf>)
1737|0534|[DEN原始比较及精确定义边界](well-orderness-zh/0534-Array-core-0010-DEN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0534-Array-core-0010-DEN- original comparison and exact definition boundaries.pdf>)
1738|0535|[mDEN原始比较及精确定义边界](well-orderness-zh/0535-Array-core-0011-mDEN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0535-Array-core-0011-mDEN- original comparison and exact definition boundaries.pdf>)
1739|0536|[soDEN原始比较及精确定义边界](well-orderness-zh/0536-Array-core-0012-soDEN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0536-Array-core-0012-soDEN- original comparison and exact definition boundaries.pdf>)
1740|0537|[hoDEN原始比较及精确定义边界](well-orderness-zh/0537-Array-core-0013-hoDEN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0537-Array-core-0013-hoDEN- original comparison and exact definition boundaries.pdf>)
1741|0538|[NDAN-second原始比较及精确定义边界](well-orderness-zh/0538-Array-core-0014-NDAN-second原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0538-Array-core-0014-NDAN-second- original comparison and exact definition boundaries.pdf>)
1742|0539|[WDEN原始比较及精确定义边界](well-orderness-zh/0539-Array-core-0015-WDEN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0539-Array-core-0015-WDEN- original comparison and exact definition boundaries.pdf>)
1743|0540|[WDmEN原始比较及精确定义边界](well-orderness-zh/0540-Array-core-0017-WDmEN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0540-Array-core-0017-WDmEN- original comparison and exact definition boundaries.pdf>)
1744|0541|[pDDN原始比较及精确定义边界](well-orderness-zh/0541-Array-core-0018-pDDN原始比较及精确定义边界.pdf)|[EN](<well-orderness-en/0541-Array-core-0018-pDDN- original comparison and exact definition boundaries.pdf>)
1745|0542|[aOSN-的原比较无限降链](well-orderness-zh/0542-Array-core-0052-aOSN-的原比较无限降链.pdf)|[EN](<well-orderness-en/0542-Array-core-0052-aOSN-- infinite descent of the raw comparison.pdf>)
1746|0543|[aOSN-2的原比较无限降链](well-orderness-zh/0543-Array-core-0053-aOSN-2的原比较无限降链.pdf)|[EN](<well-orderness-en/0543-Array-core-0053-aOSN-2- infinite descent of the raw comparison.pdf>)
1747|0544|[aOSN的原比较无限降链及左脊补完终止](well-orderness-zh/0544-Array-core-0054-aOSN的原比较无限降链及左脊补完终止.pdf)|[EN](<well-orderness-en/0544-Array-core-0054-aOSN- infinite descent of the raw comparison and termination of an explicitly completed left-spine s.pdf>)
1748|0545|[pSZ1的原数组严格比较降链](well-orderness-zh/0545-Array-core-0057-pSZ1的原数组严格比较降链.pdf)|[EN](<well-orderness-en/0545-Array-core-0057-pSZ1- a strict descending chain in the raw array comparison.pdf>)
1749|0546|[pSZ2的原数组严格比较降链](well-orderness-zh/0546-Array-core-0058-pSZ2的原数组严格比较降链.pdf)|[EN](<well-orderness-en/0546-Array-core-0058-pSZ2- a strict descending chain in the raw array comparison.pdf>)
1750|0547|[pSZ2O的原数组严格比较降链](well-orderness-zh/0547-Array-core-0059-pSZ2O的原数组严格比较降链.pdf)|[EN](<well-orderness-en/0547-Array-core-0059-pSZ2O- a strict descending chain in the raw array comparison.pdf>)
1751|0548|[pSZ1+Os的原数组严格比较降链](well-orderness-zh/0548-Array-core-0060-pSZ1+Os的原数组严格比较降链.pdf)|[EN](<well-orderness-en/0548-Array-core-0060-pSZ1+Os- a strict descending chain in the raw array comparison.pdf>)
1752|0549|[pSZ2S的原数组严格比较降链](well-orderness-zh/0549-Array-core-0061-pSZ2S的原数组严格比较降链.pdf)|[EN](<well-orderness-en/0549-Array-core-0061-pSZ2S- a strict descending chain in the raw array comparison.pdf>)
1753|0550|[aOSN未加例外旧原型的作者循环报告](well-orderness-zh/0550-Array-core-0088-aOSN未加例外旧原型的作者循环报告.pdf)|[EN](<well-orderness-en/0550-Array-core-0088-The author-reported loops in the exception-free aOSN prototype.pdf>)
1754|0551|[aOBN的原比较无限降链](well-orderness-zh/0551-Array-core-0089-aOBN的原比较无限降链.pdf)|[EN](<well-orderness-en/0551-Array-core-0089-aOBN- infinite descent of the raw comparison.pdf>)
1755|0552|[TPAN重复求值的原类型缺口与局部澄清](well-orderness-zh/0552-Array-extra-0010-TPAN重复求值的原类型缺口与局部澄清.pdf)|[EN](<well-orderness-en/0552-Array-extra-0010-TPAN- the repeated interpretation type defect and local clarifications.pdf>)
1756|0553|[L10AN第1阶段原分隔符降列与精确ε₀低域](well-orderness-zh/0553-Array-extra-0030-L10AN第1阶段原分隔符降列与精确ε₀低域.pdf)|[EN](<well-orderness-en/0553-Array-extra-0030-L10AN Part 1- raw separator descent and exact epsilon-zero sublanguage.pdf>)
1757|0554|[L10AN第2阶段原分隔符降列与精确ε₀低域](well-orderness-zh/0554-Array-extra-0031-L10AN第2阶段原分隔符降列与精确ε₀低域.pdf)|[EN](<well-orderness-en/0554-Array-extra-0031-L10AN Part 2- raw separator descent and exact epsilon-zero sublanguage.pdf>)
1758|0555|[Bunny Again真实空表缺口与平坦全求值修补](<well-orderness-zh/0555-Array-extra-0063-Bunny Again真实空表缺口与平坦全求值修补.pdf>)|[EN](<well-orderness-en/0555-Array-extra-0063-Bunny Again- genuine empty-array failure and a total flat completion.pdf>)
1759|0556|[Multi-Ascending Zenith V1原单项缺口及平坦规则补完](<well-orderness-zh/0556-Array-extra-0269-Multi-Ascending Zenith V1原单项缺口及平坦规则补完.pdf>)|[EN](<well-orderness-en/0556-Array-extra-0269-Multi-Ascending Zenith V1- missing singleton expansion and flat completion.pdf>)
1760|0557|[Diamboy非通用记号第一阶段的全自然数求值](well-orderness-zh/0557-Array-extra-0331-Diamboy非通用记号第一阶段的全自然数求值.pdf)|[EN](<well-orderness-en/0557-Array-extra-0331-Diamboy’s non-generic first stage- full natural-number evaluation.pdf>)
1761|0558|[KEAN第三方形式化的两个字面低缺口](well-orderness-zh/0558-Array-extra-0338-KEAN第三方形式化的两个字面低缺口.pdf)|[EN](<well-orderness-en/0558-Array-extra-0338-Two literal low boundary defects in formalized KEAN.pdf>)
1762|0559|[KEAN有限括号箭头明确补完的全求值终止](well-orderness-zh/0559-Array-extra-0339-KEAN有限括号箭头明确补完的全求值终止.pdf)|[EN](<well-orderness-en/0559-Array-extra-0339-A total explicit completion of finite bracketed KEAN evaluation.pdf>)
1763|0560|[旧基础超阶乘的字面规则与有限求值](well-orderness-zh/0560-Array-extra-0348-旧基础超阶乘的字面规则与有限求值.pdf)|[EN](<well-orderness-en/0560-Array-extra-0348-Hollom Basic hyperfactorial arrays- fixed rules and finite evaluation.pdf>)
1764|0561|[旧继续超阶乘数组的字面规则与有限求值](well-orderness-zh/0561-Array-extra-0349-旧继续超阶乘数组的字面规则与有限求值.pdf)|[EN](<well-orderness-en/0561-Array-extra-0349-Hollom Continued hyperfactorial arrays- fixed rules and finite evaluation.pdf>)
1765|0562|[旧多感叹号超阶乘数组的字面规则与有限求值](well-orderness-zh/0562-Array-extra-0350-旧多感叹号超阶乘数组的字面规则与有限求值.pdf)|[EN](<well-orderness-en/0562-Array-extra-0350-Hollom Extended hyperfactorial arrays- fixed rules and finite evaluation.pdf>)
1766|0563|[Aarex正式化HAN的原首数组缺口与单项补全](well-orderness-zh/0563-Array-extra-0373-Aarex正式化HAN的原首数组缺口与单项补全.pdf)|[EN](<well-orderness-en/0563-Array-extra-0373-Aarex formalized HAN- low array interface failure and singleton completion.pdf>)
1767|0564|[Aarex正式化FAN的原首数组缺口与单项补全](well-orderness-zh/0564-Array-extra-0374-Aarex正式化FAN的原首数组缺口与单项补全.pdf)|[EN](<well-orderness-en/0564-Array-extra-0374-Aarex formalized FAN- low array interface failure and singleton completion.pdf>)
1768|0565|[后期HAN字面低数组恒等退化与原表校准冲突](well-orderness-zh/0565-History-HAN-453834-low-后期HAN字面低数组恒等退化与原表校准冲突.pdf)|[EN](<well-orderness-en/0565-History-HAN-453834-low-Later HAN- literal low-array identity and a calibration conflict.pdf>)
1769|0566|[SAN第一阶段线性数组的全自然数终止](well-orderness-zh/0566-Array-core-0002-SAN第一阶段线性数组的全自然数终止.pdf)|[EN](<well-orderness-en/0566-Array-core-0002-SAN Linear Arrays- Complete Natural Evaluation.pdf>)
1770|0567|[aSAN-1原始数组比较的无穷降链与左脊真实求值终止](well-orderness-zh/0567-Array-core-0023-aSAN-1原始数组比较的无穷降链与左脊真实求值终止.pdf)|[EN](<well-orderness-en/0567-Array-core-0023-aSAN-1- Raw Array Comparison Descending Chain and Left-Spine Evaluation Termination.pdf>)
1771|0568|[aSAN-2原始数组比较的无穷降链与左脊真实求值终止](well-orderness-zh/0568-Array-core-0024-aSAN-2原始数组比较的无穷降链与左脊真实求值终止.pdf)|[EN](<well-orderness-en/0568-Array-core-0024-aSAN-2- Raw Array Comparison Descending Chain and Left-Spine Evaluation Termination.pdf>)
1772|0569|[aSAN-3-old原始数组比较的无穷降链](well-orderness-zh/0569-Array-core-0025-aSAN-3-old原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0569-Array-core-0025-aSAN-3-old- Raw Array Comparison Descending Chain.pdf>)
1773|0570|[aSAN-Tilded3plus原始数组比较的无穷降链与左脊真实求值终止](well-orderness-zh/0570-Array-core-0027-aSAN-Tilded3plus原始数组比较的无穷降链与左脊真实求值终止.pdf)|[EN](<well-orderness-en/0570-Array-core-0027-aSAN-Tilded3plus- Raw Array Comparison Descending Chain and Left-Spine Evaluation Termination.pdf>)
1774|0571|[aSAN-4-Alpha原始数组比较的无穷降链](well-orderness-zh/0571-Array-core-0028-aSAN-4-Alpha原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0571-Array-core-0028-aSAN-4-Alpha- Raw Array Comparison Descending Chain.pdf>)
1775|0572|[aSAN-4-Beta原始数组比较的无穷降链](well-orderness-zh/0572-Array-core-0029-aSAN-4-Beta原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0572-Array-core-0029-aSAN-4-Beta- Raw Array Comparison Descending Chain.pdf>)
1776|0573|[aSAN-4-Gamma原始数组比较的无穷降链](well-orderness-zh/0573-Array-core-0030-aSAN-4-Gamma原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0573-Array-core-0030-aSAN-4-Gamma- Raw Array Comparison Descending Chain.pdf>)
1777|0574|[aSAN\~3× 的作者无限循环报告](<well-orderness-zh/0574-Array-core-0034-aSAN~3× 的作者无限循环报告.pdf>)|[EN](<well-orderness-en/0574-Array-core-0034-aSAN~3×- the historical infinite-loop report.pdf>)
1778|0575|[aSAN-5 Radixol Electric 的旧版循环报告](<well-orderness-zh/0575-Array-core-0036-aSAN-5 Radixol Electric 的旧版循环报告.pdf>)|[EN](<well-orderness-en/0575-Array-core-0036-aSAN-5 Radixol Electric- historical nontermination report.pdf>)
1779|0576|[aSAN-3RU原始数组比较的无穷降链](well-orderness-zh/0576-Array-core-0038-aSAN-3RU原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0576-Array-core-0038-aSAN-3RU- Raw Array Comparison Descending Chain.pdf>)
1780|0577|[aSAN-4B原始数组比较的无穷降链](well-orderness-zh/0577-Array-core-0042-aSAN-4B原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0577-Array-core-0042-aSAN-4B- Raw Array Comparison Descending Chain.pdf>)
1781|0578|[aSAN-4L原始数组比较的无穷降链与左脊真实求值终止](well-orderness-zh/0578-Array-core-0043-aSAN-4L原始数组比较的无穷降链与左脊真实求值终止.pdf)|[EN](<well-orderness-en/0578-Array-core-0043-aSAN-4L- Raw Array Comparison Descending Chain and Left-Spine Evaluation Termination.pdf>)
1782|0579|[aSAN-4E原始数组比较的无穷降链](well-orderness-zh/0579-Array-core-0044-aSAN-4E原始数组比较的无穷降链.pdf)|[EN](<well-orderness-en/0579-Array-core-0044-aSAN-4E- Raw Array Comparison Descending Chain.pdf>)
1783|0580|[Bird线性数组的完整自然数求值终止](well-orderness-zh/0580-Array-core-0084-Bird线性数组的完整自然数求值终止.pdf)|[EN](<well-orderness-en/0580-Array-core-0084-Bird Linear Arrays- Complete Natural Evaluation.pdf>)
1784|0581|[Bird多维数组的全求值与分隔符良序](well-orderness-zh/0581-Array-core-0085-Bird多维数组的全求值与分隔符良序.pdf)|[EN](<well-orderness-en/0581-Array-core-0085-Bird Multi-Dimensional Arrays- Complete Evaluation and Separator Well-Order.pdf>)
1785|0582|[Bird超维数组的全求值与分隔符良序](well-orderness-zh/0582-Array-core-0086-Bird超维数组的全求值与分隔符良序.pdf)|[EN](<well-orderness-en/0582-Array-core-0086-Bird Hyper-Dimensional Arrays- Complete Evaluation and Separator Well-Order.pdf>)
1786|0583|[深线基础数阵BAN的有限自然数总性](well-orderness-zh/0583-Array-extra-0033-深线基础数阵BAN的有限自然数总性.pdf)|[EN](<well-orderness-en/0583-Array-extra-0033-DLMAN Basic Array Notation- Complete Finite Natural Evaluation.pdf>)
1787|0584|[Knuth有限上箭头的完整自然数递归](well-orderness-zh/0584-Array-extra-0078-Knuth有限上箭头的完整自然数递归.pdf)|[EN](<well-orderness-en/0584-Array-extra-0078-Knuth- Complete Finite Natural Recursion.pdf>)
1788|0585|[Conway有限链箭头的完整自然数递归](well-orderness-zh/0585-Array-extra-0079-Conway有限链箭头的完整自然数递归.pdf)|[EN](<well-orderness-en/0585-Array-extra-0079-Conway- Complete Finite Natural Recursion.pdf>)
1789|0586|[多嵌套 Pound-Star 的类型缺口与求值终止](<well-orderness-zh/0586-Array-extra-0082-多嵌套 Pound-Star 的类型缺口与求值终止.pdf>)|[EN](<well-orderness-en/0586-Array-extra-0082-Multi-nested Pound-Star- typing gap and numerical termination.pdf>)
1790|0587|[Linked数组0.2的低级校准冲突与有限迭代修补](well-orderness-zh/0587-Array-extra-0086-Linked数组0.2的低级校准冲突与有限迭代修补.pdf)|[EN](<well-orderness-en/0587-Array-extra-0086-Linked Array 0.2- Low Calibration Conflict and Finite Iteration Completion.pdf>)
1791|0588|[美元无下标括号片段的真实全求值终止](well-orderness-zh/0588-Array-extra-0212-美元无下标括号片段的真实全求值终止.pdf)|[EN](<well-orderness-en/0588-Array-extra-0212-Dollar Plain Bracket Fragment- Complete Genuine Evaluation Termination.pdf>)
1792|0589|[字节数阵3.x有限基础层的全自然数求值](well-orderness-zh/0589-Array-extra-0238-字节数阵3.x有限基础层的全自然数求值.pdf)|[EN](<well-orderness-en/0589-Array-extra-0238-Byte Array 3.x Finite Base- Complete Natural Evaluation.pdf>)
1793|0590|[N成長階層固定底数版的条件总性与后期等号反例](well-orderness-zh/0590-Array-extra-0255-N成長階層固定底数版的条件总性与后期等号反例.pdf)|[EN](<well-orderness-en/0590-Array-extra-0255-Fixed-Base N-Growing Hierarchy- Conditional Totality and Later Equality Counterexample.pdf>)
1794|0591|[N成長階層动态对角版的条件总性与后期等号反例](well-orderness-zh/0591-Array-extra-0260-N成長階層动态对角版的条件总性与后期等号反例.pdf)|[EN](<well-orderness-en/0591-Array-extra-0260-Dynamic Diagonal N-Growing Hierarchy- Conditional Totality and Later Equality Counterexample.pdf>)
1795|0592|[深线线性数阵LAN的字面缺口与澄清版全求值](well-orderness-zh/0592-Array-extra-0329-深线线性数阵LAN的字面缺口与澄清版全求值.pdf)|[EN](<well-orderness-en/0592-Array-extra-0329-DLMAN Linear Arrays- Literal Domain Gap and Clarified Total Evaluation.pdf>)
1796|0593|[Username π 记号极限指标矛盾与局部补全](<well-orderness-zh/0593-OCF-0262-Username π 记号极限指标矛盾与局部补全.pdf>)|[EN](<well-orderness-en/0593-OCF-0262-Username pi notation- limit-index contradiction and local completion.pdf>)
1797|0594|[闰土链式数组两固定转录的统一有限求值](well-orderness-zh/0594-S-CAN-Rune-tu-399910-31154-闰土链式数组两固定转录的统一有限求值.pdf)|[EN](<well-orderness-en/0594-S-CAN-Rune-tu-399910-31154-Rune-tu Chained Arrays- Complete Evaluation in Two Matching Transcriptions.pdf>)
1798|0595|[Syst3ms六月版平坦LCAN完整自然值](well-orderness-zh/0595-S-CAN-Syst3ms-235884-Syst3ms六月版平坦LCAN完整自然值.pdf)|[EN](<well-orderness-en/0595-S-CAN-Syst3ms-235884-Syst3ms June LCAN- Complete Flat Natural Evaluation.pdf>)
1799|0596|[Syst3ms八月版NCAN的同母递归循环](well-orderness-zh/0596-S-CAN-Syst3ms-239997-Syst3ms八月版NCAN的同母递归循环.pdf)|[EN](<well-orderness-en/0596-S-CAN-Syst3ms-239997-Syst3ms August NCAN- Literal Self-Dependent Evaluation.pdf>)
1800|0597|[STAN历史线性规则的单项缺支及正数组完成](well-orderness-zh/0597-S-STAN-old214456-STAN历史线性规则的单项缺支及正数组完成.pdf)|[EN](<well-orderness-en/0597-S-STAN-old214456-STAN Historical Linear Rules- Singleton Gap and Positive-Array Completion.pdf>)

</details>

#### 递归序数记号新研究

本组共 651 对论文。先选批次，再按文件名前缀匹配中英文版。例如，第 003 批的第 29 篇对应索引号 1929，两个文件名都以 `29-M043-Rathjen-code-` 开头。此篇中英文均采用修订版。

第 010–013 批包含 186 对主稿和 37 对补论。第 011、012、013 批分别有 13、18、6 对补论。每批先排主稿（从 `01` 开始），再排补论（从 `S01` 开始）。

| 批次 | 索引号 | 对数 | 中文目录 | 英文目录 | 每批一篇选读 |
| --- | --- | ---: | --- | --- | --- |
| 001 | 1801–1850 | 50 | [batch-001](./well-orderness-zh/batch-001/) | [batch-001](./well-orderness-en/batch-001/) | [Z.Marcus括号至序数记号的完整ε₀正规补全](<./well-orderness-zh/batch-001/03-JA-G0323-Z.Marcus括号至序数记号的完整ε₀正规补全.pdf>) |
| 002 | 1851–1900 | 50 | [batch-002](./well-orderness-zh/batch-002/) | [batch-002](./well-orderness-en/batch-002/) | [有限深度弱Goodstein序列的全终止与规范码序型](<./well-orderness-zh/batch-002/21-EN-B0265-depth-goodstein-有限深度弱Goodstein序列的全终止与规范码序型.pdf>) |
| 003 | 1901–1950 | 50 | [batch-003](./well-orderness-zh/batch-003/) | [batch-003](./well-orderness-en/batch-003/) | [早期Rathjen式ψ代码的序号冲突与全递归修补](<./well-orderness-zh/batch-003/29-M043-Rathjen-code-早期Rathjen式ψ代码的序号冲突与全递归修补.pdf>) |
| 004 | 1951–2000 | 50 | [batch-004](./well-orderness-zh/batch-004/) | [batch-004](./well-orderness-en/batch-004/) | [Azerty Worm Sequence 的带标树秩及全标准良序性](<./well-orderness-zh/batch-004/11-D27B-GH-G0882-Azerty Worm Sequence 的带标树秩及全标准良序性.pdf>) |
| 005 | 2001–2050 | 50 | [batch-005](./well-orderness-zh/batch-005/) | [batch-005](./well-orderness-en/batch-005/) | [Dockins的有限Ackermann序数有限项正规良序](<./well-orderness-zh/batch-005/01-GH-G0515-Dockins的有限Ackermann序数有限项正规良序.pdf>) |
| 006 | 2051–2100 | 50 | [batch-006](./well-orderness-zh/batch-006/) | [batch-006](./well-orderness-en/batch-006/) | [固定 Phyrion BDHM 的自指内父循环和零参自返](<./well-orderness-zh/batch-006/11-D27B-GH-G0350-固定 Phyrion BDHM 的自指内父循环和零参自返.pdf>) |
| 007 | 2101–2150 | 50 | [batch-007](./well-orderness-zh/batch-007/) | [batch-007](./well-orderness-en/batch-007/) | [みずどら 原双参数变换数列的全真实展开良基性](<./well-orderness-zh/batch-007/20-JA-G0027-mmn-sequence-wf-みずどら 原双参数变换数列的全真实展开良基性.pdf>) |
| 008 | 2151–2200 | 50 | [batch-008](./well-orderness-zh/batch-008/) | [batch-008](./well-orderness-en/batch-008/) | [原Planarian Hydra的零头缺支及全路径游戏良基完成](<./well-orderness-zh/batch-008/15-EN-D0083-planarian-hydra-completion-原Planarian Hydra的零头缺支及全路径游戏良基完成.pdf>) |
| 009 | 2201–2228 | 28 | [batch-009](./well-orderness-zh/batch-009/) | [batch-009](./well-orderness-en/batch-009/) | [序数版虫游戏的全良基性与一个完整递归标准域](<./well-orderness-zh/batch-009/25-JA-G0227-OrdWorm-epsilon0-instance-序数版虫游戏的全良基性与一个完整递归标准域.pdf>) |
| 010 | 2238–2287 | 50 | [batch-010](./well-orderness-zh/batch-010/) | [batch-010](./well-orderness-en/batch-010/) | [AlweLogic简明OCF第二稿的完整递归定义](<./well-orderness-zh/batch-010/04-C27A-JA-G0399-AlweLogic-OCF2-AlweLogic简明OCF第二稿的完整递归定义.pdf>) |
| 011 | 2288–2350 | 63 | [batch-011](./well-orderness-zh/batch-011/) | [batch-011](./well-orderness-en/batch-011/) | [Parented Bashicu Matrix 固定源码的真实二行无穷降链](<./well-orderness-zh/batch-011/18-Parented Bashicu Matrix 固定源码的真实二行无穷降链.pdf>) |
| 012 | 2351–2418 | 68 | [batch-012](./well-orderness-zh/batch-012/) | [batch-012](./well-orderness-en/batch-012/) | [Dockins超限Ackermann塔记号的全正规良序与完整有效基本列](<./well-orderness-zh/batch-012/09-Dockins超限Ackermann塔记号的全正规良序与完整有效基本列.pdf>) |
| 013 | 2419–2460 | 42 | [batch-013](./well-orderness-zh/batch-013/) | [batch-013](./well-orderness-en/batch-013/) | [OPrS 原压缩极限种子的精确 ε₀ 后锥（同源补论）](<./well-orderness-zh/batch-013/S06-OPrS 原压缩极限种子的精确 ε₀ 后锥（同源补论）.pdf>) |

#### 历史序数记号研究

[中文 PDF](./well-orderness-zh/historical-100/) · [English PDFs](./well-orderness-en/historical-100/)

原清单列出 100 个记号，其中 85 个附有论文。索引号 2461–2545 按原清单顺序排列。中英文文件名以相同的三位清单编号开头。

以下编号在原清单中没有单独成篇的论文，故保留空号。

012、020、024、025、026、051、053、055、056、058、059、068、082、091、099。

#### 跨语言与社区记号研究

这六组共 387 对论文。每组按原清单编号递增排列，保留空号。查找译文时，在同组的中英文目录中匹配文件名开头的编号。

| 来源 | 索引号 | 对数 | 中文目录 | 英文目录 |
| --- | --- | ---: | --- | --- |
| 中英日序数记号统一研究，第 001 批 | 2546–2595 | 50 | [unified-001](./well-orderness-zh/unified-001/) | [unified-001](./well-orderness-en/unified-001/) |
| 历史序数记号第二轮，原编号 101–150 | 2596–2633 | 38 | [historical-101-150](./well-orderness-zh/historical-101-150/) | [historical-101-150](./well-orderness-en/historical-101-150/) |
| 中文社区记号研究，前两批筛选版 | 2634–2683 | 50 | [chinese-community-001-002](./well-orderness-zh/chinese-community-001-002/) | [chinese-community-001-002](./well-orderness-en/chinese-community-001-002/) |
| 中英日序数记号统一研究，第 002 批 | 2684–2733 | 50 | [unified-002](./well-orderness-zh/unified-002/) | [unified-002](./well-orderness-en/unified-002/) |
| 中英日序数记号统一研究，第 003 批 | 2734–2783 | 50 | [unified-003](./well-orderness-zh/unified-003/) | [unified-003](./well-orderness-en/unified-003/) |
| 历史序数记号第三轮，原编号 151–350 | 2784–2932 | 149 | [historical-151-350](./well-orderness-zh/historical-151-350/) | [historical-151-350](./well-orderness-en/historical-151-350/) |

统一研究的三个批次均沿用原始 U 编号。历史记号第二轮收录 50 项中的 38 篇，第三轮收录 200 项中的 149 篇。中文社区组保留第一批 18 篇和第二批 32 篇，原编号补足三位。

### 大数相关研究

<details>
<summary>标准式、记号互译与序型比较（41 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0002 | [0-Y序列的标准化（未完成）](googology-related-zh/0-Y序列的标准化（未完成）.pdf) | [Normalization of 0-Y Sequences](<googology-related-en/0002 Normalization of 0-Y Sequences.pdf>) |
| 0003 | [0-Y标准式的充要条件](googology-related-zh/0-Y标准式的充要条件.pdf) | [A Finite Syntactic Characterization of Standard 0-Y Sequences](<googology-related-en/0003 A Finite Syntactic Characterization of Standard 0-Y Sequences.pdf>) |
| 0004 | [1-Y标准式的充要条件](googology-related-zh/1-Y标准式的充要条件.pdf) | [A Syntactic Criterion for Standard 1-Y Expressions](<googology-related-en/0004 A Syntactic Criterion for Standard 1-Y Expressions.pdf>) |
| 0007 | [Actual FFFZ 在配对序列上的递归与互译](<googology-related-zh/Actual FFFZ 在配对序列上的递归与互译.pdf>) | [Actual FFFZ on Pair Sequences — Recursion and Translation in Both Directions](<googology-related-en/0007 Actual FFFZ on Pair Sequences Recursion and Translation in Both Directions.pdf>) |
| 0019 | [BHM标准式的充要条件](googology-related-zh/BHM标准式的充要条件.pdf) | [Syntactic Rules and a Necessary and Sufficient Condition for BHM Standard Forms](<googology-related-en/0019 Syntactic Rules and a Necessary and Sufficient Condition for BHM Standard Forms.pdf>) |
| 0022 | [BMS标准式的充要条件](googology-related-zh/BMS标准式的充要条件.pdf) | [A Syntactic Criterion for BMS Standard Forms](<googology-related-en/0022 A Syntactic Criterion for BMS Standard Forms.pdf>) |
| 0029 | [BTBMS标准式的充要条件](googology-related-zh/BTBMS标准式的充要条件.pdf) | [A Syntactic Criterion for Standard BTBMS Expressions](<googology-related-en/0029 A Syntactic Criterion for Standard BTBMS Expressions.pdf>) |
| 0040 | [EBO以下十一种序数记号的互译](googology-related-zh/EBO以下十一种序数记号的互译.pdf) | [Translating Eleven Ordinal Notation Systems below the Extended Buchholz Ordinal](<googology-related-en/0040 Translating Eleven Ordinal Notation Systems below the Extended Buchholz Ordinal.pdf>) |
| 0046 | [HPrSS标准式的充要条件](googology-related-zh/HPrSS标准式的充要条件.pdf) | [The Syntax of HPrSS Standard Forms — Necessary and Sufficient Conditions](<googology-related-en/0046 The Syntax of HPrSS Standard Forms Necessary and Sufficient Conditions.pdf>) |
| 0047 | [HPrSS的标准化](googology-related-zh/HPrSS的标准化.pdf) | [Primitive Recursive Normalization of Arbitrary Legal HPrSS Expressions](<googology-related-en/0047 Primitive Recursive Normalization of Arbitrary Legal HPrSS Expressions.pdf>) |
| 0049 | [iBLP标准式的充要条件](googology-related-zh/iBLP标准式的充要条件.pdf) | [A Finite Syntactic Criterion for the Standard Forms of iBLP](<googology-related-en/0049 A Finite Syntactic Criterion for the Standard Forms of iBLP.pdf>) |
| 0056 | [Kleene's O的扩展](<googology-related-zh/Kleene%27s O的扩展.pdf>) | [From Kleene's Notations to Nonrecursive Ordinals](<googology-related-en/0056 From Kleene s Notations to Nonrecursive Ordinals.pdf>) |
| 0060 | [LPrSS标准式的充要条件](googology-related-zh/LPrSS标准式的充要条件.pdf) | [A Syntactic Characterization of the Standard Forms of LPrSS](<googology-related-en/0060 A Syntactic Characterization of the Standard Forms of LPrSS.pdf>) |
| 0061 | [LPrSS的标准化](googology-related-zh/LPrSS的标准化.pdf) | [Normalization of LPrSS](<googology-related-en/0061 Normalization of LPrSS.pdf>) |
| 0072 | [omega-Y标准式的充要条件](googology-related-zh/omega-Y标准式的充要条件.pdf) | [A Syntactic Criterion for Standard Forms in ω-Y](<googology-related-en/0072 A Syntactic Criterion for Standard Forms in omega -Y.pdf>) |
| 0081 | [PrSS标准式的充要条件](googology-related-zh/PrSS标准式的充要条件.pdf) | [A Syntactic Characterization of PrSS Standard Forms — Necessary and Sufficient Conditions](<googology-related-en/0081 A Syntactic Characterization of PrSS Standard Forms Necessary and Sufficient Conditions.pdf>) |
| 0082 | [PrSS的标准化](googology-related-zh/PrSS的标准化.pdf) | [Standardization of PrSS](<googology-related-en/0082 Standardization of PrSS.pdf>) |
| 0122 | [ωMN2标准式的充要条件](googology-related-zh/ωMN2标准式的充要条件.pdf) | [A Syntactic Criterion for Standard Forms in the Repaired ωMN2](<googology-related-en/0122 A Syntactic Criterion for Standard Forms in the Repaired omega MN2.pdf>) |
| 0165 | [两行BMS标准式的充要条件](googology-related-zh/两行BMS标准式的充要条件.pdf) | [A Syntactic Characterization of Standard Forms in Two-Row BMS](<googology-related-en/0165 A Syntactic Characterization of Standard Forms in Two-Row BMS.pdf>) |
| 0166 | [两行BMS的标准化](googology-related-zh/两行BMS的标准化.pdf) | [Global Standardization for Two-Row BMS](<googology-related-en/0166 Global Standardization for Two-Row BMS.pdf>) |
| 0231 | [全体Σ1稳定序数的折叠记号](googology-related-zh/全体Σ1稳定序数的折叠记号.pdf) | [Ordinal Collapsing Functions for All Σ₁-Stable Ordinals](<googology-related-en/0231 Ordinal Collapsing Functions for All Sigma 1 -Stable Ordinals.pdf>) |
| 0232 | [全体Σ₂稳定序数的折叠记号](googology-related-zh/全体Σ₂稳定序数的折叠记号.pdf) | [A Collapsing Notation for All Σ₂-Stable Ordinals](<googology-related-en/0232 A Collapsing Notation for All Sigma 2 -Stable Ordinals.pdf>) |
| 0326 | [单行BHM标准式的充要条件](googology-related-zh/单行BHM标准式的充要条件.pdf) | [A Syntactic Characterization of the Standard Forms of One-Row BHM (HSS)](<googology-related-en/0326 A Syntactic Characterization of the Standard Forms of One-Row BHM HSS.pdf>) |
| 0327 | [单行BSM标准式的充要条件](googology-related-zh/单行BSM标准式的充要条件.pdf) | [Syntax and a Necessary and Sufficient Criterion for One-Row BSM Standard Forms](<googology-related-en/0327 Syntax and a Necessary and Sufficient Criterion for One-Row BSM Standard Forms.pdf>) |
| 0334 | [历史记号补充](googology-related-zh/历史记号补充.pdf) | [Selected Historical Notations — 18 Proposed Additions](<googology-related-en/0334 Selected Historical Notations 18 Proposed Additions historical-checklist.pdf>) |
| 0428 | [多层树递归记号](googology-related-zh/多层树递归记号.pdf) | [Multilevel Tree Recursion Notation](<googology-related-en/0428 Multilevel Tree Recursion Notation.pdf>) |
| 0436 | [多行BMS的标准化（未完成）](googology-related-zh/多行BMS的标准化（未完成）.pdf) | [Finite Standardization for Multiline BMS](<googology-related-en/0436 Finite Standardization for Multiline BMS.pdf>) |
| 0449 | [大数记号与递归序数记号补充](googology-related-zh/大数记号与递归序数记号补充.pdf) | [Large-number Notations and Recursive Ordinal Notations](<googology-related-en/0449 Large-number Notations and Recursive Ordinal Notations.pdf>) |
| 0576 | [折叠基本列问题](googology-related-zh/折叠基本列问题.pdf) | [The Collapsing Fundamental Sequence Problem](<googology-related-en/0576 The Collapsing Fundamental Sequence Problem.pdf>) |
| 0666 | [最大系数折叠记号](googology-related-zh/最大系数折叠记号.pdf) | [Maximum-Coefficient Collapsing Notation](<googology-related-en/0666 Maximum-Coefficient Collapsing Notation.pdf>) |
| 0744 | [构造性树序数记号](googology-related-zh/构造性树序数记号.pdf) | [Constructive Tree Ordinal Notation](<googology-related-en/0744 Constructive Tree Ordinal Notation.pdf>) |
| 0944 | [至EBO的形式化递归序数](googology-related-zh/至EBO的形式化递归序数.pdf) | [An Agda Formalization of the Extended Buchholz Ordinal](<googology-related-en/0944 1 Main Theorem and the Original Problem.pdf>) |
| 0968 | [证明论记号补充](googology-related-zh/证明论记号补充.pdf) | [Proposed Additions to the Chapter on Proof-Theoretic Notations](<googology-related-en/0968 Proposed Additions to the Chapter on Proof-Theoretic Notations.pdf>) |
| 1083 | [非递归序数基本列的良序选择法](googology-related-zh/非递归序数基本列的良序选择法.pdf) | [Well-Order Selection and Fundamental Sequences for Nonrecursive Ordinals](<googology-related-en/1083 Well-Order Selection and Fundamental Sequences for Nonrecursive Ordinals.pdf>) |
| 1084 | [非递归序数的Bachmann基本列](googology-related-zh/非递归序数的Bachmann基本列.pdf) | [Norms and Bachmann Fundamental Sequences on Countable Nonrecursive Ordinals](<googology-related-en/1084 Norms and Bachmann Fundamental Sequences on Countable Nonrecursive Ordinals.pdf>) |
| 1148 | [IHSS与BM4完整供体初段的秩等式](googology-related-zh/IHSS与BM4完整供体初段的秩等式.pdf) | [IHSS and BM4 — Rank Equality for Full Donor Initial Segments](googology-related-en/IHSS_BM4_Donor_Rank_Equality.pdf) |
| 1149 | [IHSS与BM4完整初段的双向嵌入](googology-related-zh/IHSS与BM4完整初段的双向嵌入.pdf) | [IHSS and BM4 — Mutual Embeddings of Full Initial Segments](googology-related-en/IHSS_BM4_Mutual_Embeddings.pdf) |
| 1150 | [IHSS与BM4的单参数初段比较](googology-related-zh/IHSS与BM4的单参数初段比较.pdf) | [IHSS and BM4 — A One-Parameter Comparison of Initial Segments](googology-related-en/IHSS_BM4_One_Parameter_Comparison.pdf) |
| 1151 | [IHSS与BM4的特殊单参数初段同构](googology-related-zh/IHSS与BM4的特殊单参数初段同构.pdf) | [IHSS and BM4 — Order Isomorphisms of Special One-Parameter Initial Segments](googology-related-en/IHSS_BM4_One_Parameter_Order_Isomorphisms.pdf) |
| 1152 | [IHSS与三行BMS的序型等式](googology-related-zh/IHSS与三行BMS的序型等式.pdf) | [Equality of Order Types for IHSS Hydra and Three-Row BMS](googology-related-en/IHSS_Hydra_and_Three-Row_BMS.pdf) |
| 1208 | [两版 ε₀MN 纯整数标准域的精确种子与可达判定](googology-related-zh/两版ε₀MN纯整标准域的精确识别.pdf) | [Exact Seeds and Decidable Reachability for the Integer-Height Standard Domains of Both Versions of ε₀MN](googology-related-en/Epsilon0MN_Integer_Seeds.pdf) |

</details>

<details>
<summary>证明论、集合论与大基数（75 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0006 | [ACA₀的BMS序数表达式](googology-related-zh/ACA₀的BMS序数表达式.pdf) | [A BMS Ordinal Expression for ACA₀](<googology-related-en/0006 A BMS Ordinal Expression for mathsf ACA 0.pdf>) |
| 0009 | [ATR₀的BMS序数表达式](googology-related-zh/ATR₀的BMS序数表达式.pdf) | [A BMS Ordinal Expression for Arithmetical Transfinite Recursion](<googology-related-en/0009 A BMS Ordinal Expression for Arithmetical Transfinite Recursion.pdf>) |
| 0020 | [BMS=Z2的文字版证明](googology-related-zh/BMS=Z2的文字版证明.pdf) | [Equality of the Proof-Theoretic Ordinals of the Bashicu Matrix System and Full Second-Order Arithmetic](<googology-related-en/0020 Equality of the Proof-Theoretic Ordinals of the Bashicu Matrix System and Full Second-Or.pdf>) |
| 0027 | [BO不能证明三价以下图子式定理](googology-related-zh/BO不能证明三价以下图子式定理.pdf) | [Strict Separation of the Well-Ordering of BO from the Subcubic Graph Minor Theorem](<googology-related-en/0027 Strict Separation of the Well-Ordering of BO from the Subcubic Graph Minor Theorem.pdf>) |
| 0057 | [KP集合论的BMS证明论序数](googology-related-zh/KP集合论的BMS证明论序数.pdf) | [The Proof-Theoretic Ordinal of KP Set Theory in BMS](<googology-related-en/0057 The Proof-Theoretic Ordinal of KP Set Theory in BMS.pdf>) |
| 0085 | [RCA₀的BMS序数表达式](googology-related-zh/RCA₀的BMS序数表达式.pdf) | [The Proof-Theoretic Ordinal of RCA₀ — Its Exact Expression in BMS](<googology-related-en/0085 The Proof-Theoretic Ordinal of RCA Its Exact Expression in BMS.pdf>) |
| 0114 | [WKL₀的BMS证明论序数](googology-related-zh/WKL₀的BMS证明论序数.pdf) | [The Proof-Theoretic Ordinal of WKL₀ in BMS Notation](<googology-related-en/0114 The Proof-Theoretic Ordinal of mathrm WKL 0 in BMS Notation.pdf>) |
| 0117 | [ZFC的序数分析](googology-related-zh/ZFC的序数分析.pdf) | [The Dots Bookmark Game and the Proof-Theoretic Ordinals of ZF and ZFC](<googology-related-en/0117 The Dots Bookmark Game and the Proof-Theoretic Ordinals of ZF and ZFC.pdf>) |
| 0118 | [Zω的序数分析](googology-related-zh/Zω的序数分析.pdf) | [Graph Clocks for Finite-Order Arithmetic and a Recursive Ordinal Notation for Z_ω](<googology-related-en/0118 Graph Clocks for Finite-Order Arithmetic and a Recursive Ordinal Notation for Z omega.pdf>) |
| 0120 | [Π4反射序数折叠函数](googology-related-zh/Π4反射序数折叠函数.pdf) | [An Ordinal Collapsing System Including Π₄-Reflecting Ordinals](<googology-related-en/0120 An Ordinal Collapsing System Including Pi 4 -Reflecting Ordinals.pdf>) |
| 0121 | [Π¹₁-CA₀的BMS序数表达式](googology-related-zh/Π¹₁-CA₀的BMS序数表达式.pdf) | [The BM4 Representation of the Proof-Theoretic Ordinal of Π¹₁-CA₀](<googology-related-en/0121 The BM4 Representation of the Proof-Theoretic Ordinal of Pi 1 1 text - mathrm CA 0.pdf>) |
| 0133 | [一阶间隙序数折叠函数](googology-related-zh/一阶间隙序数折叠函数.pdf) | [Collapsing Notations for First-Order Gap Ordinals](<googology-related-en/0133 Collapsing Notations for First-Order Gap Ordinals.pdf>) |
| 0207 | [任意有限阶反射序数折叠函数](googology-related-zh/任意有限阶反射序数折叠函数.pdf) | [Collapsing Functions for Reflection Ordinals of Arbitrary Finite Order](<googology-related-en/0207 Collapsing Functions for Reflection Ordinals of Arbitrary Finite Order.pdf>) |
| 0211 | [任意阶间隙序数折叠函数](googology-related-zh/任意阶间隙序数折叠函数.pdf) | [A Unified Collapsing Function for Gap Ordinals of Arbitrary Order](<googology-related-en/0211 A Unified Collapsing Function for Gap Ordinals of Arbitrary Order.pdf>) |
| 0233 | [全有限阶Σ稳定序数折叠函数](googology-related-zh/全有限阶Σ稳定序数折叠函数.pdf) | [Ordinal Collapsing Functions for Σₙ-Stable Ordinals at All Finite Levels](<googology-related-en/0233 Ordinal Collapsing Functions for Sigma n -Stable Ordinals at All Finite Levels.pdf>) |
| 0245 | [内模型补充](googology-related-zh/内模型补充.pdf) | [Inner Models — A Supplementary Catalogue and Definitions](<googology-related-en/0245 Inner Models A Supplementary Catalogue and Definitions.pdf>) |
| 0315 | [单个Σ1稳定序数折叠函数](googology-related-zh/单个Σ1稳定序数折叠函数.pdf) | [Ordinal Collapsing Functions with a Σ₁-Stable Ordinal](<googology-related-en/0315 Ordinal Collapsing Functions with a Sigma 1 -Stable Ordinal.pdf>) |
| 0407 | [图子式定理证明论序数](googology-related-zh/图子式定理证明论序数.pdf) | [Buchholz Lower and Upper Bounds on the Proof-Theoretic Ordinal of the Graph Minor Theorem](<googology-related-en/0407 Buchholz Lower and Upper Bounds on the Proof-Theoretic Ordinal of the Graph Minor Theore.pdf>) |
| 0442 | [大基数定义补充](googology-related-zh/大基数定义补充.pdf) | [Supplemental Definitions for the Large-Cardinal Chapter](<googology-related-en/0442 Supplemental Definitions for the Large-Cardinal Chapter.pdf>) |
| 0530 | [度数不超过三的图子式定理](googology-related-zh/度数不超过三的图子式定理.pdf) | [The Graph Minor Theorem for Maximum Degree at Most Three](<googology-related-en/0530 The Graph Minor Theorem for Maximum Degree at Most Three.pdf>) |
| 0549 | [强非递归序数补充](googology-related-zh/强非递归序数补充.pdf) | [How Far Can Strong Nonrecursive Ordinals Be Increased?](<googology-related-en/0549 How Far Can Strong Nonrecursive Ordinals Be Increased.pdf>) |
| 0835 | [相对化序数分析与序数折叠函数](googology-related-zh/相对化序数分析与序数折叠函数.pdf) | [Relativized Ordinal Analysis and Ordinal Collapsing Functions of Aguilera, Fernández, and Joosten](<googology-related-en/0835 Relativized Ordinal Analysis and Ordinal Collapsing Functions of Aguilera Fern ndez and .pdf>) |
| 0967 | [证明论公理体系补充](googology-related-zh/证明论公理体系补充.pdf) | [Proof-Theoretic Ordinals](<googology-related-en/0967 Proof-Theoretic Ordinals.pdf>) |
| 1039 | [递归Mahlo序数折叠函数](googology-related-zh/递归Mahlo序数折叠函数.pdf) | [Collapsing Functions and Recursive Notations for Recursively Mahlo Ordinals](<googology-related-en/1039 Collapsing Functions and Recursive Notations for Recursively Mahlo Ordinals.pdf>) |
| 1040 | [递归不可达序数折叠函数](googology-related-zh/递归不可达序数折叠函数.pdf) | [Collapsing Functions for Recursively Inaccessible Ordinals](<googology-related-en/1040 Collapsing Functions for Recursively Inaccessible Ordinals.pdf>) |
| 1043 | [递归弱紧致序数折叠函数](googology-related-zh/递归弱紧致序数折叠函数.pdf) | [Collapsing Functions for Recursively Weakly Compact Ordinals](<googology-related-en/1043 Collapsing Functions for Recursively Weakly Compact Ordinals.pdf>) |
| 1112 | [随机实数模型的插值反例](googology-related-zh/随机实数模型的插值反例.pdf) | [A Counterexample to the Interpolation Classification in a Random-Real Model](<googology-related-en/A Counterexample to the Interpolation Classification in a Random-Real Model.pdf>) |
| 1116 | [Almost-n-huge基数与Laver表首行周期的有限迭代](googology-related-zh/Almost-n-huge基数与Laver表首行周期的有限迭代.pdf) | [Almost n-Huge Cardinals and Laver Table Periods](googology-related-en/Almost_n_Huge_and_Laver_Table_Periods.pdf) |
| 1137 | [真算术模型的类型扩张障碍](googology-related-zh/真算术模型的类型扩张障碍.pdf) | [An Obstruction to Type-Theoretic Expansions of Models of True Arithmetic](<googology-related-en/An Obstruction to Type-Theoretic Expansions of Models of True Arithmetic.pdf>) |
| 1138 | [无替换时的算术保守性](googology-related-zh/无替换时的算术保守性.pdf) | [Arithmetic Conservativity Without Replacement](<googology-related-en/Arithmetic Conservativity Without Replacement.pdf>) |
| 1139 | [命题理论的算术表示-完整刻画](googology-related-zh/命题理论的算术表示-完整刻画.pdf) | [Arithmetic Representations of Propositional Theories](<googology-related-en/Arithmetic Representations of Propositional Theories.pdf>) |
| 1140 | [可容许片段的贝特可定义性完整否定解](googology-related-zh/可容许片段的贝特可定义性完整否定解.pdf) | [Beth Definability for Admissible Fragments](<googology-related-en/Beth Definability for Admissible Fragments.pdf>) |
| 1142 | [无序自由变量算术的可判定性](googology-related-zh/无序自由变量算术的可判定性.pdf) | [Decidability of Order-Free Free-Variable Arithmetic](<googology-related-en/Decidability of Order-Free Free-Variable Arithmetic.pdf>) |
| 1145 | [F1的全性与任意有限阶巨大基数的统一反射](googology-related-zh/F1的全性与任意有限阶巨大基数的统一反射.pdf) | [Totality of F₁ and Uniform Reflection for Huge Cardinals of Every Finite Order](googology-related-en/F1_Totality_and_Uniform_Reflection_for_Huge_Cardinals_of_Every_Finite_Order.pdf) |
| 1146 | [强序数度与图灵度的一阶理论分离](googology-related-zh/强序数度与图灵度的一阶理论分离.pdf) | [First-Order Theoretical Separation of Strong Ordinal Degrees and Turing Degrees](<googology-related-en/First-Order Theoretical Separation of Strong Ordinal Degrees and Turing Degrees.pdf>) |
| 1147 | [首个相对稳定序数的禁区](googology-related-zh/首个相对稳定序数的禁区.pdf) | [Forbidden Intervals for the First Relatively Stable Ordinal](<googology-related-en/Forbidden Intervals for the First Relatively Stable Ordinal.pdf>) |
| 1153 | [KPΠ₃的证明论序数在BMS中的表达](googology-related-zh/KPΠ₃的证明论序数在BMS中的表达.pdf) | [KPΠ₃ in BMS](googology-related-en/KP-Pi3_in_BMS.pdf) |
| 1154 | [KPΠω的证明论序数在BMS中的表达式](googology-related-zh/KPΠω的证明论序数在BMS中的表达式.pdf) | [KPΠω in BMS](googology-related-en/KP-PiOmega_in_BMS.pdf) |
| 1155 | [KPM的证明论序数在BMS中的表达](googology-related-zh/KPM的证明论序数在BMS中的表达.pdf) | [KPM in BMS](googology-related-en/KPM_in_BMS.pdf) |
| 1156 | [KP的有限阶稳定性与二阶算术Z2](googology-related-zh/KP的有限阶稳定性与二阶算术Z2.pdf) | [Finite Levels of Stability in KP and Second-Order Arithmetic Z₂](googology-related-en/KP_Stability_and_Second_Order_Arithmetic_Z2.pdf) |
| 1157 | [KPi的证明论序数在BMS中的表达式](googology-related-zh/KPi的证明论序数在BMS中的表达式.pdf) | [KPi in BMS](googology-related-en/KPi_in_BMS.pdf) |
| 1158 | [序数的整度](googology-related-zh/序数的整度.pdf) | [Ordinal Roundness](googology-related-en/Ordinal_Roundness.pdf) |
| 1159 | [Π¹₁-TR₀的精确上界与Rathjen折叠函数](googology-related-zh/Π¹₁-TR₀的精确上界与Rathjen折叠函数.pdf) | [The Exact Upper Bound for Π¹₁-TR₀ and Rathjen’s Collapsing Functions](googology-related-en/Pi11-TR0_Rathjen_Collapsing_Functions.pdf) |
| 1160 | [Π¹₁-TR₀的证明论序数在BMS中的表达式](googology-related-zh/Π¹₁-TR₀的证明论序数在BMS中的表达式.pdf) | [Π¹₁-TR₀ in BMS](googology-related-en/Pi11-TR0_in_BMS.pdf) |
| 1161 | [有限次投射跳跃的证明论序数与BMS对角矩阵](googology-related-zh/有限次投射跳跃的证明论序数与BMS对角矩阵.pdf) | [Proof-Theoretic Ordinals of Finitely Many Projective Jumps and Bashicu Diagonal Matrices](<googology-related-en/Proof-Theoretic Ordinals of Finitely Many Projective Jumps and Bashicu Diagonal Matrices.pdf>) |
| 1163 | [递归可扩张基数的定义与性质](googology-related-zh/递归可扩张基数的定义与性质.pdf) | [Recursive Extendible Cardinals - Definition and Properties](<googology-related-en/Recursive Extendible Cardinals - Definition and Properties.pdf>) |
| 1164 | [递归巨大基数的定义与性质](googology-related-zh/递归巨大基数的定义与性质.pdf) | [Recursive Huge Cardinals - Definition and Properties](<googology-related-en/Recursive Huge Cardinals - Definition and Properties.pdf>) |
| 1165 | [递归超马洛基数的定义与性质](googology-related-zh/递归超马洛基数的定义与性质.pdf) | [Recursive Hyper-Mahlo Cardinals - Definition and Properties](<googology-related-en/Recursive Hyper-Mahlo Cardinals - Definition and Properties.pdf>) |
| 1166 | [递归I0基数的定义与性质](googology-related-zh/递归I0基数的定义与性质.pdf) | [Recursive I0 Cardinals - Definition and Properties](<googology-related-en/Recursive I0 Cardinals - Definition and Properties.pdf>) |
| 1167 | [递归I1基数的定义与性质](googology-related-zh/递归I1基数的定义与性质.pdf) | [Recursive I1 Cardinals - Definition and Properties](<googology-related-en/Recursive I1 Cardinals - Definition and Properties.pdf>) |
| 1168 | [递归I3基数的定义与性质](googology-related-zh/递归I3基数的定义与性质.pdf) | [Recursive I3 Cardinals - Definition and Properties](<googology-related-en/Recursive I3 Cardinals - Definition and Properties.pdf>) |
| 1169 | [递归不可达基数的定义与性质](googology-related-zh/递归不可达基数的定义与性质.pdf) | [Recursive Inaccessible Cardinals - Definition and Properties](<googology-related-en/Recursive Inaccessible Cardinals - Definition and Properties.pdf>) |
| 1170 | [递归不可描述基数的定义与性质](googology-related-zh/递归不可描述基数的定义与性质.pdf) | [Recursive Indescribable Cardinals - Definition and Properties](<googology-related-en/Recursive Indescribable Cardinals - Definition and Properties.pdf>) |
| 1171 | [递归马洛基数的定义与性质](googology-related-zh/递归马洛基数的定义与性质.pdf) | [Recursive Mahlo Cardinals - Definition and Properties](<googology-related-en/Recursive Mahlo Cardinals - Definition and Properties.pdf>) |
| 1172 | [递归可测基数的定义与性质](googology-related-zh/递归可测基数的定义与性质.pdf) | [Recursive Measurable Cardinals - Definition and Properties](<googology-related-en/Recursive Measurable Cardinals - Definition and Properties.pdf>) |
| 1173 | [递归正则基数的定义与性质](googology-related-zh/递归正则基数的定义与性质.pdf) | [Recursive Regular Cardinals - Definition and Properties](<googology-related-en/Recursive Regular Cardinals - Definition and Properties.pdf>) |
| 1174 | [递归精明基数的定义与性质](googology-related-zh/递归精明基数的定义与性质.pdf) | [Recursive Shrewd Cardinals - Definition and Properties](<googology-related-en/Recursive Shrewd Cardinals - Definition and Properties.pdf>) |
| 1175 | [递归强基数的定义与性质](googology-related-zh/递归强基数的定义与性质.pdf) | [Recursive Strong Cardinals - Definition and Properties](<googology-related-en/Recursive Strong Cardinals - Definition and Properties.pdf>) |
| 1176 | [递归强紧致基数的定义与性质](googology-related-zh/递归强紧致基数的定义与性质.pdf) | [Recursive Strongly Compact Cardinals - Definition and Properties](<googology-related-en/Recursive Strongly Compact Cardinals - Definition and Properties.pdf>) |
| 1177 | [递归微妙基数的定义与性质](googology-related-zh/递归微妙基数的定义与性质.pdf) | [Recursive Subtle Cardinals - Definition and Properties](<googology-related-en/Recursive Subtle Cardinals - Definition and Properties.pdf>) |
| 1178 | [递归超紧致基数的定义与性质](googology-related-zh/递归超紧致基数的定义与性质.pdf) | [Recursive Supercompact Cardinals - Definition and Properties](<googology-related-en/Recursive Supercompact Cardinals - Definition and Properties.pdf>) |
| 1179 | [递归n阶巨大基数的定义与性质](googology-related-zh/递归n阶巨大基数的定义与性质.pdf) | [Recursive n-Huge Cardinals - Definition and Properties](<googology-related-en/Recursive n-Huge Cardinals - Definition and Properties.pdf>) |
| 1180 | [递归全阶巨大基数的定义与性质](googology-related-zh/递归全阶巨大基数的定义与性质.pdf) | [Recursively All-Order Huge Cardinals - Definition and Properties](<googology-related-en/Recursively All-Order Huge Cardinals - Definition and Properties.pdf>) |
| 1181 | [递归弱紧致基数的定义与性质](googology-related-zh/递归弱紧致基数的定义与性质.pdf) | [Recursively Weakly Compact Cardinals - Definition and Properties](<googology-related-en/Recursively Weakly Compact Cardinals - Definition and Properties.pdf>) |
| 1182 | [保基数外模型的相对独立性](googology-related-zh/保基数外模型的相对独立性.pdf) | [Relative Independence of Cardinal-Preserving Outer Models](<googology-related-en/Relative Independence of Cardinal-Preserving Outer Models.pdf>) |
| 1183 | [投射决定性的相对独立性](googology-related-zh/投射决定性的相对独立性.pdf) | [Relative Independence of Projective Determinacy](<googology-related-en/Relative Independence of Projective Determinacy.pdf>) |
| 1198 | [无参数投射理解的证明论序数与BMS三列截点](googology-related-zh/无参数投射理解的证明论序数与BMS三列截点.pdf) | [The proof-theoretic ordinal of parameter-free projective comprehension and the three-column cut in the Bashicu matrix system](<googology-related-en/The proof-theoretic ordinal of parameter-free projective comprehension and the three-column cut in the Bashicu matrix system.pdf>) |
| 1202 | [二阶算术子系统证明论序数的BMS表达式-1](googology-related-zh/二阶算术子系统证明论序数的BMS表达式-1.pdf) | [Subsystems of Z₂ in BMS — Part 1](<googology-related-en/Z2 subsystem in BMS-1.pdf>) |
| 1203 | [二阶算术子系统证明论序数的BMS表达式-2](googology-related-zh/二阶算术子系统证明论序数的BMS表达式-2.pdf) | [Subsystems of Z₂ in BMS — Part 2](<googology-related-en/Z2 subsystem in BMS-2.pdf>) |
| 1204 | [二阶算术子系统证明论序数的BMS表达式-3](googology-related-zh/二阶算术子系统证明论序数的BMS表达式-3.pdf) | [Subsystems of Z₂ in BMS — Part 3](<googology-related-en/Z2 subsystem in BMS-3.pdf>) |
| 1209 | [F₁ 全性与秩入秩嵌入的分段迭代反射](googology-related-zh/F1全性与秩入秩嵌入的分段迭代反射.pdf) | [The Totality of F₁ and Reflection for Rank-into-Rank Iterations on Bounded Segments](googology-related-en/F1_Totality_and_Reflection_for_Rank-into-Rank_Iterations_on_Bounded_Segments.pdf) · [另译本，16 页](googology-related-en/04_F1_Totality_and_Rank_into_Rank_Segment_Iteration.pdf) |
| 2230 | [高阶 Laver 表纱线序型与迹链理论的证明论序数](googology-related-zh/高阶Laver表纱线序型与迹链理论的证明论序数.pdf) | [Order Types of Higher-Order Laver Table Yarns and Proof-Theoretic Ordinals of Trace Chain Theories](googology-related-en/02_Yarn_Order_Types_and_Trace_Chain_Ordinals.pdf) |
| 2234 | [F₁ 全性推出分段迭代反射的证明核验](googology-related-zh/LTY-F1函数完全性的证明论强度.pdf) | [Verifying the Proof That Totality of F₁ Implies Reflection for Segment Iteration](googology-related-en/07_F1_Totality_and_Segment_Iteration_Reflection.pdf) |
| 2236 | [高阶 Laver 表纱线函数全性与统一算术反射的等价证明](googology-related-zh/LTY-Fn函数完全性的证明论强度.pdf) | [Equivalence Between Totality of Higher-Order Laver Table Yarn Functions and Uniform Arithmetical Reflection](googology-related-en/09_Yarn_Function_Totality_and_Uniform_Arithmetical_Reflection.pdf) |
| 2237 | [T_seg 和 T_m 的证明论强度](googology-related-zh/T_seg和T_m的证明论强度.pdf) | [The Proof-Theoretic Strength of T_seg and T_m](googology-related-en/10_Proof_Theoretic_Strength_of_Tseg_and_Tm.pdf) |

</details>

<details>
<summary>序型、秩与无限游戏（57 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0074 | [On0上有限超越元的上下界](googology-related-zh/On0上有限超越元的上下界.pdf) | [Transcendental Elements of the Characteristic-Zero Ordinal Field On₀](<googology-related-en/0074 Transcendental Elements of the Characteristic-Zero Ordinal Field mathrm On 0.pdf>) |
| 0075 | [On0第一个超越元的上下界](googology-related-zh/On0第一个超越元的上下界.pdf) | [The First Transcendental Element of the Ordinal Field On₀ in Characteristic Zero](<googology-related-en/0075 The First Transcendental Element of the Ordinal Field mathrm On 0 in Characteristic Zero.pdf>) |
| 0076 | [On_p上有限超越元的上下界](googology-related-zh/On_p上有限超越元的上下界.pdf) | [Transcendental Elements of the Ordinal Fields Onₚ and Their Bounds](<googology-related-en/0076 Transcendental Elements of the Ordinal Fields mathrm On p and Their Bounds.pdf>) |
| 0169 | [串并偏序序型的序型](googology-related-zh/串并偏序序型的序型.pdf) | [The Order Type of Finite Series–Parallel Posets](<googology-related-en/0169 The Order Type of Finite Series Parallel Posets.pdf>) |
| 0174 | [丹若积分四秩的序型](googology-related-zh/丹若积分四秩的序型.pdf) | [Order Types of the Four Denjoy Ranks](<googology-related-en/0174 Order Types of the Four Denjoy Ranks.pdf>) |
| 0187 | [二维子移位导集秩的序型](googology-related-zh/二维子移位导集秩的序型.pdf) | [The Order Type of Derivative Ranks of Two-Dimensional Subshifts](<googology-related-en/0187 The Order Type of Derivative Ranks of Two-Dimensional Subshifts.pdf>) |
| 0198 | [产生递归序数的数学问题](googology-related-zh/产生递归序数的数学问题.pdf) | [Recursive Ordinals in Mathematical Problems](<googology-related-en/0198 Recursive Ordinals in Mathematical Problems.pdf>) |
| 0224 | [余图诱导序型的序型](googology-related-zh/余图诱导序型的序型.pdf) | [The Order Type of Cographs under Induced Embedding](<googology-related-en/0224 The Order Type of Cographs under Induced Embedding.pdf>) |
| 0289 | [初等可和群等级的序型](googology-related-zh/初等可和群等级的序型.pdf) | [The Order Type of Elementary Amenable Group Ranks](<googology-related-en/0289 The Order Type of Elementary Amenable Group Ranks.pdf>) |
| 0301 | [加法链缺陷问题](googology-related-zh/加法链缺陷问题.pdf) | [The Addition-Chain Defect Problem](<googology-related-en/0301 The Addition-Chain Defect Problem.pdf>) |
| 0321 | [单栈排列序型的序型](googology-related-zh/单栈排列序型的序型.pdf) | [The Order Type of Single-Stack Permutations](<googology-related-en/0321 The Order Type of Single-Stack Permutations.pdf>) |
| 0354 | [可分排列序型的序型](googology-related-zh/可分排列序型的序型.pdf) | [The Order Type of Separable Permutations](<googology-related-en/0354 The Order Type of Separable Permutations.pdf>) |
| 0355 | [可微函数验证秩的序型](googology-related-zh/可微函数验证秩的序型.pdf) | [The Order Type of the Differentiability Verification Rank](<googology-related-en/0355 The Order Type of the Differentiability Verification Rank.pdf>) |
| 0356 | [可数序数尺问题](googology-related-zh/可数序数尺问题.pdf) | [The Countable Ordinal Ruler Problem](<googology-related-en/0356 The Countable Ordinal Ruler Problem.pdf>) |
| 0357 | [可数紧集导集的序型](googology-related-zh/可数紧集导集的序型.pdf) | [The Order Types of Derivatives of Countable Compact Sets](<googology-related-en/0357 The Order Types of Derivatives of Countable Compact Sets.pdf>) |
| 0358 | [可数群的长度的序型](googology-related-zh/可数群的长度的序型.pdf) | [The Order Type of the Length of Countable Groups](<googology-related-en/0358 The Order Type of the Length of Countable Groups.pdf>) |
| 0359 | [可数集的拉多反例问题](googology-related-zh/可数集的拉多反例问题.pdf) | [The Rado Counterexample for Countable Sets](<googology-related-en/0359 The Rado Counterexample for Countable Sets.pdf>) |
| 0372 | [同阶函数极限比问题](googology-related-zh/同阶函数极限比问题.pdf) | [Limiting Ratios of Functions of the Same Growth Order](<googology-related-en/0372 Limiting Ratios of Functions of the Same Growth Order.pdf>) |
| 0409 | [图的构造序的序型](googology-related-zh/图的构造序的序型.pdf) | [The Order Types of Graph Construction Orders](<googology-related-en/0409 The Order Types of Graph Construction Orders.pdf>) |
| 0453 | [子移位正熵层级的序型](googology-related-zh/子移位正熵层级的序型.pdf) | [The Order Type of the Positive-Entropy Hierarchy of Subshifts](<googology-related-en/0453 The Order Type of the Positive-Entropy Hierarchy of Subshifts.pdf>) |
| 0482 | [导函数可解秩的序型](googology-related-zh/导函数可解秩的序型.pdf) | [Order Type of the Solvability Rank of Derivatives](<googology-related-en/0482 Order Type of the Solvability Rank of Derivatives.pdf>) |
| 0501 | [布尔原子消去的序型](googology-related-zh/布尔原子消去的序型.pdf) | [The Order Type of Boolean Atom Elimination](<googology-related-en/0501 The Order Type of Boolean Atom Elimination.pdf>) |
| 0525 | [序数尺的定义](googology-related-zh/序数尺的定义.pdf) | [A Continuous Ordinal Ruler from Fundamental Sequences](<googology-related-en/0525 A Continuous Ordinal Ruler from Fundamental Sequences.pdf>) |
| 0526 | [序数尺的导集问题](googology-related-zh/序数尺的导集问题.pdf) | [The Derived-Set Problem for Ordinal Rulers](<googology-related-en/0526 The Derived-Set Problem for Ordinal Rulers.pdf>) |
| 0561 | [惰性改进长度的序型](googology-related-zh/惰性改进长度的序型.pdf) | [Order Types of Lazy-Improvement Lengths](<googology-related-en/0561 Order Types of Lazy-Improvement Lengths.pdf>) |
| 0568 | [扩展精细层级高度的序型](googology-related-zh/扩展精细层级高度的序型.pdf) | [Order Types of Heights in the Extended Fine Hierarchy](<googology-related-en/0568 Order Types of Heights in the Extended Fine Hierarchy.pdf>) |
| 0579 | [拟阈图诱导序型的序型](googology-related-zh/拟阈图诱导序型的序型.pdf) | [The Exact Maximal Order Type of Quasi-Threshold Graphs under Induced Subgraph Embedding](<googology-related-en/0579 The Exact Maximal Order Type of Quasi-Threshold Graphs under Induced Subgraph Embedding.pdf>) |
| 0618 | [整数复杂度缺陷问题](googology-related-zh/整数复杂度缺陷问题.pdf) | [The Integer Complexity Defect Problem](<googology-related-en/0618 The Integer Complexity Defect Problem.pdf>) |
| 0641 | [无歧树语言层级的序型](googology-related-zh/无歧树语言层级的序型.pdf) | [The Order Type of the Unambiguous Tree Language Hierarchy](<googology-related-en/0641 The Order Type of the Unambiguous Tree Language Hierarchy.pdf>) |
| 0644 | [无限中国象棋](googology-related-zh/无限中国象棋.pdf) | [Endgame Ordinals in Infinite Xiangqi](<googology-related-en/0644 Endgame Ordinals in Infinite Xiangqi.pdf>) |
| 0646 | [无限围棋](googology-related-zh/无限围棋.pdf) | [The Ordinal Spectrum of Infinite Two-Dimensional First Capture Go](<googology-related-en/0646 The Ordinal Spectrum of Infinite Two-Dimensional First Capture Go.pdf>) |
| 0647 | [无限国际象棋](googology-related-zh/无限国际象棋.pdf) | [The Supremum of Endgame Ordinals in Two-Dimensional Infinite Chess](<googology-related-en/0647 The Supremum of Endgame Ordinals in Two-Dimensional Infinite Chess.pdf>) |
| 0648 | [无限日本将棋](googology-related-zh/无限日本将棋.pdf) | [Endgame Ordinals in Two-Dimensional Infinite Japanese Shogi](<googology-related-en/0648 Endgame Ordinals in Two-Dimensional Infinite Japanese Shogi.pdf>) |
| 0654 | [无限魔方复原问题](googology-related-zh/无限魔方复原问题.pdf) | [The Infinite Rubik's Cube Solving Problem](<googology-related-en/0654 The Infinite Rubik s Cube Solving Problem.pdf>) |
| 0659 | [最佳回应轮数的序型](googology-related-zh/最佳回应轮数的序型.pdf) | [The Order Type of Best-Response Rounds](<googology-related-en/0659 The Order Type of Best-Response Rounds.pdf>) |
| 0706 | [有限下标Niber超越数的上下界](googology-related-zh/有限下标Niber超越数的上下界.pdf) | [Uniform Upper and Lower Bounds for Finitely Indexed Nimber Transcendence Ordinals](<googology-related-en/0706 Uniform Upper and Lower Bounds for Finitely Indexed Nimber Transcendence Ordinals.pdf>) |
| 0735 | [有限集的良拟序问题](googology-related-zh/有限集的良拟序问题.pdf) | [Well-Quasi-Orders on Finite Sets](<googology-related-en/0735 Well-Quasi-Orders on Finite Sets.pdf>) |
| 0772 | [正则分划度序型的序型](googology-related-zh/正则分划度序型的序型.pdf) | [Order Type of the Regular Partition Degrees](<googology-related-en/0772 Order Type of the Regular Partition Degrees.pdf>) |
| 0773 | [正则树连续层级的序型](googology-related-zh/正则树连续层级的序型.pdf) | [Order Type of the Continuous Hierarchy of Regular Tree Languages](<googology-related-en/0773 Order Type of the Continuous Hierarchy of Regular Tree Languages.pdf>) |
| 0790 | [汤普森群嵌入的序型](googology-related-zh/汤普森群嵌入的序型.pdf) | [Order Type of Embeddability in Thompson's Group](<googology-related-en/0790 Order Type of Embeddability in Thompson s Group.pdf>) |
| 0793 | [波兰群轨道秩的序型](googology-related-zh/波兰群轨道秩的序型.pdf) | [The Order Type of Polish Group Orbit Ranks](<googology-related-en/0793 The Order Type of Polish Group Orbit Ranks.pdf>) |
| 0806 | [熵的累积阶的序型](googology-related-zh/熵的累积阶的序型.pdf) | [The Order Type of Orders of Accumulation of Entropy](<googology-related-en/0806 The Order Type of Orders of Accumulation of Entropy.pdf>) |
| 0836 | [相对远距塔高度的序型](googology-related-zh/相对远距塔高度的序型.pdf) | [The Order Type of Heights of Relative Distal Towers](<googology-related-en/0836 The Order Type of Heights of Relative Distal Towers.pdf>) |
| 0858 | [着色森林同态的序型](googology-related-zh/着色森林同态的序型.pdf) | [The Order Type of Colored Forests under Homomorphism](<googology-related-en/0858 The Order Type of Colored Forests under Homomorphism.pdf>) |
| 0883 | [第二个Niber超越数的上下界](googology-related-zh/第二个Niber超越数的上下界.pdf) | [The Second Transcendental Nimber Ordinal](<googology-related-en/0883 The Second Transcendental Nimber Ordinal.pdf>) |
| 0888 | [算术模型轨道秩的序型](googology-related-zh/算术模型轨道秩的序型.pdf) | [The Order-Type Spectrum of Arithmetic-Model Orbit Ranks](<googology-related-en/0888 The Order-Type Spectrum of Arithmetic-Model Orbit Ranks.pdf>) |
| 0925 | [结构普适秩的序型](googology-related-zh/结构普适秩的序型.pdf) | [Order Type of the Structural Universality Rank](<googology-related-en/0925 Order Type of the Structural Universality Rank.pdf>) |
| 0935 | [自动后继树导数的序型](googology-related-zh/自动后继树导数的序型.pdf) | [Order Type of the Automatic Successor Tree Derivative](<googology-related-en/0935 Order Type of the Automatic Successor Tree Derivative.pdf>) |
| 0936 | [自动呈示的序数问题](googology-related-zh/自动呈示的序数问题.pdf) | [Which Ordinals Have Automatic Presentations?](<googology-related-en/0936 Which Ordinals Have Automatic Presentations.pdf>) |
| 0937 | [自动良基关系高度的序型](googology-related-zh/自动良基关系高度的序型.pdf) | [Order Type of the Height of Automatic Well-Founded Relations](<googology-related-en/0937 Order Type of the Height of Automatic Well-Founded Relations.pdf>) |
| 0943 | [自然算术集度的序型](googology-related-zh/自然算术集度的序型.pdf) | [Order Type of the Natural Many-One Degrees of Arithmetical Sets](<googology-related-en/0943 Order Type of the Natural Many-One Degrees of Arithmetical Sets.pdf>) |
| 0960 | [警匪捕获序数问题](googology-related-zh/警匪捕获序数问题.pdf) | [Cop-Robber Capture Ordinals](<googology-related-en/0960 Cop-Robber Capture Ordinals.pdf>) |
| 1005 | [超限渐近维数的序型](googology-related-zh/超限渐近维数的序型.pdf) | [Order Types of Transfinite Asymptotic Dimension](<googology-related-en/1005 Order Types of Transfinite Asymptotic Dimension.pdf>) |
| 1006 | [超限计时空隙问题](googology-related-zh/超限计时空隙问题.pdf) | [The Transfinite Clockability Gap Problem](<googology-related-en/1006 The Transfinite Clockability Gap Problem.pdf>) |
| 1008 | [路代数基座列的序型](googology-related-zh/路代数基座列的序型.pdf) | [The Order Type of the Socle Series of a Path Algebra](<googology-related-en/1008 The Order Type of the Socle Series of a Path Algebra.pdf>) |
| 1020 | [连续函数空间指数的序型](googology-related-zh/连续函数空间指数的序型.pdf) | [The Order Types of Indices for Spaces of Continuous Functions](<googology-related-en/1020 The Order Types of Indices for Spaces of Continuous Functions.pdf>) |
| 1031 | [迭代树同态序型的序型](googology-related-zh/迭代树同态序型的序型.pdf) | [Exact Bounds for the Order Types of Iterated Tree Homomorphism Posets](<googology-related-en/1031 Exact Bounds for the Order Types of Iterated Tree Homomorphism Posets.pdf>) |

</details>

<details>
<summary>超运算、实现与其他专题（59 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0037 | [Davinci数的问题与修复](googology-related-zh/Davinci数的问题与修复.pdf) | [DaVinci's Number — Well-Definedness, Failure Mechanisms, and Rigorous Repairs](<googology-related-en/0037 DaVinci s Number Well-Definedness Failure Mechanisms and Rigorous Repairs.pdf>) |
| 0045 | [Graham–Rothschild 参数集定理的证明](<googology-related-zh/Graham–Rothschild 参数集定理的证明.pdf>) | [The Graham–Rothschild Parameter Sets Theorem and a Complete Proof](<googology-related-en/0045 The Graham Rothschild Parameter Sets Theorem and a Complete Proof.pdf>) |
| 0084 | [Rayo的唯一性](googology-related-zh/Rayo的唯一性.pdf) | [The Rayo Function in a Fixed Set-Theoretic Universe](<googology-related-en/0084 The Rayo Function in a Fixed Set-Theoretic Universe.pdf>) |
| 0092 | [skewes数的下界更新](googology-related-zh/skewes数的下界更新.pdf) | [A Reproducible Computational Improvement to the Lower Bound for Skewes's Number](<googology-related-en/0092 A Reproducible Computational Improvement to the Lower Bound for Skewes s Number.pdf>) |
| 0111 | [wcg函数的修正](googology-related-zh/wcg函数的修正.pdf) | [Two Repairs of Weighted Chain Graphs and the Step-by-Step Expansion of Standard BM4](<googology-related-en/0111 Two Repairs of Weighted Chain Graphs and the Step-by-Step Expansion of Standard BM4.pdf>) |
| 0112 | [wcg无限](googology-related-zh/wcg无限.pdf) | [Non-finiteness of the Weighted Chain Graph Function `wcg(n)`](<googology-related-en/0112 Non-finiteness of the Weighted Chain Graph Function wcg n.pdf>) |
| 0148 | [三进避位幂问题](googology-related-zh/三进避位幂问题.pdf) | [Powers of Two Avoiding the Ternary Digit 2](<googology-related-en/0148 Powers of Two Avoiding the Ternary Digit 2.pdf>) |
| 0168 | [中学代数恒等式问题](googology-related-zh/中学代数恒等式问题.pdf) | [The High School Algebra Identity Problem](<googology-related-en/0168 The High School Algebra Identity Problem.pdf>) |
| 0186 | [二步天使游戏问题](googology-related-zh/二步天使游戏问题.pdf) | [The Power-Two Angel Game](<googology-related-en/0186 The Power-Two Angel Game.pdf>) |
| 0193 | [五级超运算的解析延拓](googology-related-zh/五级超运算的解析延拓.pdf) | [Analytic Continuation of Pentation](<googology-related-en/0193 Analytic Continuation of Pentation.pdf>) |
| 0209 | [任意有限阶超运算的解析延拓](googology-related-zh/任意有限阶超运算的解析延拓.pdf) | [Complex-Height Continuation of Hyperoperations of Arbitrary Finite Rank](<googology-related-en/0209 Complex-Height Continuation of Hyperoperations of Arbitrary Finite Rank.pdf>) |
| 0360 | [可计算性理论补充](googology-related-zh/可计算性理论补充.pdf) | [Computability Theory — Chapter Supplements and Editorial Review](<googology-related-en/0360 Computability Theory Chapter Supplements and Editorial Review.pdf>) |
| 0388 | [四级超运算的解析延拓](googology-related-zh/四级超运算的解析延拓.pdf) | [Analytic Continuation of Tetration](<googology-related-en/0388 Analytic Continuation of Tetration.pdf>) |
| 0443 | [大数理论勘误总表](googology-related-zh/大数理论勘误总表.pdf) | [Master Errata for Large Number Theory](<googology-related-en/0443 Master Errata for Large Number Theory.pdf>) |
| 0444 | [大数理论增补内容清单](googology-related-zh/大数理论增补内容清单.pdf) | [Proposed Additions to The Theory of Large Numbers](<googology-related-en/0444 Proposed Additions to The Theory of Large Numbers.pdf>) |
| 0445 | [大数理论开放问题与研究选题](googology-related-zh/大数理论开放问题与研究选题.pdf) | [Open Problems and Further Research Topics in Theory of Large Numbers](<googology-related-en/0445 Open Problems and Further Research Topics in Theory of Large Numbers.pdf>) |
| 0446 | [大数相关问题补充-1](googology-related-zh/大数相关问题补充-1.pdf) | [Research Topics on Large Numbers for Theory of Large Numbers](<googology-related-en/0446 Research Topics on Large Numbers for Theory of Large Numbers.pdf>) |
| 0447 | [大数相关问题补充-2](googology-related-zh/大数相关问题补充-2.pdf) | [Further Problems Related to Large Number Theory](<googology-related-en/0447 Further Problems Related to Large Number Theory.pdf>) |
| 0448 | [大数花园数的问题与修复](googology-related-zh/大数花园数的问题与修复.pdf) | [Failure of the Large Number Garden Number Definition and a Canonical Repair](<googology-related-en/0448 Failure of the Large Number Garden Number Definition and a Canonical Repair.pdf>) |
| 0500 | [布劳威尔树判等问题](googology-related-zh/布劳威尔树判等问题.pdf) | [The Equality Decision Problem for Brouwer Trees](<googology-related-en/0500 The Equality Decision Problem for Brouwer Trees.pdf>) |
| 0505 | [常微分方程读数问题](googology-related-zh/常微分方程读数问题.pdf) | [Reading Integer Sequences from Ordinary Differential Equations](<googology-related-en/0505 Reading Integer Sequences from Ordinary Differential Equations.pdf>) |
| 0509 | [幂塔有理双极限问题](googology-related-zh/幂塔有理双极限问题.pdf) | [Two Rational Limits of Power Tower Truncations](<googology-related-en/0509 Two Rational Limits of Power Tower Truncations.pdf>) |
| 0512 | [幂的首尾数位问题](googology-related-zh/幂的首尾数位问题.pdf) | [Leading and Trailing Digits of Powers](<googology-related-en/0512 Leading and Trailing Digits of Powers.pdf>) |
| 0513 | [幂集序数图灵机](googology-related-zh/幂集序数图灵机.pdf) | [The Computational Strength of Power Ordinal Turing Machines](<googology-related-en/0513 The Computational Strength of Power Ordinal Turing Machines.pdf>) |
| 0514 | [幂集序数图灵机的推广](googology-related-zh/幂集序数图灵机的推广.pdf) | [The Truth-Oracle Hierarchy of Power Ordinal Turing Machines](<googology-related-en/0514 The Truth-Oracle Hierarchy of Power Ordinal Turing Machines.pdf>) |
| 0520 | [并交图类的禁图问题](googology-related-zh/并交图类的禁图问题.pdf) | [Excluded Minors for Unions and Intersections of Graph Classes](<googology-related-en/0520 Excluded Minors for Unions and Intersections of Graph Classes.pdf>) |
| 0521 | [广义整数素元问题](googology-related-zh/广义整数素元问题.pdf) | [A Prime Element among the Omnific Integers](<googology-related-en/0521 A Prime Element among the Omnific Integers.pdf>) |
| 0523 | [序数图灵机](googology-related-zh/序数图灵机.pdf) | [The Computational Strength of Ordinal Turing Machines](<googology-related-en/0523 The Computational Strength of Ordinal Turing Machines.pdf>) |
| 0527 | [序数超迭代问题](googology-related-zh/序数超迭代问题.pdf) | [Ordinal Hyperiteration](<googology-related-en/0527 Ordinal Hyperiteration.pdf>) |
| 0577 | [拉弗交叉计分问题](googology-related-zh/拉弗交叉计分问题.pdf) | [The Laver Crossing Scoring Problem](<googology-related-en/0577 The Laver Crossing Scoring Problem.pdf>) |
| 0578 | [拉弗辫子着色问题](googology-related-zh/拉弗辫子着色问题.pdf) | [The Laver Braid Coloring Problem](<googology-related-en/0578 The Laver Braid Coloring Problem.pdf>) |
| 0616 | [整函数平移普适问题](googology-related-zh/整函数平移普适问题.pdf) | [The Universal Translation Problem for Entire Functions](<googology-related-en/0616 The Universal Translation Problem for Entire Functions.pdf>) |
| 0703 | [有理底数超越性问题](googology-related-zh/有理底数超越性问题.pdf) | [The Rational-Base Transcendence Problem](<googology-related-en/0703 The Rational-Base Transcendence Problem.pdf>) |
| 0761 | [梅森素数振荡器](googology-related-zh/梅森素数振荡器.pdf) | [Constructing a Period-2^136279841-1 Oscillator in Conway's Game of Life](<googology-related-en/0761 Constructing a Period- 2 136279841 -1 Oscillator in Conway s Game of Life.pdf>) |
| 0777 | [正实数变量的线性数阵](googology-related-zh/正实数变量的线性数阵.pdf) | [A Jointly Continuous Real Extension of Linear Arrays](<googology-related-en/0777 A Jointly Continuous Real Extension of Linear Arrays.pdf>) |
| 0778 | [正实数阶超运算的解析延拓](googology-related-zh/正实数阶超运算的解析延拓.pdf) | [Construction and Regularity of Hyperoperations of Positive Real Order](<googology-related-en/0778 Construction and Regularity of Hyperoperations of Positive Real Order.pdf>) |
| 0820 | [生命游戏计算BMS](googology-related-zh/生命游戏计算BMS.pdf) | [Computing the Bashicu Matrix System in Conway's Game of Life](<googology-related-en/0820 Computing the Bashicu Matrix System in Conway s Game of Life.pdf>) |
| 0821 | [生命游戏计算BTBMS](googology-related-zh/生命游戏计算BTBMS.pdf) | [Computing BTBMS in Conway's Game of Life](<googology-related-en/0821 Computing BTBMS in Conway s Game of Life.pdf>) |
| 0822 | [生命游戏计算iblp](googology-related-zh/生命游戏计算iblp.pdf) | [Computing iBLP in Conway's Game of Life](<googology-related-en/0822 Computing iBLP in Conway s Game of Life.pdf>) |
| 0823 | [生命游戏计算Laver Table Yarn](<googology-related-zh/生命游戏计算Laver Table Yarn.pdf>) | [Implementing a Laver Table Yarn Fast-Growing Function in Conway's Game of Life](<googology-related-en/0823 Implementing a Laver Table Yarn Fast-Growing Function in Conway s Game of Life.pdf>) |
| 0824 | [生命游戏计算Laver Table](<googology-related-zh/生命游戏计算Laver Table.pdf>) | [Computing the Pseudoinverse q(n) of the Laver Table Period Function](<googology-related-en/0824 Computing the Pseudoinverse q n of the Laver Table Period Function.pdf>) |
| 0825 | [生命游戏计算PrSS](googology-related-zh/生命游戏计算PrSS.pdf) | [Primitive Sequence Computation in Conway's Game of Life](<googology-related-en/0825 Primitive Sequence Computation in Conway s Game of Life.pdf>) |
| 0826 | [生命游戏计算Y序列](googology-related-zh/生命游戏计算Y序列.pdf) | [Computing 1-Y Sequences in Conway's Game of Life](<googology-related-en/0826 Computing 1-Y Sequences in Conway s Game of Life.pdf>) |
| 0827 | [生命游戏计算ω-Y序列](googology-related-zh/生命游戏计算ω-Y序列.pdf) | [Computing the ω-Y Sequence in Conway's Game of Life](<googology-related-en/0827 Computing the omega -Y Sequence in Conway s Game of Life.pdf>) |
| 0864 | [砖集周期性问题](googology-related-zh/砖集周期性问题.pdf) | [The Periodicity Problem for Tile Sets](<googology-related-en/0864 The Periodicity Problem for Tile Sets.pdf>) |
| 0904 | [素数数位奇偶问题](googology-related-zh/素数数位奇偶问题.pdf) | [Parity of Prime Digit Sums](<googology-related-en/0904 Parity of Prime Digit Sums.pdf>) |
| 0940 | [自然乘方障碍问题](googology-related-zh/自然乘方障碍问题.pdf) | [The Obstruction to Natural Exponentiation](<googology-related-en/0940 The Obstruction to Natural Exponentiation.pdf>) |
| 0995 | [超现实数出生截断问题](googology-related-zh/超现实数出生截断问题.pdf) | [The Birthday Cutoff Problem for Surreal Numbers](<googology-related-en/0995 The Birthday Cutoff Problem for Surreal Numbers.pdf>) |
| 0996 | [超现实数求导问题](googology-related-zh/超现实数求导问题.pdf) | [Differentiation of Surreal Numbers](<googology-related-en/0996 Differentiation of Surreal Numbers.pdf>) |
| 0998 | [超现实级数复合问题](googology-related-zh/超现实级数复合问题.pdf) | [The Composition Problem for Surreal Series](<googology-related-en/0998 The Composition Problem for Surreal Series.pdf>) |
| 1004 | [超限格子硬币问题](googology-related-zh/超限格子硬币问题.pdf) | [The Transfinite Coin-Sliding Game](<googology-related-en/1004 The Transfinite Coin-Sliding Game.pdf>) |
| 1038 | [逐点可定义模型问题](googology-related-zh/逐点可定义模型问题.pdf) | [The Problem of Pointwise Definable Models](<googology-related-en/1038 The Problem of Pointwise Definable Models.pdf>) |
| 1048 | [通用有限集合问题](googology-related-zh/通用有限集合问题.pdf) | [The Universal Finite Set Problem](<googology-related-en/1048 The Universal Finite Set Problem.pdf>) |
| 1053 | [遗失旋律定理问题](googology-related-zh/遗失旋律定理问题.pdf) | [The Lost Melody Theorem Problem](<googology-related-en/1053 The Lost Melody Theorem Problem.pdf>) |
| 1067 | [阿贝尔函数唯一性问题](googology-related-zh/阿贝尔函数唯一性问题.pdf) | [The Uniqueness Problem for Abel Functions](<googology-related-en/1067 The Uniqueness Problem for Abel Functions.pdf>) |
| 1076 | [随机幂塔收敛问题](googology-related-zh/随机幂塔收敛问题.pdf) | [Convergence of Random Power Towers](<googology-related-en/1076 1 The order of assembly of the random power tower.pdf>) |
| 1184 | [相邻光滑阶分离](googology-related-zh/相邻光滑阶分离.pdf) | [Separation of Adjacent Smoothness Orders for Self-Maps of the Real Line](<googology-related-en/Separation of Adjacent Smoothness Orders for Self-Maps of the Real Line.pdf>) |
| 1187 | [ESCG函数的良定义性](googology-related-zh/ESCG函数的良定义性.pdf) | [The Well-Definedness of the ESCG Function](<googology-related-en/The Well-Definedness of the ESCG Function.pdf>) |
| 1188 | [VSCG函数的良定义性](googology-related-zh/VSCG函数的良定义性.pdf) | [The Well-Definedness of the VSCG Function](<googology-related-en/The Well-Definedness of the VSCG Function.pdf>) |

</details>
