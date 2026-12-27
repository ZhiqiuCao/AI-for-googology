# AI for Googology · 大数数学

**简体中文** · [English](./README.md)

本仓库收录 **1,204 篇** AI 生成的大数数学研究稿，每篇有中文和英文两版，共 **2,408 份 PDF**。中英文按同一主题归档。

## 按主题浏览

| 主题 | 论文对数 | 中文目录 | 英文目录 |
| --- | ---: | --- | --- |
| 增长率与计算复杂度 | 912 | [growth-rate-zh](./growth-rate-zh/) | [growth-rate-en](./growth-rate-en/) |
| 记号良序性 | 66 | [well-orderness-zh](./well-orderness-zh/) | [well-orderness-en](./well-orderness-en/) |
| 大数相关研究 | 226 | [googology-related-zh](./googology-related-zh/) | [googology-related-en](./googology-related-en/) |

[程序与形式化材料](./program/) 收录展开器、互译工具、Lean 4 和 Agda 文件等。[其他读物](./others/) 收录《大数入门》等中文资料。

## 从哪里读起

- **比较函数增长速度**　从[增长率的定义](./growth-rate-zh/FGH增长率严格定义.pdf)出发，阅读[TREE 与 tree 的增长率](./growth-rate-zh/TREE和tree序列的增长率.pdf)，再看[指数塔级及以上的计算复杂度问题](./growth-rate-zh/指数塔级及以上计算复杂度的数学问题.pdf)。
- **判断展开是否终止**　对照[BMS 的良序证明](./well-orderness-zh/用PoR方法证明BMS良序.pdf)与[ωMN 的无穷降链](./well-orderness-zh/ωMN的无穷降链.pdf)。[Sω²DBMS 的不总性反例](./well-orderness-zh/Sω平方DBMS原码不总性的九列反例.pdf)和[成功展开的良基性](./well-orderness-zh/Sω平方DBMS原码所有成功轨迹的良基性.pdf)说明了为什么需要分别考察每一步能否执行、连续执行能否无限持续。
- **研究记号之间的关系**　可从[EBO 以下十一种记号的互译](./googology-related-zh/EBO以下十一种序数记号的互译.pdf)读到[IHSS 与三行 BMS 的序型比较](./googology-related-zh/IHSS与三行BMS的序型等式.pdf)，再查阅[KPM 在 BMS 中的表达](./googology-related-zh/KPM的证明论序数在BMS中的表达.pdf)。

每篇论文按主要结论归入一个主题。着重计算极值、步数和复杂度界的论文归入增长率类。记号的良序证明、无穷降链和展开规则的反例归入良序性类。以标准化、互译或证明论序数比较为主的论文归入大数相关研究。

> 这些文稿由 AI 生成，部分仍在研究中。引用具体结论前，请核对论文采用的定义、假设、证明和原始文献。

## 中英文论文对照表

展开下方主题即可打开同一篇论文的两种版本。编号 0001–1111 沿用英文文件名前缀，1112–1204 仅作索引编号。部分题名按正文补全，PDF 文件名保持原样。

### 增长率与计算复杂度

<details>
<summary>增长层级与比较方法（23 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0005 | [78个指数塔增长率的数学问题](./growth-rate-zh/78个指数塔增长率的数学问题.pdf) | [Which Mathematical Problems Require Exponential Towers of Arbitrary Height?](./growth-rate-en/0005%20Which%20Mathematical%20Problems%20Require%20Exponential%20Towers%20of%20Arbitrary%20Height.pdf) |
| 0021 | [BMS有限追平点的取值](./growth-rate-zh/BMS有限追平点的取值.pdf) | [Finite Catch-Up Points for BM4 Fundamental Sequences](./growth-rate-en/0021%20Finite%20Catch-Up%20Points%20for%20BM4%20Fundamental%20Sequences.pdf) |
| 0023 | [BMS追平函数的非递归取值](./growth-rate-zh/BMS追平函数的非递归取值.pdf) | [Ω-Diagonalization of the BM4 Catching Function](./growth-rate-en/0023%20-Diagonalization%20of%20the%20BM4%20Catching%20Function.pdf) |
| 0041 | [FGH增长率严格定义](./growth-rate-zh/FGH增长率严格定义.pdf) | [Exact Levels and Least Upper-Bound Levels in the Fast-Growing Hierarchy](./growth-rate-en/0041%20Exact%20Levels%20and%20Least%20Upper-Bound%20Levels%20in%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0073 | [omega至ε0增长率的数学问题](./growth-rate-zh/omega至ε0增长率的数学问题.pdf) | [Mathematical Problems with Growth Rates between ω and ε₀](./growth-rate-en/0073%20Mathematical%20Problems%20with%20Growth%20Rates%20between%20omega%20and%20varepsilon%200.pdf) |
| 0119 | [ε0增长率的数学问题](./growth-rate-zh/ε0增长率的数学问题.pdf) | [Mathematical Problems at the ε₀ Level](./growth-rate-en/0119%20Mathematical%20Problems%20at%20the%20varepsilon%200%20Level.pdf) |
| 0159 | [不同的大数增长层次](./growth-rate-zh/不同的大数增长层次.pdf) | [Large-Number Growth Hierarchies Beyond FGH, MGH, HH, and SGH](./growth-rate-en/0159%20Large-Number%20Growth%20Hierarchies%20Beyond%20FGH%20MGH%20HH%20and%20SGH.pdf) |
| 0199 | [从ε0到EBO增长率数学的问题](./growth-rate-zh/从ε0到EBO增长率数学的问题.pdf) | [Fast-Growing Problems from ε₀ to EBO](./growth-rate-en/0199%20Fast-Growing%20Problems%20from%20varepsilon%200%20to%20EBO.pdf) |
| 0258 | [几种超慢增长层次](./growth-rate-zh/几种超慢增长层次.pdf) | [Catch-Up Ordinals for Super-Slow and Fast-Growing Hierarchies](./growth-rate-en/0258%20Catch-Up%20Ordinals%20for%20Super-Slow%20and%20Fast-Growing%20Hierarchies.pdf) |
| 0288 | [初等函数增长率可以超过任意函数](./growth-rate-zh/初等函数增长率可以超过任意函数.pdf) | [Growth Bounds for Elementary Functions and the Fast-Growing Hierarchy](./growth-rate-en/0288%20Growth%20Bounds%20for%20Elementary%20Functions%20and%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0363 | [可调增长率的数学问题](./growth-rate-zh/可调增长率的数学问题.pdf) | [Mathematical Problems with Tunable Growth Rates](./growth-rate-en/0363%20Mathematical%20Problems%20with%20Tunable%20Growth%20Rates.pdf) |
| 0420 | [基本列层级互比问题](./growth-rate-zh/基本列层级互比问题.pdf) | [Comparing Hierarchies with Different Fundamental Sequences](./growth-rate-en/0420%20Comparing%20Hierarchies%20with%20Different%20Fundamental%20Sequences.pdf) |
| 0423 | [增长任意快的解析函数](./growth-rate-zh/增长任意快的解析函数.pdf) | [Computable Entire Functions Dominating a Given Fast-Growing Function](./growth-rate-en/0423%20Computable%20Entire%20Functions%20Dominating%20a%20Given%20Fast-Growing%20Function.pdf) |
| 0470 | [实数阶FGH](./growth-rate-zh/实数阶FGH.pdf) | [Real-Order Interpolation of the Fast-Growing Hierarchy](./growth-rate-en/0470%20Real-Order%20Interpolation%20of%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0583 | [指数塔与ε0之间的60个数学问题](./growth-rate-zh/指数塔与ε0之间的60个数学问题.pdf) | [60 Mathematical Problems Between Power Towers and ε₀](./growth-rate-en/0583%2060%20Mathematical%20Problems%20Between%20Power%20Towers%20and%20varepsilon%200.pdf) |
| 0993 | [超慢增长层次的追平](./growth-rate-zh/超慢增长层次的追平.pdf) | [The Super-Slow-Growing Hierarchy and Its Comparison with the Fast-Growing Hierarchy](./growth-rate-en/0993%20The%20Super-Slow-Growing%20Hierarchy%20and%20Its%20Comparison%20with%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0997 | [超现实数阶FGH的定义](./growth-rate-zh/超现实数阶FGH的定义.pdf) | [Strong Surreal Fast-Growing Hierarchies](./growth-rate-en/0997%20Strong%20Surreal%20Fast-Growing%20Hierarchies.pdf) |
| 1000 | [超过所有递归函数的32个数学问题](./growth-rate-zh/超过所有递归函数的32个数学问题.pdf) | [Mathematical Problems That Outgrow Every Recursive Function](./growth-rate-en/1000%20Mathematical%20Problems%20That%20Outgrow%20Every%20Recursive%20Function.pdf) |
| 1001 | [超限BMS追平点的取值](./growth-rate-zh/超限BMS追平点的取值.pdf) | [Transfinite Catch-Up Points under BM4 Fundamental Sequences](./growth-rate-en/1001%20Transfinite%20Catch-Up%20Points%20under%20BM4%20Fundamental%20Sequences.pdf) |
| 1033 | [追平坍缩函数](./growth-rate-zh/追平坍缩函数.pdf) | [Catching Functions and Ordinal Collapsing](./growth-rate-en/1033%20Catching%20Functions%20and%20Ordinal%20Collapsing.pdf) |
| 1041 | [递归序数上的任意慢增长层次](./growth-rate-zh/递归序数上的任意慢增长层次.pdf) | [Arbitrarily Slow Growth Hierarchies on the Recursive Ordinals](./growth-rate-en/1041%20Arbitrarily%20Slow%20Growth%20Hierarchies%20on%20the%20Recursive%20Ordinals.pdf) |
| 1042 | [递归序数增长层次的两种任意加速](./growth-rate-zh/递归序数增长层次的两种任意加速.pdf) | [Two Ways to Arbitrarily Accelerate Recursive Ordinal Growth Hierarchies](./growth-rate-en/1042%20Two%20Ways%20to%20Arbitrarily%20Accelerate%20Recursive%20Ordinal%20Growth%20Hierarchies.pdf) |
| 1097 | [高于EBO增长率的数学问题](./growth-rate-zh/高于EBO增长率的数学问题.pdf) | [Mathematical Problems with Growth Rates Beyond EBO](./growth-rate-en/1097%20Mathematical%20Problems%20with%20Growth%20Rates%20Beyond%20EBO.pdf) |

</details>

<details>
<summary>Busy Beaver、极大输出与游戏中的下界（53 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0010 | [BBCT-tag函数的下界](./growth-rate-zh/BBCT-tag函数的下界.pdf) | [The Busy Beaver Function for Cyclic Tag Systems](./growth-rate-en/0010%20The%20Busy%20Beaver%20Function%20for%20Cyclic%20Tag%20Systems.pdf) |
| 0011 | [BBdio函数的下界](./growth-rate-zh/BBdio函数的下界.pdf) | [The Busy Beaver Function for Diophantine Equations](./growth-rate-en/0011%20The%20Busy%20Beaver%20Function%20for%20Diophantine%20Equations.pdf) |
| 0012 | [BBLambda的下界更新](./growth-rate-zh/BBLambda的下界更新.pdf) | [The Busy Beaver Function of Binary Lambda Calculus](./growth-rate-en/0012%20The%20Busy%20Beaver%20Function%20of%20Binary%20Lambda%20Calculus.pdf) |
| 0013 | [BBrev函数的下界](./growth-rate-zh/BBrev函数的下界.pdf) | [The Busy Beaver Function for Reversible Turing Machines](./growth-rate-en/0013%20The%20Busy%20Beaver%20Function%20for%20Reversible%20Turing%20Machines.pdf) |
| 0014 | [BB_Collatz函数的下界](./growth-rate-zh/BB_Collatz函数的下界.pdf) | [A Busy Beaver Function for Generalized Collatz Systems](./growth-rate-en/0014%20A%20Busy%20Beaver%20Function%20for%20Generalized%20Collatz%20Systems.pdf) |
| 0015 | [BB_WT函数的下界](./growth-rate-zh/BB_WT函数的下界.pdf) | [The Busy Beaver Function for Wang Tiles](./growth-rate-en/0015%20The%20Busy%20Beaver%20Function%20for%20Wang%20Tiles.pdf) |
| 0016 | [BCKW函数的下界](./growth-rate-zh/BCKW函数的下界.pdf) | [The Busy Beaver Function for BCKW Combinatory Logic](./growth-rate-en/0016%20The%20Busy%20Beaver%20Function%20for%20BCKW%20Combinatory%20Logic.pdf) |
| 0026 | [Boolfuck函数的下界](./growth-rate-zh/Boolfuck函数的下界.pdf) | [The Boolfuck Busy Beaver Function](./growth-rate-en/0026%20The%20Boolfuck%20Busy%20Beaver%20Function.pdf) |
| 0028 | [Brainfuck函数的下界](./growth-rate-zh/Brainfuck函数的下界.pdf) | [The Busy Beaver Function for Brainfuck](./growth-rate-en/0028%20The%20Busy%20Beaver%20Function%20for%20Brainfuck.pdf) |
| 0031 | [busy beaver型函数的数学问题](./growth-rate-zh/busy%20beaver型函数的数学问题.pdf) | [A Research Catalogue of Busy Beaver–Type Functions and Their Lower Bounds](./growth-rate-en/0031%20A%20Research%20Catalogue%20of%20Busy%20Beaver%20Type%20Functions%20and%20Their%20Lower%20Bounds.pdf) |
| 0032 | [BusyAgent函数的下界](./growth-rate-zh/BusyAgent函数的下界.pdf) | [The Busy Agent Function on a Line](./growth-rate-en/0032%20The%20Busy%20Agent%20Function%20on%20a%20Line.pdf) |
| 0033 | [BusyBeaver相邻项的增长问题](./growth-rate-zh/BusyBeaver相邻项的增长问题.pdf) | [Growth Between Consecutive Busy Beaver Values](./growth-rate-en/0033%20Growth%20Between%20Consecutive%20Busy%20Beaver%20Values.pdf) |
| 0035 | [CounterScript函数的下界](./growth-rate-zh/CounterScript函数的下界.pdf) | [The Busy Beaver Function for CounterScript](./growth-rate-en/0035%20The%20Busy%20Beaver%20Function%20for%20CounterScript.pdf) |
| 0036 | [CyclicTree函数的下界](./growth-rate-zh/CyclicTree函数的下界.pdf) | [The Busy Beaver Function for Cyclic Tree Rewriting](./growth-rate-en/0036%20The%20Busy%20Beaver%20Function%20for%20Cyclic%20Tree%20Rewriting.pdf) |
| 0038 | [Doodle函数的下界](./growth-rate-zh/Doodle函数的下界.pdf) | [Finite-Program Lower Bounds for the Doodle Function](./growth-rate-en/0038%20Finite-Program%20Lower%20Bounds%20for%20the%20Doodle%20Function.pdf) |
| 0043 | [FRACTRAN函数的下界](./growth-rate-zh/FRACTRAN函数的下界.pdf) | [The Busy Beaver Functions of FRACTRAN](./growth-rate-en/0043%20The%20Busy%20Beaver%20Functions%20of%20FRACTRAN.pdf) |
| 0050 | [Iota函数的下界](./growth-rate-zh/Iota函数的下界.pdf) | [The Busy Beaver Function for the Iota Calculus](./growth-rate-en/0050%20The%20Busy%20Beaver%20Function%20for%20the%20Iota%20Calculus.pdf) |
| 0051 | [JavaScript大数高尔夫-主表](./growth-rate-zh/JavaScript大数高尔夫-主表.pdf) | [JavaScript Large-Number Golf — An Abridged Master Table by Character Count](./growth-rate-en/0051%20JavaScript%20Large-Number%20Golf%20An%20Abridged%20Master%20Table%20by%20Character%20Count.pdf) |
| 0052 | [JavaScript大数高尔夫-完整论文](./growth-rate-zh/JavaScript大数高尔夫-完整论文.pdf) | [JavaScript Large-Number Golf](./growth-rate-en/0052%20JavaScript%20Large-Number%20Golf.pdf) |
| 0053 | [Jot函数的下界](./growth-rate-zh/Jot函数的下界.pdf) | [The Busy Beaver Function for Jot](./growth-rate-en/0053%20The%20Busy%20Beaver%20Function%20for%20Jot.pdf) |
| 0058 | [loader函数扩展](./growth-rate-zh/loader函数扩展.pdf) | [Type-Theoretic Generalizations of Loader's Function](./growth-rate-en/0058%20Type-Theoretic%20Generalizations%20of%20Loader%20s%20Function.pdf) |
| 0059 | [Loader函数的上下界与增长率](./growth-rate-zh/Loader函数的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds and Proof-Theoretic Growth of Loader's Function](./growth-rate-en/0059%20Exact%20Values%20Asymptotic%20Bounds%20and%20Proof-Theoretic%20Growth%20of%20Loader%20s%20Function.pdf) |
| 0066 | [MBB函数的下界](./growth-rate-zh/MBB函数的下界.pdf) | [The Busy Beaver Function for Register Machines](./growth-rate-en/0066%20The%20Busy%20Beaver%20Function%20for%20Register%20Machines.pdf) |
| 0067 | [MetaRocq 中的 Loader 函数](./growth-rate-zh/MetaRocq%20中的%20Loader%20函数.pdf) | [The Loader Function in MetaRocq](./growth-rate-en/0067%20The%20Loader%20Function%20in%20MetaRocq.pdf) |
| 0070 | [MSigma函数的下界](./growth-rate-zh/MSigma函数的下界.pdf) | [The Register-Machine MΣ Function](./growth-rate-en/0070%20The%20Register-Machine%20M%20Sigma%20Function.pdf) |
| 0079 | [peBBle函数的下界](./growth-rate-zh/peBBle函数的下界.pdf) | [The Busy Beaver Function of Pebble Automata](./growth-rate-en/0079%20The%20Busy%20Beaver%20Function%20of%20Pebble%20Automata.pdf) |
| 0080 | [PostTag函数的下界](./growth-rate-zh/PostTag函数的下界.pdf) | [The Busy Beaver Function for Post Tag Systems](./growth-rate-en/0080%20The%20Busy%20Beaver%20Function%20for%20Post%20Tag%20Systems.pdf) |
| 0083 | [Rayo函数的显式下界](./growth-rate-zh/Rayo函数的显式下界.pdf) | [Explicit Lower Bounds for the Rayo Function](./growth-rate-en/0083%20Explicit%20Lower%20Bounds%20for%20the%20Rayo%20Function.pdf) |
| 0090 | [SEEQ与MEEQ函数的下界](./growth-rate-zh/SEEQ与MEEQ函数的下界.pdf) | [The SEEQ and MEEQ Functions](./growth-rate-en/0090%20The%20SEEQ%20and%20MEEQ%20Functions.pdf) |
| 0094 | [SK函数的下界](./growth-rate-zh/SK函数的下界.pdf) | [The Busy Beaver Function of Pure SK Calculus](./growth-rate-en/0094%20The%20Busy%20Beaver%20Function%20of%20Pure%20SK%20Calculus.pdf) |
| 0107 | [TT2D函数的下界](./growth-rate-zh/TT2D函数的下界.pdf) | [The Busy Beaver Function for Two-Dimensional Turmites](./growth-rate-en/0107%20The%20Busy%20Beaver%20Function%20for%20Two-Dimensional%20Turmites.pdf) |
| 0108 | [TT函数的下界](./growth-rate-zh/TT函数的下界.pdf) | [The Busy Beaver Function for Relative-Direction Turing Machines](./growth-rate-en/0108%20The%20Busy%20Beaver%20Function%20for%20Relative-Direction%20Turing%20Machines.pdf) |
| 0109 | [Unlambda函数的下界](./growth-rate-zh/Unlambda函数的下界.pdf) | [The Busy Beaver Functions of Unlambda](./growth-rate-en/0109%20The%20Busy%20Beaver%20Functions%20of%20Unlambda.pdf) |
| 0115 | [Xi函数的上下界与增长率](./growth-rate-zh/Xi函数的上下界与增长率.pdf) | [Lower Bounds and Asymptotic Growth of the Xi Function](./growth-rate-en/0115%20Lower%20Bounds%20and%20Asymptotic%20Growth%20of%20the%20Xi%20Function.pdf) |
| 0116 | [Xi函数的扩展](./growth-rate-zh/Xi函数的扩展.pdf) | [Two Extensions of the Ξ Function](./growth-rate-en/0116%20Two%20Extensions%20of%20the%20Xi%20Function.pdf) |
| 0137 | [万智牌首回合伤害](./growth-rate-zh/万智牌首回合伤害.pdf) | [A Busy Beaver Lower Bound on First-Turn Damage in Magic — The Gathering](./growth-rate-en/0137%20A%20Busy%20Beaver%20Lower%20Bound%20on%20First-Turn%20Damage%20in%20Magic%20The%20Gathering.pdf) |
| 0160 | [丢番图字符预算札记](./growth-rate-zh/丢番图字符预算札记.pdf) | [Notes on Diophantine Character Budgets](./growth-rate-en/0160%20Notes%20on%20Diophantine%20Character%20Budgets.pdf) |
| 0208 | [任意有限阶的 Rayo 函数](./growth-rate-zh/任意有限阶的%20Rayo%20函数.pdf) | [Rayo Functions of Arbitrary Finite Order](./growth-rate-en/0208%20Rayo%20Functions%20of%20Arbitrary%20Finite%20Order.pdf) |
| 0210 | [任意超限阶的 Rayo 函数](./growth-rate-zh/任意超限阶的%20Rayo%20函数.pdf) | [Rayo Functions of Arbitrary Ordinal Order](./growth-rate-en/0210%20Rayo%20Functions%20of%20Arbitrary%20Ordinal%20Order.pdf) |
| 0248 | [几何冲刺是图灵完备的](./growth-rate-zh/几何冲刺是图灵完备的.pdf) | [Turing Machines in Geometry Dash](./growth-rate-en/0248%20Turing%20Machines%20in%20Geometry%20Dash.pdf) |
| 0249 | [几何冲刺计算BMS](./growth-rate-zh/几何冲刺计算BMS.pdf) | [The Bashicu Matrix System in Geometry Dash](./growth-rate-en/0249%20The%20Bashicu%20Matrix%20System%20in%20Geometry%20Dash.pdf) |
| 0250 | [几何冲刺计算BTBMS](./growth-rate-zh/几何冲刺计算BTBMS.pdf) | [BTBMS in Geometry Dash](./growth-rate-en/0250%20BTBMS%20in%20Geometry%20Dash.pdf) |
| 0251 | [几何冲刺计算iblp](./growth-rate-zh/几何冲刺计算iblp.pdf) | [iBLP in Geometry Dash](./growth-rate-en/0251%20iBLP%20in%20Geometry%20Dash.pdf) |
| 0252 | [几何冲刺计算Laver Table Yarn](./growth-rate-zh/几何冲刺计算Laver%20Table%20Yarn.pdf) | [Laver Table Yarn in Geometry Dash](./growth-rate-en/0252%20Laver%20Table%20Yarn%20in%20Geometry%20Dash.pdf) |
| 0253 | [几何冲刺计算Laver Table](./growth-rate-zh/几何冲刺计算Laver%20Table.pdf) | [Computing q(n) in Geometry Dash](./growth-rate-en/0253%20Computing%20q%20n%20in%20Geometry%20Dash.pdf) |
| 0254 | [几何冲刺计算PrSS](./growth-rate-zh/几何冲刺计算PrSS.pdf) | [The Primitive Sequence System (PrSS) in Geometry Dash](./growth-rate-en/0254%20The%20Primitive%20Sequence%20System%20PrSS%20in%20Geometry%20Dash.pdf) |
| 0255 | [几何冲刺计算Y序列](./growth-rate-zh/几何冲刺计算Y序列.pdf) | [1-Y in Geometry Dash](./growth-rate-en/0255%201%20-Y%20in%20Geometry%20Dash.pdf) |
| 0256 | [几何冲刺计算ω-Y序列](./growth-rate-zh/几何冲刺计算ω-Y序列.pdf) | [Implementing ω-Y Sequences in Geometry Dash](./growth-rate-en/0256%20Implementing%20omega%20-Y%20Sequences%20in%20Geometry%20Dash.pdf) |
| 0569 | [扩展组合子集合函数的下界](./growth-rate-zh/扩展组合子集合函数的下界.pdf) | [The Busy Beaver Function for an Extended Combinator Basis](./growth-rate-en/0569%20The%20Busy%20Beaver%20Function%20for%20an%20Extended%20Combinator%20Basis.pdf) |
| 0571 | [扩张集合论语言的 Rayo 函数](./growth-rate-zh/扩张集合论语言的%20Rayo%20函数.pdf) | [Rayo Functions for Expanded Set-Theoretic Languages and Hierarchies of Truth](./growth-rate-en/0571%20Rayo%20Functions%20for%20Expanded%20Set-Theoretic%20Languages%20and%20Hierarchies%20of%20Truth.pdf) |
| 0814 | [理想Python高尔夫的下界](./growth-rate-zh/理想Python高尔夫的下界.pdf) | [The Busy Beaver Function of Ideal Python](./growth-rate-en/0814%20The%20Busy%20Beaver%20Function%20of%20Ideal%20Python.pdf) |
| 0818 | [生命游戏最大有限终局人口的下界更新](./growth-rate-zh/生命游戏最大有限终局人口的下界更新.pdf) | [Updated Lower Bounds for the Maximum Finite Final Population in Conway's Game of Life](./growth-rate-en/0818%20Updated%20Lower%20Bounds%20for%20the%20Maximum%20Finite%20Final%20Population%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0819 | [生命游戏的长寿图案](./growth-rate-zh/生命游戏的长寿图案.pdf) | [Area-Constrained Engineered Long-Lived Patterns in Conway's Game of Life](./growth-rate-en/0819%20Area-Constrained%20Engineered%20Long-Lived%20Patterns%20in%20Conway%20s%20Game%20of%20Life.pdf) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0001–0234（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0001 | [(2,2)稠密的上下界和增长率](./growth-rate-zh/%282,2%29稠密的上下界和增长率.pdf) | [Small Values and Explicit Bounds for the (2,2)-Density Function D22(n,a)](./growth-rate-en/0001%20Small%20Values%20and%20Explicit%20Bounds%20for%20the%202%202%20-Density%20Function%20D22%20n%20a.pdf) |
| 0008 | [Arai omega1 Hydra的上下界与增长率](./growth-rate-zh/Arai%20omega1%20Hydra的上下界与增长率.pdf) | [Arai’s ω₁ Hydra — Exact Lifetimes, Asymptotic Bounds, and the Fast-Growing Hierarchy](./growth-rate-en/0008%20Arai%20s%20omega%201%20Hydra%20Exact%20Lifetimes%20Asymptotic%20Bounds%20and%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0018 | [Betti函数的上下界与增长率](./growth-rate-zh/Betti函数的上下界与增长率.pdf) | [Extremal Betti Numbers of Finitely Presented Groups](./growth-rate-en/0018%20Extremal%20Betti%20Numbers%20of%20Finitely%20Presented%20Groups.pdf) |
| 0025 | [Bolzano–Weierstrass 函数的上下界与增长率](./growth-rate-zh/Bolzano–Weierstrass%20函数的上下界与增长率.pdf) | [Quantitative Bounds for the Bolzano–Weierstrass Large-Number Function](./growth-rate-en/0025%20Quantitative%20Bounds%20for%20the%20Bolzano%20Weierstrass%20Large-Number%20Function.pdf) |
| 0030 | [Buchholz's Hydra的上下界与增长率](./growth-rate-zh/Buchholz%27s%20Hydra的上下界与增长率.pdf) | [Numerical Bounds and Fast-Growing Hierarchies for the Buchholz Hydra Function](./growth-rate-en/0030%20Numerical%20Bounds%20and%20Fast-Growing%20Hierarchies%20for%20the%20Buchholz%20Hydra%20Function.pdf) |
| 0034 | [Circle函数的上下界与增长率](./growth-rate-zh/Circle函数的上下界与增长率.pdf) | [Friedman's Circle Function — Exact Small Values, Controlled Bad Sequences of Forests, and the Fast-Growing Hierarchy](./growth-rate-en/0034%20Friedman%20s%20Circle%20Function%20Exact%20Small%20Values%20Controlled%20Bad%20Sequences%20of%20Forests%20and%20th.pdf) |
| 0039 | [Dropping Hydra的上下界与增长率](./growth-rate-zh/Dropping%20Hydra的上下界与增长率.pdf) | [Numerical Values, Asymptotic Bounds and Fast-Growing Levels of Dropping Hydra](./growth-rate-en/0039%20Numerical%20Values%20Asymptotic%20Bounds%20and%20Fast-Growing%20Levels%20of%20Dropping%20Hydra.pdf) |
| 0042 | [FGH嵌入序列的上下界与增长率](./growth-rate-zh/FGH嵌入序列的上下界与增长率.pdf) | [Extremal Values and Growth Rates for Sequences of FGH Terms under Embedding](./growth-rate-en/0042%20Extremal%20Values%20and%20Growth%20Rates%20for%20Sequences%20of%20FGH%20Terms%20under%20Embedding.pdf) |
| 0044 | [Friedman有限树函数的上下界与增长率](./growth-rate-zh/Friedman有限树函数的上下界与增长率.pdf) | [Corrections and Growth Bounds for Friedman's Finite-Tree Functions](./growth-rate-en/0044%20Corrections%20and%20Growth%20Bounds%20for%20Friedman%20s%20Finite-Tree%20Functions.pdf) |
| 0054 | [Kanamori–McAloon 函数的上下界与增长率](./growth-rate-zh/Kanamori–McAloon%20函数的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds, and Fast-Growing Levels of the Kanamori–McAloon Functions](./growth-rate-en/0054%20Exact%20Values%20Asymptotic%20Bounds%20and%20Fast-Growing%20Levels%20of%20the%20Kanamori%20McAloon%20Functions.pdf) |
| 0055 | [Ketonen-Solovay函数的上下界与增长率](./growth-rate-zh/Ketonen-Solovay函数的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Levels of Ketonen–Solovay Functions](./growth-rate-en/0055%20Asymptotic%20Bounds%20and%20Fast-Growing%20Levels%20of%20Ketonen%20Solovay%20Functions.pdf) |
| 0062 | [Mahlo Hydra的上下界与增长率](./growth-rate-zh/Mahlo%20Hydra的上下界与增长率.pdf) | [Arai's Mahlo Hydra — Exact Initial Values, Quantitative Upper Bounds, and Proof-Theoretic Growth Levels](./growth-rate-en/0062%20Arai%20s%20Mahlo%20Hydra%20Exact%20Initial%20Values%20Quantitative%20Upper%20Bounds%20and%20Proof-Theoretic%20Gr.pdf) |
| 0063 | [MAH一致性III不是快速增长函数](./growth-rate-zh/MAH一致性III不是快速增长函数.pdf) | [MAH Consistency III — A Boundary Counterexample and the Growth of Threshold Functions](./growth-rate-en/0063%20MAH%20Consistency%20III%20A%20Boundary%20Counterexample%20and%20the%20Growth%20of%20Threshold%20Functions.pdf) |
| 0064 | [MAH一致性II不是快速增长函数](./growth-rate-zh/MAH一致性II不是快速增长函数.pdf) | [Friedman's MAH Consistency II — Finite Witness Extrema and the Fast-Growing Hierarchy](./growth-rate-en/0064%20Friedman%20s%20MAH%20Consistency%20II%20Finite%20Witness%20Extrema%20and%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0065 | [MAH一致性I不是快速增长函数](./growth-rate-zh/MAH一致性I不是快速增长函数.pdf) | [Friedman's MAH Consistency I](./growth-rate-en/0065%20Friedman%20s%20MAH%20Consistency%20I.pdf) |
| 0069 | [Montalbán嵌入函数的上下界与增长率](./growth-rate-zh/Montalbán嵌入函数的上下界与增长率.pdf) | [Finite Values and the Veblen Fast-Growth Rate of the Montalbán Embedding Function](./growth-rate-en/0069%20Finite%20Values%20and%20the%20Veblen%20Fast-Growth%20Rate%20of%20the%20Montalb%20n%20Embedding%20Function.pdf) |
| 0071 | [n3 n4 的上下界](./growth-rate-zh/n3%20n4%20的上下界.pdf) | [Explicit Fast-Growing Hierarchy Bounds for Friedman's Long Finite Sequences](./growth-rate-en/0071%20Explicit%20Fast-Growing%20Hierarchy%20Bounds%20for%20Friedman%20s%20Long%20Finite%20Sequences.pdf) |
| 0077 | [Papafilippou超限worm的上下界与增长率](./growth-rate-zh/Papafilippou超限worm的上下界与增长率.pdf) | [Exact Values and Fast-Growing Levels of Papafilippou's Transfinite Worm Functions](./growth-rate-en/0077%20Exact%20Values%20and%20Fast-Growing%20Levels%20of%20Papafilippou%20s%20Transfinite%20Worm%20Functions.pdf) |
| 0078 | [Paris-Harrington函数的上下界与增长率](./growth-rate-zh/Paris-Harrington函数的上下界与增长率.pdf) | [Finite Values, Explicit Bounds, and ε₀ Growth of the Paris–Harrington Function](./growth-rate-en/0078%20Finite%20Values%20Explicit%20Bounds%20and%20varepsilon%200%20Growth%20of%20the%20Paris%20Harrington%20Function.pdf) |
| 0086 | [Regal函数的上下界与增长率](./growth-rate-zh/Regal函数的上下界与增长率.pdf) | [The Regal Large-Number Function — Exact Initial Values, Quantitative Bounds, and Classification in the Fast-Growing Hierarchy](./growth-rate-en/0086%20The%20Regal%20Large-Number%20Function%20Exact%20Initial%20Values%20Quantitative%20Bounds%20and%20Classificat.pdf) |
| 0087 | [S2定理函数的上下界与增长率](./growth-rate-zh/S2定理函数的上下界与增长率.pdf) | [An Eventual Γ₀-Level Lower Bound and an Exact Fast-Growth Classification for the S2 Function](./growth-rate-en/0087%20An%20Eventual%20Gamma%200%20-Level%20Lower%20Bound%20and%20an%20Exact%20Fast-Growth%20Classification%20for%20the%20S.pdf) |
| 0088 | [SCG(1) 与 SCG(2) 的上下界](./growth-rate-zh/SCG%281%29%20与%20SCG%282%29%20的上下界.pdf) | [Pointwise Bounds on SCG(1) and SCG(2)](./growth-rate-en/0088%20Pointwise%20Bounds%20on%20operatorname%20SCG%201%20and%20operatorname%20SCG%202.pdf) |
| 0089 | [SCG增长率大于BO](./growth-rate-zh/SCG增长率大于BO.pdf) | [Estimates of the Fast-Growing Levels of the Subcubic Graph Functions](./growth-rate-en/0089%20Estimates%20of%20the%20Fast-Growing%20Levels%20of%20the%20Subcubic%20Graph%20Functions.pdf) |
| 0091 | [sgap与wgap的上下界与增长率](./growth-rate-zh/sgap与wgap的上下界与增长率.pdf) | [Exact Small Values and Fast-Growing Bounds at ψ₀(Ω_ω) for Strong and Weak Gap Tree Functions](./growth-rate-en/0091%20Exact%20Small%20Values%20and%20Fast-Growing%20Bounds%20at%20psi%200%20Omega%20omega%20for%20Strong%20and%20Weak%20Gap%20.pdf) |
| 0095 | [SMAH一致性II不是快速增长函数](./growth-rate-zh/SMAH一致性II不是快速增长函数.pdf) | [SMAH Consistency II — Nonexistence of Kernel-Tower Thresholds and Fast-Growing Bounds for the Formal Exponential Tower](./growth-rate-en/0095%20SMAH%20Consistency%20II%20Nonexistence%20of%20Kernel-Tower%20Thresholds%20and%20Fast-Growing%20Bounds%20for%20.pdf) |
| 0096 | [SMAH一致性I不是快速增长函数](./growth-rate-zh/SMAH一致性I不是快速增长函数.pdf) | [SMAH Consistency I — Definition Audit, Counterexamples to Thresholds, and Exact Finite-Truncation Growth](./growth-rate-en/0096%20SMAH%20Consistency%20I%20Definition%20Audit%20Counterexamples%20to%20Thresholds%20and%20Exact%20Finite-Trunc.pdf) |
| 0098 | [sqar(4) 的上下界](./growth-rate-zh/sqar%284%29%20的上下界.pdf) | [Upper and Lower Bounds on the Four-Letter Subsequence Function sqar(4)](./growth-rate-en/0098%20Upper%20and%20Lower%20Bounds%20on%20the%20Four-Letter%20Subsequence%20Function%20operatorname%20sqar%204.pdf) |
| 0099 | [sqar函数的增长率](./growth-rate-zh/sqar函数的增长率.pdf) | [The sqar Function — Exact Values, a Four-Letter Lower Bound, and Hyper-Ackermannian Growth](./growth-rate-en/0099%20The%20sqar%20Function%20Exact%20Values%20a%20Four-Letter%20Lower%20Bound%20and%20Hyper-Ackermannian%20Growth.pdf) |
| 0100 | [SSCG(2) 的精确值](./growth-rate-zh/SSCG%282%29%20的精确值.pdf) | [The Exact Value of SSCG(2)](./growth-rate-en/0100%20The%20Exact%20Value%20of%20operatorname%20SSCG%202.pdf) |
| 0101 | [SSCG(3) 的上下界](./growth-rate-zh/SSCG%283%29%20的上下界.pdf) | [Fast-Growing Hierarchy Bounds for SSCG(3)](./growth-rate-en/0101%20Fast-Growing%20Hierarchy%20Bounds%20for%20SSCG%203.pdf) |
| 0102 | [Star Hydra的上下界与增长率](./growth-rate-zh/Star%20Hydra的上下界与增长率.pdf) | [Controlled Star Hydra Battles and the Fast-Growing Hierarchy at φ_ω(0)](./growth-rate-en/0102%20Controlled%20Star%20Hydra%20Battles%20and%20the%20Fast-Growing%20Hierarchy%20at%20varphi%20omega%200.pdf) |
| 0103 | [tree(3) 的精确值](./growth-rate-zh/tree%283%29%20的精确值.pdf) | [The Exact Value of the Weak Tree Function tree(3)](./growth-rate-en/0103%20The%20Exact%20Value%20of%20the%20Weak%20Tree%20Function%20mathrm%20tree%203.pdf) |
| 0104 | [TREE(3)的上下界](./growth-rate-zh/TREE%283%29的上下界.pdf) | [Two Quantitative Bounds on Bad Sequences of Three-Colored Finite Trees](./growth-rate-en/0104%20Two%20Quantitative%20Bounds%20on%20Bad%20Sequences%20of%20Three-Colored%20Finite%20Trees.pdf) |
| 0105 | [tree(4) 的上下界](./growth-rate-zh/tree%284%29%20的上下界.pdf) | [Fast-Growing-Hierarchy Bounds for the Weak Tree Function tree(4)](./growth-rate-en/0105%20Fast-Growing-Hierarchy%20Bounds%20for%20the%20Weak%20Tree%20Function%20tree%204.pdf) |
| 0106 | [TREE和tree序列的增长率](./growth-rate-zh/TREE和tree序列的增长率.pdf) | [Fast-Growing Hierarchy Levels of Two Friedman Tree Functions](./growth-rate-en/0106%20Fast-Growing%20Hierarchy%20Levels%20of%20Two%20Friedman%20Tree%20Functions.pdf) |
| 0110 | [wbtree增长率与取值](./growth-rate-zh/wbtree增长率与取值.pdf) | [The Weighted Binary Tree Function — Finiteness, Growth Rate, and Small-Parameter Bounds](./growth-rate-en/0110%20The%20Weighted%20Binary%20Tree%20Function%20Finiteness%20Growth%20Rate%20and%20Small-Parameter%20Bounds.pdf) |
| 0113 | [Weiermann-Goodstein函数的上下界与增长率](./growth-rate-zh/Weiermann-Goodstein函数的上下界与增长率.pdf) | [Exact Initial Values, Explicit Lower Bounds, and the ψ₀(Ω_ω) Growth Rate of the Weiermann–Goodstein Function](./growth-rate-en/0113%20Exact%20Initial%20Values%20Explicit%20Lower%20Bounds%20and%20the%20psi%200%20Omega%20omega%20Growth%20Rate%20of%20the%20.pdf) |
| 0124 | [”真“燃烧函数的取值](./growth-rate-zh/”真“燃烧函数的取值.pdf) | [Two-Sided Bounds at Integer Arguments for the Fusible-Number Gap Recursion](./growth-rate-en/0124%20Two-Sided%20Bounds%20at%20Integer%20Arguments%20for%20the%20Fusible-Number%20Gap%20Recursion.pdf) |
| 0125 | [一一零星函数的增长率](./growth-rate-zh/一一零星函数的增长率.pdf) | [The Growth Rate of the Rule 110 Glider Function](./growth-rate-en/0125%20The%20Growth%20Rate%20of%20the%20Rule%20110%20Glider%20Function.pdf) |
| 0127 | [一元机状态函数的增长率](./growth-rate-zh/一元机状态函数的增长率.pdf) | [Growth of the Unary Automaton State-Count Function](./growth-rate-en/0127%20Growth%20of%20the%20Unary%20Automaton%20State-Count%20Function.pdf) |
| 0128 | [一元网态函数的增长率](./growth-rate-zh/一元网态函数的增长率.pdf) | [The Growth Rate of the Unary Net State-Count Function](./growth-rate-en/0128%20The%20Growth%20Rate%20of%20the%20Unary%20Net%20State-Count%20Function.pdf) |
| 0129 | [一字自动机函数的增长率](./growth-rate-zh/一字自动机函数的增长率.pdf) | [The Growth Rate of the Unary Automaton Function](./growth-rate-en/0129%20The%20Growth%20Rate%20of%20the%20Unary%20Automaton%20Function.pdf) |
| 0130 | [一维转移系统的上下界与增长率](./growth-rate-zh/一维转移系统的上下界与增长率.pdf) | [Asymptotic Growth and Noncomputability of Stable Transition Systems in One and Higher Dimensions](./growth-rate-en/0130%20Asymptotic%20Growth%20and%20Noncomputability%20of%20Stable%20Transition%20Systems%20in%20One%20and%20Higher%20Di.pdf) |
| 0131 | [一般函数不完全性的上下界与增长率](./growth-rate-zh/一般函数不完全性的上下界与增长率.pdf) | [Ten Classes of Large-Number Functions in Friedman's General Function Incompleteness](./growth-rate-en/0131%20Ten%20Classes%20of%20Large-Number%20Functions%20in%20Friedman%20s%20General%20Function%20Incompleteness.pdf) |
| 0132 | [一般树重写函数的增长率](./growth-rate-zh/一般树重写函数的增长率.pdf) | [The Growth Rate of the General Tree Rewriting Function](./growth-rate-en/0132%20The%20Growth%20Rate%20of%20the%20General%20Tree%20Rewriting%20Function.pdf) |
| 0134 | [七类 Goodstein 函数的增长率](./growth-rate-zh/七类%20Goodstein%20函数的增长率.pdf) | [Seven Families of Goodstein Functions — Constructions, Exact Stopping Times, and the Fast-Growing Hierarchy](./growth-rate-en/0134%20Seven%20Families%20of%20Goodstein%20Functions%20Constructions%20Exact%20Stopping%20Times%20and%20the%20Fast-Gr.pdf) |
| 0135 | [七类Hydra函数的增长率](./growth-rate-zh/七类Hydra函数的增长率.pdf) | [Bounds and Growth Rates for Seven Classes of Hydra Functions](./growth-rate-en/0135%20Bounds%20and%20Growth%20Rates%20for%20Seven%20Classes%20of%20Hydra%20Functions.pdf) |
| 0138 | [三价线段函数的上下界与增长率](./growth-rate-zh/三价线段函数的上下界与增长率.pdf) | [Quantitative Analysis of Trivalent Segment and Trivalent Graph Window Functions](./growth-rate-en/0138%20Quantitative%20Analysis%20of%20Trivalent%20Segment%20and%20Trivalent%20Graph%20Window%20Functions.pdf) |
| 0139 | [三元正则度函数的增长率](./growth-rate-zh/三元正则度函数的增长率.pdf) | [Growth of the Ternary Regularity Function](./growth-rate-en/0139%20Growth%20of%20the%20Ternary%20Regularity%20Function.pdf) |
| 0140 | [三元迭代稠密函数的增长率](./growth-rate-zh/三元迭代稠密函数的增长率.pdf) | [The Growth Rate of the Iterated Triple-Density Function](./growth-rate-en/0140%20The%20Growth%20Rate%20of%20the%20Iterated%20Triple-Density%20Function.pdf) |
| 0142 | [三叉纸带函数的增长率](./growth-rate-zh/三叉纸带函数的增长率.pdf) | [Growth Rate of the Branching-Tape Function](./growth-rate-en/0142%20Growth%20Rate%20of%20the%20Branching-Tape%20Function.pdf) |
| 0144 | [三棋数值切片函数的增长率](./growth-rate-zh/三棋数值切片函数的增长率.pdf) | [Growth Rates of Numerical Slices for Three Board Games](./growth-rate-en/0144%20Growth%20Rates%20of%20Numerical%20Slices%20for%20Three%20Board%20Games.pdf) |
| 0146 | [三股辫消去函数的增长率](./growth-rate-zh/三股辫消去函数的增长率.pdf) | [The Growth Rate of the Three-Strand Braid Elimination Function](./growth-rate-en/0146%20The%20Growth%20Rate%20of%20the%20Three-Strand%20Braid%20Elimination%20Function.pdf) |
| 0147 | [三角形移除函数的增长率](./growth-rate-zh/三角形移除函数的增长率.pdf) | [The Growth Rate of the Triangle Removal Function](./growth-rate-en/0147%20The%20Growth%20Rate%20of%20the%20Triangle%20Removal%20Function.pdf) |
| 0149 | [上支配链函数的增长率](./growth-rate-zh/上支配链函数的增长率.pdf) | [The Growth Rate of the Upper-Domination Chain Function](./growth-rate-en/0149%20The%20Growth%20Rate%20of%20the%20Upper-Domination%20Chain%20Function.pdf) |
| 0151 | [下支配链函数的增长率](./growth-rate-zh/下支配链函数的增长率.pdf) | [Growth of the Minoring Bad-Sequence Function](./growth-rate-en/0151%20Growth%20of%20the%20Minoring%20Bad-Sequence%20Function.pdf) |
| 0152 | [下降序列函数的上下界与增长率](./growth-rate-zh/下降序列函数的上下界与增长率.pdf) | [Controlled Lengths of Descending Sequences and the Fast-Growing Hierarchy](./growth-rate-en/0152%20Controlled%20Lengths%20of%20Descending%20Sequences%20and%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0153 | [下降步数函数的增长率](./growth-rate-zh/下降步数函数的增长率.pdf) | [The Growth Rate of the Descent-Length Function](./growth-rate-en/0153%20The%20Growth%20Rate%20of%20the%20Descent-Length%20Function.pdf) |
| 0154 | [下降递归函数类的上下界与增长率](./growth-rate-zh/下降递归函数类的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Levels for Classes of Descent-Recursive Functions](./growth-rate-en/0154%20Asymptotic%20Bounds%20and%20Fast-Growing%20Levels%20for%20Classes%20of%20Descent-Recursive%20Functions.pdf) |
| 0155 | [不交有限并函数的增长率](./growth-rate-zh/不交有限并函数的增长率.pdf) | [The Growth Rate of the Disjoint Finite-Unions Function](./growth-rate-en/0155%20The%20Growth%20Rate%20of%20the%20Disjoint%20Finite-Unions%20Function.pdf) |
| 0156 | [不变极大团的上下界与增长率](./growth-rate-zh/不变极大团的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds, and Proof-Theoretic Growth of Friedman’s Invariant Maximal Clique Function](./growth-rate-en/0156%20Exact%20Values%20Asymptotic%20Bounds%20and%20Proof-Theoretic%20Growth%20of%20Friedman%20s%20Invariant%20Maxima.pdf) |
| 0157 | [不可计算等价类的上下界与增长率](./growth-rate-zh/不可计算等价类的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Hierarchy Levels for Friedman's Uncomputable Equivalence-Class Counts](./growth-rate-en/0157%20Asymptotic%20Bounds%20and%20Fast-Growing%20Hierarchy%20Levels%20for%20Friedman%20s%20Uncomputable%20Equivale.pdf) |
| 0158 | [不可计算计数函数的上下界与增长率](./growth-rate-zh/不可计算计数函数的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Hierarchy Classification of Friedman's Nonrecursive Counting Function](./growth-rate-en/0158%20Asymptotic%20Bounds%20and%20Fast-Growing%20Hierarchy%20Classification%20of%20Friedman%20s%20Nonrecursive%20C.pdf) |
| 0164 | [两级换底函数的增长率](./growth-rate-zh/两级换底函数的增长率.pdf) | [The Growth Rate of the Two-Level Base-Change Function](./growth-rate-en/0164%20The%20Growth%20Rate%20of%20the%20Two-Level%20Base-Change%20Function.pdf) |
| 0170 | [临界二色数函数的增长率](./growth-rate-zh/临界二色数函数的增长率.pdf) | [Growth Rate of the Critical Two-Color Ramsey Function](./growth-rate-en/0170%20Growth%20Rate%20of%20the%20Critical%20Two-Color%20Ramsey%20Function.pdf) |
| 0172 | [临界替换函数的增长率](./growth-rate-zh/临界替换函数的增长率.pdf) | [The Growth Rate of the Critical Substitution Function](./growth-rate-en/0172%20The%20Growth%20Rate%20of%20the%20Critical%20Substitution%20Function.pdf) |
| 0173 | [临界迭代函数的增长率](./growth-rate-zh/临界迭代函数的增长率.pdf) | [The Growth Rate of the Critical Iteration Function](./growth-rate-en/0173%20The%20Growth%20Rate%20of%20the%20Critical%20Iteration%20Function.pdf) |
| 0177 | [乘性缓慢增长函数的上下界与增长率](./growth-rate-zh/乘性缓慢增长函数的上下界与增长率.pdf) | [Exact Values, Asymptotic Bounds, and the Fast-Growing Level of Multiplicative Slow Descent](./growth-rate-en/0177%20Exact%20Values%20Asymptotic%20Bounds%20and%20the%20Fast-Growing%20Level%20of%20Multiplicative%20Slow%20Descent.pdf) |
| 0178 | [二元回归函数的增长率](./growth-rate-zh/二元回归函数的增长率.pdf) | [Growth of the Binary Regressive Function](./growth-rate-en/0178%20Growth%20of%20the%20Binary%20Regressive%20Function.pdf) |
| 0179 | [二元多项式环坏序列的上下界和增长率](./growth-rate-zh/二元多项式环坏序列的上下界和增长率.pdf) | [Numerical Bounds and Level-ω+2 Fast Growth for Bad Sequences of Bivariate Monomial Ideals](./growth-rate-en/0179%20Numerical%20Bounds%20and%20Level-%20omega%202%20Fast%20Growth%20for%20Bad%20Sequences%20of%20Bivariate%20Monomial%20.pdf) |
| 0181 | [二元蠕虫寿命函数的增长率](./growth-rate-zh/二元蠕虫寿命函数的增长率.pdf) | [Growth of the Binary Worm Lifespan Function](./growth-rate-en/0181%20Growth%20of%20the%20Binary%20Worm%20Lifespan%20Function.pdf) |
| 0182 | [二元蠕虫步数函数的增长率](./growth-rate-zh/二元蠕虫步数函数的增长率.pdf) | [Growth Rate of the Binary Worm Battle Length](./growth-rate-en/0182%20Growth%20Rate%20of%20the%20Binary%20Worm%20Battle%20Length.pdf) |
| 0183 | [二叉树同胚嵌入函数的上下界与增长率](./growth-rate-zh/二叉树同胚嵌入函数的上下界与增长率.pdf) | [Exact Small Values, Explicit Numerical Bounds, and the Fast-Growing Hierarchy for the Binary-Tree Homeomorphic Embedding Function](./growth-rate-en/0183%20Exact%20Small%20Values%20Explicit%20Numerical%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20for%20the%20Bina.pdf) |
| 0184 | [二叉树线性序函数的上下界与增长率](./growth-rate-zh/二叉树线性序函数的上下界与增长率.pdf) | [Exact Small Values and the Fast-Growing Level of the Binary-Tree Linear-Order Function](./growth-rate-en/0184%20Exact%20Small%20Values%20and%20the%20Fast-Growing%20Level%20of%20the%20Binary-Tree%20Linear-Order%20Function.pdf) |
| 0185 | [二次联立式函数的增长率](./growth-rate-zh/二次联立式函数的增长率.pdf) | [The Growth Rate of the Quadratic System Function](./growth-rate-en/0185%20The%20Growth%20Rate%20of%20the%20Quadratic%20System%20Function.pdf) |
| 0188 | [二维趣语函数的增长率](./growth-rate-zh/二维趣语函数的增长率.pdf) | [Growth Rate of the Two-Dimensional Befunge Function](./growth-rate-en/0188%20Growth%20Rate%20of%20the%20Two-Dimensional%20Befunge%20Function.pdf) |
| 0190 | [二部正则分函数的增长率](./growth-rate-zh/二部正则分函数的增长率.pdf) | [The Growth Rate of the Bipartite Regularity Partition Function](./growth-rate-en/0190%20The%20Growth%20Rate%20of%20the%20Bipartite%20Regularity%20Partition%20Function.pdf) |
| 0192 | [二重折叠换底记号](./growth-rate-zh/二重折叠换底记号.pdf) | [Doubly Collapsing Base-Change Notation](./growth-rate-en/0192%20Doubly%20Collapsing%20Base-Change%20Notation.pdf) |
| 0194 | [亚稳窗口数函数的增长率](./growth-rate-zh/亚稳窗口数函数的增长率.pdf) | [Growth Rate of the Metastable Window Threshold](./growth-rate-en/0194%20Growth%20Rate%20of%20the%20Metastable%20Window%20Threshold.pdf) |
| 0197 | [交集包含函数的上下界与增长率](./growth-rate-zh/交集包含函数的上下界与增长率.pdf) | [Exact Values, Bounds, and Fast-Growing Classification of the Intersection Inclusion Function](./growth-rate-en/0197%20Exact%20Values%20Bounds%20and%20Fast-Growing%20Classification%20of%20the%20Intersection%20Inclusion%20Functi.pdf) |
| 0200 | [代入终止步数函数的增长率](./growth-rate-zh/代入终止步数函数的增长率.pdf) | [Growth Rate of the Substitution Termination Length](./growth-rate-en/0200%20Growth%20Rate%20of%20the%20Substitution%20Termination%20Length.pdf) |
| 0201 | [代数几何函数的精确值](./growth-rate-zh/代数几何函数的精确值.pdf) | [Exact Maximum Length and Ackermann Growth of Descending Chains of Algebraic Sets](./growth-rate-en/0201%20Exact%20Maximum%20Length%20and%20Ackermann%20Growth%20of%20Descending%20Chains%20of%20Algebraic%20Sets.pdf) |
| 0202 | [代数返回值函数的增长率](./growth-rate-zh/代数返回值函数的增长率.pdf) | [Growth of the Algebraic Return Function](./growth-rate-en/0202%20Growth%20of%20the%20Algebraic%20Return%20Function.pdf) |
| 0203 | [代数逼近次数的精确值](./growth-rate-zh/代数逼近次数的精确值.pdf) | [The Optimal Representation Degree of Rich Algebraic Sets](./growth-rate-en/0203%20The%20Optimal%20Representation%20Degree%20of%20Rich%20Algebraic%20Sets.pdf) |
| 0204 | [代表社会极小函数的增长率](./growth-rate-zh/代表社会极小函数的增长率.pdf) | [Growth of the Representative Society Minimum Function](./growth-rate-en/0204%20Growth%20of%20the%20Representative%20Society%20Minimum%20Function.pdf) |
| 0205 | [任意换底停机问题](./growth-rate-zh/任意换底停机问题.pdf) | [Termination under Arbitrary Base Change](./growth-rate-en/0205%20Termination%20under%20Arbitrary%20Base%20Change.pdf) |
| 0206 | [任意有限染色下的Graham问题](./growth-rate-zh/任意有限染色下的Graham问题.pdf) | [Graham's Coplanar Four-Point Cube Problem with Arbitrarily Many Finite Colors](./growth-rate-en/0206%20Graham%20s%20Coplanar%20Four-Point%20Cube%20Problem%20with%20Arbitrarily%20Many%20Finite%20Colors.pdf) |
| 0212 | [仿射线性判函数的增长率](./growth-rate-zh/仿射线性判函数的增长率.pdf) | [Growth Rate of the Affine Linear Proof Function](./growth-rate-en/0212%20Growth%20Rate%20of%20the%20Affine%20Linear%20Proof%20Function.pdf) |
| 0216 | [优先信道输出函数的增长率](./growth-rate-zh/优先信道输出函数的增长率.pdf) | [The Growth Rate of the Priority Channel Output Function](./growth-rate-en/0216%20The%20Growth%20Rate%20of%20the%20Priority%20Channel%20Output%20Function.pdf) |
| 0217 | [优先删字链函数的增长率](./growth-rate-zh/优先删字链函数的增长率.pdf) | [Growth of the Priority Deletion Chain Function](./growth-rate-en/0217%20Growth%20of%20the%20Priority%20Deletion%20Chain%20Function.pdf) |
| 0218 | [优先级词函数的增长率](./growth-rate-zh/优先级词函数的增长率.pdf) | [Growth Rate of the Priority-Word Function](./growth-rate-en/0218%20Growth%20Rate%20of%20the%20Priority-Word%20Function.pdf) |
| 0220 | [低取值函数的上下界与增长率](./growth-rate-zh/低取值函数的上下界与增长率.pdf) | [Finite Bounds and the Fast-Growing Level of Friedman’s Low-Value Function](./growth-rate-en/0220%20Finite%20Bounds%20and%20the%20Fast-Growing%20Level%20of%20Friedman%20s%20Low-Value%20Function.pdf) |
| 0221 | [低度四色数函数的增长率](./growth-rate-zh/低度四色数函数的增长率.pdf) | [The Growth Rate of the Low-Degree Four-Color Ramsey Function](./growth-rate-en/0221%20The%20Growth%20Rate%20of%20the%20Low-Degree%20Four-Color%20Ramsey%20Function.pdf) |
| 0222 | [低次理想函数的增长率](./growth-rate-zh/低次理想函数的增长率.pdf) | [The Growth Rate of the Low-Degree Ideal Function](./growth-rate-en/0222%20The%20Growth%20Rate%20of%20the%20Low-Degree%20Ideal%20Function.pdf) |
| 0223 | [低额相邻函数的增长率](./growth-rate-zh/低额相邻函数的增长率.pdf) | [Growth of the Low-Budget Adjacent Ramsey Function](./growth-rate-en/0223%20Growth%20of%20the%20Low-Budget%20Adjacent%20Ramsey%20Function.pdf) |
| 0225 | [余项换底函数的增长率](./growth-rate-zh/余项换底函数的增长率.pdf) | [The Growth Rate of the Remainder-Preserving Base-Change Function](./growth-rate-en/0225%20The%20Growth%20Rate%20of%20the%20Remainder-Preserving%20Base-Change%20Function.pdf) |
| 0226 | [佩尔整除链函数的增长率](./growth-rate-zh/佩尔整除链函数的增长率.pdf) | [Growth of the Pell Divisibility Chain Function](./growth-rate-en/0226%20Growth%20of%20the%20Pell%20Divisibility%20Chain%20Function.pdf) |
| 0228 | [倍钟重置函数的增长率](./growth-rate-zh/倍钟重置函数的增长率.pdf) | [The Growth Rate of the Doubling-Clock Reset Function](./growth-rate-en/0228%20The%20Growth%20Rate%20of%20the%20Doubling-Clock%20Reset%20Function.pdf) |
| 0230 | [停机生产力函数的增长率](./growth-rate-zh/停机生产力函数的增长率.pdf) | [Growth Rate of the Halting Productivity Function](./growth-rate-en/0230%20Growth%20Rate%20of%20the%20Halting%20Productivity%20Function.pdf) |
| 0234 | [公倍数迭代函数的增长率](./growth-rate-zh/公倍数迭代函数的增长率.pdf) | [The Growth Rate of the Iterated Least Common Multiple Function](./growth-rate-en/0234%20The%20Growth%20Rate%20of%20the%20Iterated%20Least%20Common%20Multiple%20Function.pdf) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0236–0427（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0236 | [兰顿离域函数的增长率](./growth-rate-zh/兰顿离域函数的增长率.pdf) | [Growth Rate of the Langton's Ant Exit-Time Function](./growth-rate-en/0236%20Growth%20Rate%20of%20the%20Langton%20s%20Ant%20Exit-Time%20Function.pdf) |
| 0237 | [兰顿蚂蚁逃逸问题](./growth-rate-zh/兰顿蚂蚁逃逸问题.pdf) | [The Escape Problem for Langton's Ant](./growth-rate-en/0237%20The%20Escape%20Problem%20for%20Langton%20s%20Ant.pdf) |
| 0238 | [共轭分离函数的增长率](./growth-rate-zh/共轭分离函数的增长率.pdf) | [Growth Rates of Conjugacy Separability Functions](./growth-rate-en/0238%20Growth%20Rates%20of%20Conjugacy%20Separability%20Functions.pdf) |
| 0239 | [共轭短元函数的增长率](./growth-rate-zh/共轭短元函数的增长率.pdf) | [Growth of the Shortest-Conjugator Function](./growth-rate-en/0239%20Growth%20of%20the%20Shortest-Conjugator%20Function.pdf) |
| 0240 | [共轭长度函数的增长率](./growth-rate-zh/共轭长度函数的增长率.pdf) | [The Growth Rate of the Conjugacy Length Function](./growth-rate-en/0240%20The%20Growth%20Rate%20of%20the%20Conjugacy%20Length%20Function.pdf) |
| 0246 | [内点齐窗函数的增长率](./growth-rate-zh/内点齐窗函数的增长率.pdf) | [Growth of the Interior-Point Window Homogeneity Function](./growth-rate-en/0246%20Growth%20of%20the%20Interior-Point%20Window%20Homogeneity%20Function.pdf) |
| 0247 | [内部有限树嵌入的上下界与增长率](./growth-rate-zh/内部有限树嵌入的上下界与增长率.pdf) | [Fast-Growing Hierarchies for Internal Finite Tree Embeddings](./growth-rate-en/0247%20Fast-Growing%20Hierarchies%20for%20Internal%20Finite%20Tree%20Embeddings.pdf) |
| 0257 | [几何近似函数的精确值](./growth-rate-zh/几何近似函数的精确值.pdf) | [Exact Values and the Ackermann Growth Rate of the Geometric Approximation Function](./growth-rate-en/0257%20Exact%20Values%20and%20the%20Ackermann%20Growth%20Rate%20of%20the%20Geometric%20Approximation%20Function.pdf) |
| 0271 | [分割能量函数的增长率](./growth-rate-zh/分割能量函数的增长率.pdf) | [Growth of the Partition Energy Function](./growth-rate-en/0271%20Growth%20of%20the%20Partition%20Energy%20Function.pdf) |
| 0272 | [分层填盘量函数的增长率](./growth-rate-zh/分层填盘量函数的增长率.pdf) | [Growth Rate of Stratified Filling Volume](./growth-rate-en/0272%20Growth%20Rate%20of%20Stratified%20Filling%20Volume.pdf) |
| 0274 | [分层真理极值函数的增长率](./growth-rate-zh/分层真理极值函数的增长率.pdf) | [Growth of Stratified Truth Extremal Functions](./growth-rate-en/0274%20Growth%20of%20Stratified%20Truth%20Extremal%20Functions.pdf) |
| 0275 | [分层纸带函数的增长率](./growth-rate-zh/分层纸带函数的增长率.pdf) | [Growth of the Layered-Tape Function](./growth-rate-en/0275%20Growth%20of%20the%20Layered-Tape%20Function.pdf) |
| 0276 | [分层组合子函数的增长率](./growth-rate-zh/分层组合子函数的增长率.pdf) | [Growth of the Hierarchical Combinator Function](./growth-rate-en/0276%20Growth%20of%20the%20Hierarchical%20Combinator%20Function.pdf) |
| 0277 | [分形goodstein函数的上下界与增长率](./growth-rate-zh/分形goodstein函数的上下界与增长率.pdf) | [Numerical Bounds and Bachmann–Howard Growth of the Fractal Goodstein Function](./growth-rate-en/0277%20Numerical%20Bounds%20and%20Bachmann%20Howard%20Growth%20of%20the%20Fractal%20Goodstein%20Function.pdf) |
| 0278 | [分拆包含函数的增长率](./growth-rate-zh/分拆包含函数的增长率.pdf) | [Growth Rate of the Partition Inclusion Function](./growth-rate-en/0278%20Growth%20Rate%20of%20the%20Partition%20Inclusion%20Function.pdf) |
| 0279 | [分支维数函数的增长率](./growth-rate-zh/分支维数函数的增长率.pdf) | [The Growth Rate of the Branch Dimension Function](./growth-rate-en/0279%20The%20Growth%20Rate%20of%20the%20Branch%20Dimension%20Function.pdf) |
| 0282 | [分枝指数矩函数的增长率](./growth-rate-zh/分枝指数矩函数的增长率.pdf) | [Growth of a Branching-Process Exponential Moment](./growth-rate-en/0282%20Growth%20of%20a%20Branching-Process%20Exponential%20Moment.pdf) |
| 0283 | [分段多项半径函数的增长率](./growth-rate-zh/分段多项半径函数的增长率.pdf) | [Growth of the Piecewise Polynomial Radius Function](./growth-rate-en/0283%20Growth%20of%20the%20Piecewise%20Polynomial%20Radius%20Function.pdf) |
| 0285 | [分离模态判函数的增长率](./growth-rate-zh/分离模态判函数的增长率.pdf) | [The Growth Rate of the Separating Modal Model-Size Function](./growth-rate-en/0285%20The%20Growth%20Rate%20of%20the%20Separating%20Modal%20Model-Size%20Function.pdf) |
| 0286 | [切割消去长函数的增长率](./growth-rate-zh/切割消去长函数的增长率.pdf) | [Growth of the Cut-Elimination Length Function](./growth-rate-en/0286%20Growth%20of%20the%20Cut-Elimination%20Length%20Function.pdf) |
| 0291 | [前驱等数界函数的增长率](./growth-rate-zh/前驱等数界函数的增长率.pdf) | [The Growth Rate of the Equal-Predecessor Threshold Function](./growth-rate-en/0291%20The%20Growth%20Rate%20of%20the%20Equal-Predecessor%20Threshold%20Function.pdf) |
| 0292 | [剖分峰值规模函数的增长率](./growth-rate-zh/剖分峰值规模函数的增长率.pdf) | [Growth of the Peak Triangulation Size Function](./growth-rate-en/0292%20Growth%20of%20the%20Peak%20Triangulation%20Size%20Function.pdf) |
| 0293 | [剖分移动极距函数的增长率](./growth-rate-zh/剖分移动极距函数的增长率.pdf) | [Growth of the Triangulation-Move Diameter Function](./growth-rate-en/0293%20Growth%20of%20the%20Triangulation-Move%20Diameter%20Function.pdf) |
| 0294 | [剩余有限函数的增长率](./growth-rate-zh/剩余有限函数的增长率.pdf) | [Growth Rates of Residual Finiteness Functions](./growth-rate-en/0294%20Growth%20Rates%20of%20Residual%20Finiteness%20Functions.pdf) |
| 0299 | [加性缓慢增长函数的上下界与增长率](./growth-rate-zh/加性缓慢增长函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Hierarchy Bounds for the Additive Slow Descent Function](./growth-rate-en/0299%20Exact%20Values%20and%20Fast-Growing%20Hierarchy%20Bounds%20for%20the%20Additive%20Slow%20Descent%20Function.pdf) |
| 0300 | [加法与乘法项有限形式的上下界与增长率](./growth-rate-zh/加法与乘法项有限形式的上下界与增长率.pdf) | [Extremal Values for Finite Principles on Addition and Multiplication Terms, and the Fast-Growing Hierarchy](./growth-rate-en/0300%20Extremal%20Values%20for%20Finite%20Principles%20on%20Addition%20and%20Multiplication%20Terms%20and%20the%20Fast-.pdf) |
| 0302 | [加法项有限形式的上下界与增长率](./growth-rate-zh/加法项有限形式的上下界与增长率.pdf) | [The Additive-Term Finite-Form Function — Exact Values, Explicit Bounds, and the Fast-Growing Hierarchy](./growth-rate-en/0302%20The%20Additive-Term%20Finite-Form%20Function%20Exact%20Values%20Explicit%20Bounds%20and%20the%20Fast-Growing.pdf) |
| 0303 | [加速增长函数的上下界与增长率](./growth-rate-zh/加速增长函数的上下界与增长率.pdf) | [Extremal Accelerated Growth Sequences, Ordinal Analysis, and Buchholz Collapsing Notation](./growth-rate-en/0303%20Extremal%20Accelerated%20Growth%20Sequences%20Ordinal%20Analysis%20and%20Buchholz%20Collapsing%20Notation.pdf) |
| 0309 | [区间回归齐次函数的增长率](./growth-rate-zh/区间回归齐次函数的增长率.pdf) | [The Growth Rate of the Interval-Regressive Homogeneity Function](./growth-rate-en/0309%20The%20Growth%20Rate%20of%20the%20Interval-Regressive%20Homogeneity%20Function.pdf) |
| 0310 | [区间端点函数的增长率](./growth-rate-zh/区间端点函数的增长率.pdf) | [Growth of the Interval Endpoint Function](./growth-rate-en/0310%20Growth%20of%20the%20Interval%20Endpoint%20Function.pdf) |
| 0311 | [半代数齐次函数的增长率](./growth-rate-zh/半代数齐次函数的增长率.pdf) | [The Growth Rate of Semialgebraic Homogeneity Functions](./growth-rate-en/0311%20The%20Growth%20Rate%20of%20Semialgebraic%20Homogeneity%20Functions.pdf) |
| 0312 | [半空间反例函数的增长率](./growth-rate-zh/半空间反例函数的增长率.pdf) | [Growth of the Half-Space Counterexample Function](./growth-rate-en/0312%20Growth%20of%20the%20Half-Space%20Counterexample%20Function.pdf) |
| 0316 | [单人有限复制反转游戏的上下界与增长率](./growth-rate-zh/单人有限复制反转游戏的上下界与增长率.pdf) | [Well-Definedness, Exact Values, and Growth of the Single-Player Finite Copying and Inversion Game](./growth-rate-en/0316%20Well-Definedness%20Exact%20Values%20and%20Growth%20of%20the%20Single-Player%20Finite%20Copying%20and%20Inversi.pdf) |
| 0317 | [单位矩阵词函数的增长率](./growth-rate-zh/单位矩阵词函数的增长率.pdf) | [The Growth Rate of the Identity-Matrix Word Function](./growth-rate-en/0317%20The%20Growth%20Rate%20of%20the%20Identity-Matrix%20Word%20Function.pdf) |
| 0318 | [单元分商函数的增长率](./growth-rate-zh/单元分商函数的增长率.pdf) | [Growth of the Identity-Separating Quotient Function](./growth-rate-en/0318%20Growth%20of%20the%20Identity-Separating%20Quotient%20Function.pdf) |
| 0322 | [单点收敛证明函数的增长率](./growth-rate-zh/单点收敛证明函数的增长率.pdf) | [Growth of the Proof Function for Pointwise Convergence](./growth-rate-en/0322%20Growth%20of%20the%20Proof%20Function%20for%20Pointwise%20Convergence.pdf) |
| 0323 | [单着色首现函数的增长率](./growth-rate-zh/单着色首现函数的增长率.pdf) | [Growth Rate of the First-Occurrence Function for a Single Coloring](./growth-rate-en/0323%20Growth%20Rate%20of%20the%20First-Occurrence%20Function%20for%20a%20Single%20Coloring.pdf) |
| 0325 | [单色紧路函数的增长率](./growth-rate-zh/单色紧路函数的增长率.pdf) | [The Growth Rate of the Monochromatic Tight Path Function](./growth-rate-en/0325%20The%20Growth%20Rate%20of%20the%20Monochromatic%20Tight%20Path%20Function.pdf) |
| 0328 | [单词子序列函数的上下界与增长率](./growth-rate-zh/单词子序列函数的上下界与增长率.pdf) | [Exact Classification of Large-Number Functions from Word Subsequences](./growth-rate-en/0328%20Exact%20Classification%20of%20Large-Number%20Functions%20from%20Word%20Subsequences.pdf) |
| 0331 | [单限前缀齐次函数的增长率](./growth-rate-zh/单限前缀齐次函数的增长率.pdf) | [The Growth Rate of the Single-Bound Prefix-Homogeneity Function](./growth-rate-en/0331%20The%20Growth%20Rate%20of%20the%20Single-Bound%20Prefix-Homogeneity%20Function.pdf) |
| 0332 | [卡牌强制连锁函数的增长率](./growth-rate-zh/卡牌强制连锁函数的增长率.pdf) | [Growth Rates of the Forced Card-Game Chain Function](./growth-rate-en/0332%20Growth%20Rates%20of%20the%20Forced%20Card-Game%20Chain%20Function.pdf) |
| 0337 | [双事件复现函数的增长率](./growth-rate-zh/双事件复现函数的增长率.pdf) | [The Growth Rate of the Two-Event Recurrence Function](./growth-rate-en/0337%20The%20Growth%20Rate%20of%20the%20Two-Event%20Recurrence%20Function.pdf) |
| 0338 | [双人有限复制反转游戏的上下界与增长率](./growth-rate-zh/双人有限复制反转游戏的上下界与增长率.pdf) | [Threshold Functions for Finite Two-Player Copying and Inversion Games](./growth-rate-en/0338%20Threshold%20Functions%20for%20Finite%20Two-Player%20Copying%20and%20Inversion%20Games.pdf) |
| 0339 | [双参换底过程函数的增长率](./growth-rate-zh/双参换底过程函数的增长率.pdf) | [The Growth Rate of the Two-Parameter Base-Change Process](./growth-rate-en/0339%20The%20Growth%20Rate%20of%20the%20Two-Parameter%20Base-Change%20Process.pdf) |
| 0340 | [双变量团队函数的增长率](./growth-rate-zh/双变量团队函数的增长率.pdf) | [Growth of the Two-Variable Team Function](./growth-rate-en/0340%20Growth%20of%20the%20Two-Variable%20Team%20Function.pdf) |
| 0343 | [双层正则函数的增长率](./growth-rate-zh/双层正则函数的增长率.pdf) | [The Growth Rate of the Two-Level Regularity Function](./growth-rate-en/0343%20The%20Growth%20Rate%20of%20the%20Two-Level%20Regularity%20Function.pdf) |
| 0344 | [双模拟轮数函数的增长率](./growth-rate-zh/双模拟轮数函数的增长率.pdf) | [The Growth Rate of the Bisimulation Round-Count Function](./growth-rate-en/0344%20The%20Growth%20Rate%20of%20the%20Bisimulation%20Round-Count%20Function.pdf) |
| 0345 | [双色齐次集函数的增长率](./growth-rate-zh/双色齐次集函数的增长率.pdf) | [The Growth Rate of the Two-Color Homogeneous-Set Function](./growth-rate-en/0345%20The%20Growth%20Rate%20of%20the%20Two-Color%20Homogeneous-Set%20Function.pdf) |
| 0346 | [双规则改写函数的增长率](./growth-rate-zh/双规则改写函数的增长率.pdf) | [Growth of the Two-Rule Rewriting Function](./growth-rate-en/0346%20Growth%20of%20the%20Two-Rule%20Rewriting%20Function.pdf) |
| 0348 | [双首反链函数的增长率](./growth-rate-zh/双首反链函数的增长率.pdf) | [Growth of the Two-Start Antichain Function](./growth-rate-en/0348%20Growth%20of%20the%20Two-Start%20Antichain%20Function.pdf) |
| 0349 | [反向闭包稳定函数的增长率](./growth-rate-zh/反向闭包稳定函数的增长率.pdf) | [The Growth Rate of the Backward Closure Stabilization Function](./growth-rate-en/0349%20The%20Growth%20Rate%20of%20the%20Backward%20Closure%20Stabilization%20Function.pdf) |
| 0350 | [反射迭代类函数的增长率](./growth-rate-zh/反射迭代类函数的增长率.pdf) | [Growth Rates of the Function Classes of Iterated Reflection](./growth-rate-en/0350%20Growth%20Rates%20of%20the%20Function%20Classes%20of%20Iterated%20Reflection.pdf) |
| 0351 | [反律代入函数的增长率](./growth-rate-zh/反律代入函数的增长率.pdf) | [The Growth Rate of the Lawlessness Function](./growth-rate-en/0351%20The%20Growth%20Rate%20of%20the%20Lawlessness%20Function.pdf) |
| 0352 | [受限平移函数的上下界与增长率](./growth-rate-zh/受限平移函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Limited Shift Functions](./growth-rate-en/0352%20Exact%20Values%20and%20Fast-Growing%20Bounds%20for%20Limited%20Shift%20Functions.pdf) |
| 0361 | [可证全对角函数的增长率](./growth-rate-zh/可证全对角函数的增长率.pdf) | [The Growth Rate of the Provably Total Diagonal Function](./growth-rate-en/0361%20The%20Growth%20Rate%20of%20the%20Provably%20Total%20Diagonal%20Function.pdf) |
| 0362 | [可证性消去函数的增长率](./growth-rate-zh/可证性消去函数的增长率.pdf) | [Growth Rate of the Provability Elimination Function](./growth-rate-en/0362%20Growth%20Rate%20of%20the%20Provability%20Elimination%20Function.pdf) |
| 0366 | [可逆标记函数的增长率](./growth-rate-zh/可逆标记函数的增长率.pdf) | [Growth of the Reversible Marker Function](./growth-rate-en/0366%20Growth%20of%20the%20Reversible%20Marker%20Function.pdf) |
| 0367 | [同侧超平面函数的增长率](./growth-rate-zh/同侧超平面函数的增长率.pdf) | [The Growth Rate of the One-Sided Hyperplane Function](./growth-rate-en/0367%20The%20Growth%20Rate%20of%20the%20One-Sided%20Hyperplane%20Function.pdf) |
| 0368 | [同向子列长函数的增长率](./growth-rate-zh/同向子列长函数的增长率.pdf) | [Growth Rate of the Order-Type Homogeneous Subsequence Function](./growth-rate-en/0368%20Growth%20Rate%20of%20the%20Order-Type%20Homogeneous%20Subsequence%20Function.pdf) |
| 0371 | [同色路径函数的增长率](./growth-rate-zh/同色路径函数的增长率.pdf) | [Growth Rate of the Monochromatic Path Function](./growth-rate-en/0371%20Growth%20Rate%20of%20the%20Monochromatic%20Path%20Function.pdf) |
| 0373 | [后位齐次函数的增长率](./growth-rate-zh/后位齐次函数的增长率.pdf) | [The Growth Rate of the Later-Entry Homogeneity Function](./growth-rate-en/0373%20The%20Growth%20Rate%20of%20the%20Later-Entry%20Homogeneity%20Function.pdf) |
| 0374 | [后缀重置函数的增长率](./growth-rate-zh/后缀重置函数的增长率.pdf) | [Growth Rate of the Suffix Reset Function](./growth-rate-en/0374%20Growth%20Rate%20of%20the%20Suffix%20Reset%20Function.pdf) |
| 0375 | [向量坏序函数的增长率](./growth-rate-zh/向量坏序函数的增长率.pdf) | [The Growth Rate of the Vector Bad-Sequence Function](./growth-rate-en/0375%20The%20Growth%20Rate%20of%20the%20Vector%20Bad-Sequence%20Function.pdf) |
| 0376 | [向量多重集函数的增长率](./growth-rate-zh/向量多重集函数的增长率.pdf) | [Growth of the Vector Multiset Function](./growth-rate-en/0376%20Growth%20of%20the%20Vector%20Multiset%20Function.pdf) |
| 0377 | [向量字词长函数的增长率](./growth-rate-zh/向量字词长函数的增长率.pdf) | [Growth Rate of the Vector-Word Length Function](./growth-rate-en/0377%20Growth%20Rate%20of%20the%20Vector-Word%20Length%20Function.pdf) |
| 0378 | [向量序列函数的增长率](./growth-rate-zh/向量序列函数的增长率.pdf) | [Growth of the Vector-Sequence Function](./growth-rate-en/0378%20Growth%20of%20the%20Vector-Sequence%20Function.pdf) |
| 0379 | [向量热门差函数的增长率](./growth-rate-zh/向量热门差函数的增长率.pdf) | [The Growth Rate of the Popular Difference Function in Finite-Field Vector Spaces](./growth-rate-en/0379%20The%20Growth%20Rate%20of%20the%20Popular%20Difference%20Function%20in%20Finite-Field%20Vector%20Spaces.pdf) |
| 0380 | [向量矩形分函数的增长率](./growth-rate-zh/向量矩形分函数的增长率.pdf) | [Growth Rate of the Vector Rectangle Partition Function](./growth-rate-en/0380%20Growth%20Rate%20of%20the%20Vector%20Rectangle%20Partition%20Function.pdf) |
| 0381 | [向量约化的上下界和增长率](./growth-rate-zh/向量约化的上下界和增长率.pdf) | [Uniform Upper and Lower Bounds for Friedman's Vector Reduction Function](./growth-rate-en/0381%20Uniform%20Upper%20and%20Lower%20Bounds%20for%20Friedman%20s%20Vector%20Reduction%20Function.pdf) |
| 0385 | [唯一词长界函数的增长率](./growth-rate-zh/唯一词长界函数的增长率.pdf) | [The Growth Rate of the Unique Word-Length Bound Function](./growth-rate-en/0385%20The%20Growth%20Rate%20of%20the%20Unique%20Word-Length%20Bound%20Function.pdf) |
| 0386 | [商表示换底函数的增长率](./growth-rate-zh/商表示换底函数的增长率.pdf) | [Growth Rate of the Quotient-Representation Base-Change Function](./growth-rate-en/0386%20Growth%20Rate%20of%20the%20Quotient-Representation%20Base-Change%20Function.pdf) |
| 0389 | [四维剖分距函数的增长率](./growth-rate-zh/四维剖分距函数的增长率.pdf) | [Growth Rate of the Four-Dimensional Triangulation Distance Function](./growth-rate-en/0389%20Growth%20Rate%20of%20the%20Four-Dimensional%20Triangulation%20Distance%20Function.pdf) |
| 0390 | [四维球面解函数的增长率](./growth-rate-zh/四维球面解函数的增长率.pdf) | [The Growth Rate of the Four-Dimensional Sphere Unknotting Function](./growth-rate-en/0390%20The%20Growth%20Rate%20of%20the%20Four-Dimensional%20Sphere%20Unknotting%20Function.pdf) |
| 0391 | [回归Higman函数不是快速增长函数](./growth-rate-zh/回归Higman函数不是快速增长函数.pdf) | [Exact Values, Bounds, and the Fast-Growing Hierarchy for the Finite Regressive Hindman Function](./growth-rate-en/0391%20Exact%20Values%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20for%20the%20Finite%20Regressive%20Hindman%20Fun.pdf) |
| 0392 | [回归函数的上下界与增长率](./growth-rate-zh/回归函数的上下界与增长率.pdf) | [Exact Small Values and Pointwise ε₀-Level Growth Bounds for Friedman's Regressive Function](./growth-rate-en/0392%20Exact%20Small%20Values%20and%20Pointwise%20varepsilon%200%20-Level%20Growth%20Bounds%20for%20Friedman%20s%20Regres.pdf) |
| 0393 | [回归稠密函数的上下界与增长率](./growth-rate-zh/回归稠密函数的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and ε₀-Level Fast Growth for the Regressive Density Function](./growth-rate-en/0393%20Exact%20Values%20Explicit%20Bounds%20and%20varepsilon%200%20-Level%20Fast%20Growth%20for%20the%20Regressive%20Dens.pdf) |
| 0394 | [回归窗口函数的增长率](./growth-rate-zh/回归窗口函数的增长率.pdf) | [Growth of the Recurrence Window Function](./growth-rate-en/0394%20Growth%20of%20the%20Recurrence%20Window%20Function.pdf) |
| 0395 | [回归首现函数的增长率](./growth-rate-zh/回归首现函数的增长率.pdf) | [Growth Rate of the Regressive First-Occurrence Function](./growth-rate-en/0395%20Growth%20Rate%20of%20the%20Regressive%20First-Occurrence%20Function.pdf) |
| 0396 | [回归齐次数函数的增长率](./growth-rate-zh/回归齐次数函数的增长率.pdf) | [The Growth Rate of the Regressive Homogeneity Number](./growth-rate-en/0396%20The%20Growth%20Rate%20of%20the%20Regressive%20Homogeneity%20Number.pdf) |
| 0397 | [因子复杂函数的增长率](./growth-rate-zh/因子复杂函数的增长率.pdf) | [The Growth Rate of the Factor-Complexity Function](./growth-rate-en/0397%20The%20Growth%20Rate%20of%20the%20Factor-Complexity%20Function.pdf) |
| 0398 | [因子计数函数的上下界与增长率](./growth-rate-zh/因子计数函数的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and Fast-Growing Levels for Friedman's Factor-Counting Functions](./growth-rate-en/0398%20Exact%20Values%20Explicit%20Bounds%20and%20Fast-Growing%20Levels%20for%20Friedman%20s%20Factor-Counting%20Func.pdf) |
| 0399 | [固字词序列函数的增长率](./growth-rate-zh/固字词序列函数的增长率.pdf) | [Growth of the Fixed-Alphabet Word Sequence Function](./growth-rate-en/0399%20Growth%20of%20the%20Fixed-Alphabet%20Word%20Sequence%20Function.pdf) |
| 0400 | [固定元改写函数的增长率](./growth-rate-zh/固定元改写函数的增长率.pdf) | [Growth of the Fixed-Arity Rewrite Function](./growth-rate-en/0400%20Growth%20of%20the%20Fixed-Arity%20Rewrite%20Function.pdf) |
| 0401 | [固定图移除函数的增长率](./growth-rate-zh/固定图移除函数的增长率.pdf) | [Growth Rate of the Fixed-Graph Removal Function](./growth-rate-en/0401%20Growth%20Rate%20of%20the%20Fixed-Graph%20Removal%20Function.pdf) |
| 0403 | [固定群面积函数的增长率](./growth-rate-zh/固定群面积函数的增长率.pdf) | [The Growth Rate of the Area Function of a Fixed Group Presentation](./growth-rate-en/0403%20The%20Growth%20Rate%20of%20the%20Area%20Function%20of%20a%20Fixed%20Group%20Presentation.pdf) |
| 0404 | [固定贝蒂函数的增长率](./growth-rate-zh/固定贝蒂函数的增长率.pdf) | [Growth Rate of the Fixed Betti Number Function](./growth-rate-en/0404%20Growth%20Rate%20of%20the%20Fixed%20Betti%20Number%20Function.pdf) |
| 0405 | [固定高换底函数的增长率](./growth-rate-zh/固定高换底函数的增长率.pdf) | [Growth of the Fixed-Height Base-Change Function](./growth-rate-en/0405%20Growth%20of%20the%20Fixed-Height%20Base-Change%20Function.pdf) |
| 0406 | [固定高根树函数的增长率](./growth-rate-zh/固定高根树函数的增长率.pdf) | [Growth of the Bounded-Height Rooted Tree Function](./growth-rate-en/0406%20Growth%20of%20the%20Bounded-Height%20Rooted%20Tree%20Function.pdf) |
| 0408 | [图密度反例函数的增长率](./growth-rate-zh/图密度反例函数的增长率.pdf) | [The Growth Rate of the Graph-Density Counterexample Function](./growth-rate-en/0408%20The%20Growth%20Rate%20of%20the%20Graph-Density%20Counterexample%20Function.pdf) |
| 0410 | [图算法函数的上下界与增长率](./growth-rate-zh/图算法函数的上下界与增长率.pdf) | [Coding Extremal Functions for Friedman's Graph Algorithm](./growth-rate-en/0410%20Coding%20Extremal%20Functions%20for%20Friedman%20s%20Graph%20Algorithm.pdf) |
| 0411 | [圆周克隆函数的上下界与增长率](./growth-rate-zh/圆周克隆函数的上下界与增长率.pdf) | [Finite Values, Quantitative Bounds, and Fast-Growing Level of the Circle Cloning Function](./growth-rate-en/0411%20Finite%20Values%20Quantitative%20Bounds%20and%20Fast-Growing%20Level%20of%20the%20Circle%20Cloning%20Function.pdf) |
| 0413 | [圆盘截阶函数的增长率](./growth-rate-zh/圆盘截阶函数的增长率.pdf) | [Growth Rate of the Disk Truncation-Order Function](./growth-rate-en/0413%20Growth%20Rate%20of%20the%20Disk%20Truncation-Order%20Function.pdf) |
| 0414 | [在线紧路径函数的增长率](./growth-rate-zh/在线紧路径函数的增长率.pdf) | [The Growth Rate of the Online Tight-Path Function](./growth-rate-en/0414%20The%20Growth%20Rate%20of%20the%20Online%20Tight-Path%20Function.pdf) |
| 0416 | [块子序列定理的增长率](./growth-rate-zh/块子序列定理的增长率.pdf) | [Finite Values, Asymptotic Bounds, and Fast-Growing Levels for Friedman's Block Subsequence Function](./growth-rate-en/0416%20Finite%20Values%20Asymptotic%20Bounds%20and%20Fast-Growing%20Levels%20for%20Friedman%20s%20Block%20Subsequence.pdf) |
| 0417 | [基于图子式定理的348149个大数函数](./growth-rate-zh/基于图子式定理的348149个大数函数.pdf) | [From 864 Graph-Minor Functions to 348,149 Parameter Combinations](./growth-rate-en/0417%20From%20864%20Graph-Minor%20Functions%20to%20348%20149%20Parameter%20Combinations.pdf) |
| 0418 | [基于图子式定理的864个大数函数](./growth-rate-zh/基于图子式定理的864个大数函数.pdf) | [Growth Classification of 864 Graph-Minor and Weak-Immersion Length Functions](./growth-rate-en/0418%20Growth%20Classification%20of%20864%20Graph-Minor%20and%20Weak-Immersion%20Length%20Functions.pdf) |
| 0424 | [多元单项式函数的增长率](./growth-rate-zh/多元单项式函数的增长率.pdf) | [Growth of the Multivariate Monomial Function](./growth-rate-en/0424%20Growth%20of%20the%20Multivariate%20Monomial%20Function.pdf) |
| 0425 | [多列同步词函数的增长率](./growth-rate-zh/多列同步词函数的增长率.pdf) | [Growth Rate of the Synchronized Multi-Column Word Function](./growth-rate-en/0425%20Growth%20Rate%20of%20the%20Synchronized%20Multi-Column%20Word%20Function.pdf) |
| 0426 | [多列嵌入长函数的增长率](./growth-rate-zh/多列嵌入长函数的增长率.pdf) | [The Growth Rate of the Multicolumn Embedding Length Function](./growth-rate-en/0426%20The%20Growth%20Rate%20of%20the%20Multicolumn%20Embedding%20Length%20Function.pdf) |
| 0427 | [多参递归函数的增长率](./growth-rate-zh/多参递归函数的增长率.pdf) | [The Growth Rate of the Multiparameter Recursion Function](./growth-rate-en/0427%20The%20Growth%20Rate%20of%20the%20Multiparameter%20Recursion%20Function.pdf) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0430–0591（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0430 | [多态整数极值函数的增长率](./growth-rate-zh/多态整数极值函数的增长率.pdf) | [Growth of the Polymorphic Integer Extremum Function](./growth-rate-en/0430%20Growth%20of%20the%20Polymorphic%20Integer%20Extremum%20Function.pdf) |
| 0431 | [多态灭绝函数的增长率](./growth-rate-zh/多态灭绝函数的增长率.pdf) | [Growth Rate of the Multistate Extinction Function](./growth-rate-en/0431%20Growth%20Rate%20of%20the%20Multistate%20Extinction%20Function.pdf) |
| 0432 | [多窗向量链函数的增长率](./growth-rate-zh/多窗向量链函数的增长率.pdf) | [The Growth Rate of the Multi-Window Vector-Chain Function](./growth-rate-en/0432%20The%20Growth%20Rate%20of%20the%20Multi-Window%20Vector-Chain%20Function.pdf) |
| 0433 | [多组点集函数的增长率](./growth-rate-zh/多组点集函数的增长率.pdf) | [Growth of the Multiple-Point-Set Function](./growth-rate-en/0433%20Growth%20of%20the%20Multiple-Point-Set%20Function.pdf) |
| 0434 | [多维仿射函数的增长率](./growth-rate-zh/多维仿射函数的增长率.pdf) | [Growth Rate of the Multidimensional Affine Function](./growth-rate-en/0434%20Growth%20Rate%20of%20the%20Multidimensional%20Affine%20Function.pdf) |
| 0435 | [多维绝对带函数的增长率](./growth-rate-zh/多维绝对带函数的增长率.pdf) | [Growth of the Multidimensional Absolute-Tape Function](./growth-rate-en/0435%20Growth%20of%20the%20Multidimensional%20Absolute-Tape%20Function.pdf) |
| 0437 | [多重燃烧数的上下界与增长率](./growth-rate-zh/多重燃烧数的上下界与增长率.pdf) | [Diagonal Growth of the Generalized Fusible Function and a Veblen Lower Bound](./growth-rate-en/0437%20Diagonal%20Growth%20of%20the%20Generalized%20Fusible%20Function%20and%20a%20Veblen%20Lower%20Bound.pdf) |
| 0438 | [多项式不完备性函数不是快速增长函数](./growth-rate-zh/多项式不完备性函数不是快速增长函数.pdf) | [Exact Values, Quantitative Bounds, and Fast-Growing Levels for the Polynomial Incompleteness Functions PP1–PP4](./growth-rate-en/0438%20Exact%20Values%20Quantitative%20Bounds%20and%20Fast-Growing%20Levels%20for%20the%20Polynomial%20Incompletene.pdf) |
| 0439 | [多项式分段函数的增长率](./growth-rate-zh/多项式分段函数的增长率.pdf) | [Growth of the Piecewise Polynomial Function](./growth-rate-en/0439%20Growth%20of%20the%20Piecewise%20Polynomial%20Function.pdf) |
| 0440 | [多项式回返函数的增长率](./growth-rate-zh/多项式回返函数的增长率.pdf) | [Growth Rate of the Polynomial Recurrence Function](./growth-rate-en/0440%20Growth%20Rate%20of%20the%20Polynomial%20Recurrence%20Function.pdf) |
| 0441 | [多项式移位函数的上下界与增长率](./growth-rate-zh/多项式移位函数的上下界与增长率.pdf) | [Exact Values, Lower Bounds and the Fast-Growing Hierarchy for Limited Polynomial Shift Sequences](./growth-rate-en/0441%20Exact%20Values%20Lower%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20for%20Limited%20Polynomial%20Shift%20Se.pdf) |
| 0450 | [大规范集函数的增长率](./growth-rate-zh/大规范集函数的增长率.pdf) | [Growth of the Large Canonical Set Function](./growth-rate-en/0450%20Growth%20of%20the%20Large%20Canonical%20Set%20Function.pdf) |
| 0451 | [大齐次集函数的增长率](./growth-rate-zh/大齐次集函数的增长率.pdf) | [Growth of the Large Homogeneous Set Function](./growth-rate-en/0451%20Growth%20of%20the%20Large%20Homogeneous%20Set%20Function.pdf) |
| 0452 | [失正链长函数的增长率](./growth-rate-zh/失正链长函数的增长率.pdf) | [Growth Rate of the Shortest Negativity Witness Function](./growth-rate-en/0452%20Growth%20Rate%20of%20the%20Shortest%20Negativity%20Witness%20Function.pdf) |
| 0454 | [子群畸变函数的增长率](./growth-rate-zh/子群畸变函数的增长率.pdf) | [Growth of Subgroup Distortion Functions](./growth-rate-en/0454%20Growth%20of%20Subgroup%20Distortion%20Functions.pdf) |
| 0455 | [字典下降函数的增长率](./growth-rate-zh/字典下降函数的增长率.pdf) | [Growth Rate of the Lexicographic Descent Function](./growth-rate-en/0455%20Growth%20Rate%20of%20the%20Lexicographic%20Descent%20Function.pdf) |
| 0456 | [字符串九头蛇函数的增长率](./growth-rate-zh/字符串九头蛇函数的增长率.pdf) | [The Growth Rate of the String Hydra Function](./growth-rate-en/0456%20The%20Growth%20Rate%20of%20the%20String%20Hydra%20Function.pdf) |
| 0457 | [字符串步数函数的增长率](./growth-rate-zh/字符串步数函数的增长率.pdf) | [Growth of the String Rewrite Step Function](./growth-rate-en/0457%20Growth%20of%20the%20String%20Rewrite%20Step%20Function.pdf) |
| 0458 | [字节脑计时函数的增长率](./growth-rate-zh/字节脑计时函数的增长率.pdf) | [Growth Rate of the Byte Brainfuck Timing Function](./growth-rate-en/0458%20Growth%20Rate%20of%20the%20Byte%20Brainfuck%20Timing%20Function.pdf) |
| 0462 | [定向齐次列函数的增长率](./growth-rate-zh/定向齐次列函数的增长率.pdf) | [Growth of the Order-Type Homogeneous Sequence Function](./growth-rate-en/0462%20Growth%20of%20the%20Order-Type%20Homogeneous%20Sequence%20Function.pdf) |
| 0464 | [定字母词链函数的增长率](./growth-rate-zh/定字母词链函数的增长率.pdf) | [Growth Rate of the Fixed-Alphabet Word-Chain Function](./growth-rate-en/0464%20Growth%20Rate%20of%20the%20Fixed-Alphabet%20Word-Chain%20Function.pdf) |
| 0466 | [定式遗传换底函数的增长率](./growth-rate-zh/定式遗传换底函数的增长率.pdf) | [Growth of the Fixed-Template Hereditary Base-Change Function](./growth-rate-en/0466%20Growth%20of%20the%20Fixed-Template%20Hereditary%20Base-Change%20Function.pdf) |
| 0467 | [定次位数拉姆齐问题](./growth-rate-zh/定次位数拉姆齐问题.pdf) | [The Fixed-iteration Bit-length Ramsey Problem](./growth-rate-en/0467%20The%20Fixed-iteration%20Bit-length%20Ramsey%20Problem.pdf) |
| 0468 | [定次反链函数的增长率](./growth-rate-zh/定次反链函数的增长率.pdf) | [Growth of the Prescribed-Degree Antichain Function](./growth-rate-en/0468%20Growth%20of%20the%20Prescribed-Degree%20Antichain%20Function.pdf) |
| 0469 | [定网输出函数的增长率](./growth-rate-zh/定网输出函数的增长率.pdf) | [Growth of the Output Function for a Fixed Net](./growth-rate-en/0469%20Growth%20of%20the%20Output%20Function%20for%20a%20Fixed%20Net.pdf) |
| 0471 | [实核分块函数的增长率](./growth-rate-zh/实核分块函数的增长率.pdf) | [The Growth Rate of the Real-Kernel Block Function](./growth-rate-en/0471%20The%20Growth%20Rate%20of%20the%20Real-Kernel%20Block%20Function.pdf) |
| 0472 | [寄存器产量函数的增长率](./growth-rate-zh/寄存器产量函数的增长率.pdf) | [Growth of the Register Yield Function](./growth-rate-en/0472%20Growth%20of%20the%20Register%20Yield%20Function.pdf) |
| 0474 | [密度稳阈函数的增长率](./growth-rate-zh/密度稳阈函数的增长率.pdf) | [Growth of the Density Stabilization Threshold Function](./growth-rate-en/0474%20Growth%20of%20the%20Density%20Stabilization%20Threshold%20Function.pdf) |
| 0475 | [密集直线数函数的增长率](./growth-rate-zh/密集直线数函数的增长率.pdf) | [Growth Rate of the Dense-Line Number Function](./growth-rate-en/0475%20Growth%20Rate%20of%20the%20Dense-Line%20Number%20Function.pdf) |
| 0476 | [富代数集函数的精确值](./growth-rate-zh/富代数集函数的精确值.pdf) | [Exact Evaluation of Friedman's Rich Algebraic Set Function](./growth-rate-en/0476%20Exact%20Evaluation%20of%20Friedman%20s%20Rich%20Algebraic%20Set%20Function.pdf) |
| 0477 | [富理想函数精确值](./growth-rate-zh/富理想函数精确值.pdf) | [Exact Values of the Rich-Ideal Function, Extremal Monomial Sequences, and Ackermann Growth](./growth-rate-en/0477%20Exact%20Values%20of%20the%20Rich-Ideal%20Function%20Extremal%20Monomial%20Sequences%20and%20Ackermann%20Growth.pdf) |
| 0478 | [对数大齐次函数的增长率](./growth-rate-zh/对数大齐次函数的增长率.pdf) | [Growth of the Logarithmic Large Homogeneous Set Function](./growth-rate-en/0478%20Growth%20of%20the%20Logarithmic%20Large%20Homogeneous%20Set%20Function.pdf) |
| 0479 | [对数推导函数的增长率](./growth-rate-zh/对数推导函数的增长率.pdf) | [Growth Rate of the Logarithmic Derivation Function](./growth-rate-en/0479%20Growth%20Rate%20of%20the%20Logarithmic%20Derivation%20Function.pdf) |
| 0480 | [对数相邻比较函数的增长率](./growth-rate-zh/对数相邻比较函数的增长率.pdf) | [Growth of the Logarithmic Adjacent Comparison Function](./growth-rate-en/0480%20Growth%20of%20the%20Logarithmic%20Adjacent%20Comparison%20Function.pdf) |
| 0481 | [对数齐次函数的增长率](./growth-rate-zh/对数齐次函数的增长率.pdf) | [Growth Rate of the Logarithmic Homogeneity Function](./growth-rate-en/0481%20Growth%20Rate%20of%20the%20Logarithmic%20Homogeneity%20Function.pdf) |
| 0483 | [小解统一界函数的增长率](./growth-rate-zh/小解统一界函数的增长率.pdf) | [The Growth Rate of the Uniform Small-Solution Bound](./growth-rate-en/0483%20The%20Growth%20Rate%20of%20the%20Uniform%20Small-Solution%20Bound.pdf) |
| 0484 | [少色齐次集函数的增长率](./growth-rate-zh/少色齐次集函数的增长率.pdf) | [Growth of the Few-Color Homogeneous Set Function](./growth-rate-en/0484%20Growth%20of%20the%20Few-Color%20Homogeneous%20Set%20Function.pdf) |
| 0485 | [尺寸相变边长函数的增长率](./growth-rate-zh/尺寸相变边长函数的增长率.pdf) | [Growth Rate of the Size-driven Phase-transition Side-length Function](./growth-rate-en/0485%20Growth%20Rate%20of%20the%20Size-driven%20Phase-transition%20Side-length%20Function.pdf) |
| 0487 | [局部化基本列记号](./growth-rate-zh/局部化基本列记号.pdf) | [Localization-Based Fundamental-Sequence Notation](./growth-rate-en/0487%20Localization-Based%20Fundamental-Sequence%20Notation.pdf) |
| 0488 | [局部坏序函数的增长率](./growth-rate-zh/局部坏序函数的增长率.pdf) | [Growth Rate of the Locally Controlled Bad-Sequence Function](./growth-rate-en/0488%20Growth%20Rate%20of%20the%20Locally%20Controlled%20Bad-Sequence%20Function.pdf) |
| 0489 | [局部增量函数的增长率](./growth-rate-zh/局部增量函数的增长率.pdf) | [The Growth Rate of the Local-Increment Function](./growth-rate-en/0489%20The%20Growth%20Rate%20of%20the%20Local-Increment%20Function.pdf) |
| 0490 | [局部红边数函数的增长率](./growth-rate-zh/局部红边数函数的增长率.pdf) | [Growth of the Local Red-Edge Count Function](./growth-rate-en/0490%20Growth%20of%20the%20Local%20Red-Edge%20Count%20Function.pdf) |
| 0491 | [局部范数下降函数的增长率](./growth-rate-zh/局部范数下降函数的增长率.pdf) | [Growth Rate of the Local-norm Descent Function](./growth-rate-en/0491%20Growth%20Rate%20of%20the%20Local-norm%20Descent%20Function.pdf) |
| 0492 | [嵌入描述极值函数的增长率](./growth-rate-zh/嵌入描述极值函数的增长率.pdf) | [Growth Rate of the Extremal Function for Embedding-Language Descriptions](./growth-rate-en/0492%20Growth%20Rate%20of%20the%20Extremal%20Function%20for%20Embedding-Language%20Descriptions.pdf) |
| 0493 | [嵌套Goodstein序列的上下界与增长率](./growth-rate-zh/嵌套Goodstein序列的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Three Ackermannian Goodstein Functions](./growth-rate-en/0493%20Exact%20Values%20and%20Fast-Growing%20Bounds%20for%20Three%20Ackermannian%20Goodstein%20Functions.pdf) |
| 0494 | [嵌套最小递归函数的上下界与增长率](./growth-rate-zh/嵌套最小递归函数的上下界与增长率.pdf) | [Finite Witness Functions for Friedman's Nested Min Recursion](./growth-rate-en/0494%20Finite%20Witness%20Functions%20for%20Friedman%20s%20Nested%20Min%20Recursion.pdf) |
| 0496 | [嵌套覆盖证长函数的增长率](./growth-rate-zh/嵌套覆盖证长函数的增长率.pdf) | [Growth of the Nested Coverability Witness-Length Function](./growth-rate-en/0496%20Growth%20of%20the%20Nested%20Coverability%20Witness-Length%20Function.pdf) |
| 0498 | [嵌套重置输出函数的增长率](./growth-rate-zh/嵌套重置输出函数的增长率.pdf) | [Growth Rate of the Nested-Reset Output Function](./growth-rate-en/0498%20Growth%20Rate%20of%20the%20Nested-Reset%20Output%20Function.pdf) |
| 0502 | [布尔泛函量函数的增长率](./growth-rate-zh/布尔泛函量函数的增长率.pdf) | [Growth of the Boolean Functional Count](./growth-rate-en/0502%20Growth%20of%20the%20Boolean%20Functional%20Count.pdf) |
| 0504 | [带参归纳类函数的增长率](./growth-rate-zh/带参归纳类函数的增长率.pdf) | [Growth Rate of the Function Classes for Induction with Parameters](./growth-rate-en/0504%20Growth%20Rate%20of%20the%20Function%20Classes%20for%20Induction%20with%20Parameters.pdf) |
| 0506 | [常微分输出函数的增长率](./growth-rate-zh/常微分输出函数的增长率.pdf) | [Growth Rate of a Polynomial ODE Output Function](./growth-rate-en/0506%20Growth%20Rate%20of%20a%20Polynomial%20ODE%20Output%20Function.pdf) |
| 0516 | [平移不可变素数集的上下界与增长率](./growth-rate-zh/平移不可变素数集的上下界与增长率.pdf) | [The ε₀-Growth of the Minimum Maximum Prime in Strongly Shift-Indiscernible Sets](./growth-rate-en/0516%20The%20varepsilon%200%20-Growth%20of%20the%20Minimum%20Maximum%20Prime%20in%20Strongly%20Shift-Indiscernible%20Se.pdf) |
| 0517 | [平衡表示距函数的增长率](./growth-rate-zh/平衡表示距函数的增长率.pdf) | [Growth Rate of the Balanced-Presentation Distance Function](./growth-rate-en/0517%20Growth%20Rate%20of%20the%20Balanced-Presentation%20Distance%20Function.pdf) |
| 0518 | [平面SCG增长率为BO](./growth-rate-zh/平面SCG增长率为BO.pdf) | [Lengths of Planar Subcubic Graph Bad Sequences and the Fast-Growing Hierarchy](./growth-rate-en/0518%20Lengths%20of%20Planar%20Subcubic%20Graph%20Bad%20Sequences%20and%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0519 | [年龄财富极小函数的增长率](./growth-rate-zh/年龄财富极小函数的增长率.pdf) | [The Growth Rate of the Age–Wealth Minimum Function](./growth-rate-en/0519%20The%20Growth%20Rate%20of%20the%20Age%20Wealth%20Minimum%20Function.pdf) |
| 0524 | [序数多重集函数的增长率](./growth-rate-zh/序数多重集函数的增长率.pdf) | [Growth Rate of the Ordinal Multiset Function](./growth-rate-en/0524%20Growth%20Rate%20of%20the%20Ordinal%20Multiset%20Function.pdf) |
| 0528 | [序等价函数不是快速增长函数](./growth-rate-zh/序等价函数不是快速增长函数.pdf) | [Exact Computation, Asymptotic Bounds, and the Fast-Growing Hierarchy for the Order-Equivalence Function](./growth-rate-en/0528%20Exact%20Computation%20Asymptotic%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20for%20the%20Order-Equival.pdf) |
| 0529 | [序等价阈值函数的增长率](./growth-rate-zh/序等价阈值函数的增长率.pdf) | [Growth Rate of the Order-Equivalence Threshold Function](./growth-rate-en/0529%20Growth%20Rate%20of%20the%20Order-Equivalence%20Threshold%20Function.pdf) |
| 0531 | [延迟方程值函数的增长率](./growth-rate-zh/延迟方程值函数的增长率.pdf) | [Growth of the Value Function for a Delay Equation](./growth-rate-en/0531%20Growth%20of%20the%20Value%20Function%20for%20a%20Delay%20Equation.pdf) |
| 0534 | [异枝无序树函数的增长率](./growth-rate-zh/异枝无序树函数的增长率.pdf) | [Growth Rates for Unordered Trees with Distinct Branches](./growth-rate-en/0534%20Growth%20Rates%20for%20Unordered%20Trees%20with%20Distinct%20Branches.pdf) |
| 0535 | [异生导线函数的增长率](./growth-rate-zh/异生导线函数的增长率.pdf) | [Growth Rate of the HighLife–Wireworld Functions](./growth-rate-en/0535%20Growth%20Rate%20of%20the%20HighLife%20Wireworld%20Functions.pdf) |
| 0536 | [弱升标号二叉树的上下界与增长率](./growth-rate-zh/弱升标号二叉树的上下界与增长率.pdf) | [Finite Bad Sequences of Weakly Ascending Labeled Binary Trees](./growth-rate-en/0536%20Finite%20Bad%20Sequences%20of%20Weakly%20Ascending%20Labeled%20Binary%20Trees.pdf) |
| 0537 | [弱单后继判函数的增长率](./growth-rate-zh/弱单后继判函数的增长率.pdf) | [Growth of the Weak Monadic Successor State-Complexity Function](./growth-rate-en/0537%20Growth%20of%20the%20Weak%20Monadic%20Successor%20State-Complexity%20Function.pdf) |
| 0540 | [弱换底归零函数的增长率](./growth-rate-zh/弱换底归零函数的增长率.pdf) | [Growth Rate of the Weak Base-Change Lifetime](./growth-rate-en/0540%20Growth%20Rate%20of%20the%20Weak%20Base-Change%20Lifetime.pdf) |
| 0541 | [弱换底步数函数的增长率](./growth-rate-zh/弱换底步数函数的增长率.pdf) | [Growth Rate of the Weak Base-Change Step Function](./growth-rate-en/0541%20Growth%20Rate%20of%20the%20Weak%20Base-Change%20Step%20Function.pdf) |
| 0542 | [弱计算网函数的增长率](./growth-rate-zh/弱计算网函数的增长率.pdf) | [The Growth Rate of the Weak-Computing Net Function](./growth-rate-en/0542%20The%20Growth%20Rate%20of%20the%20Weak-Computing%20Net%20Function.pdf) |
| 0543 | [弱递增子序列的上下界和增长率](./growth-rate-zh/弱递增子序列的上下界和增长率.pdf) | [Exact Values, Explicit Bounds, and Fast-Growing Hierarchy Classification for the Weakly Increasing Subsequence Function](./growth-rate-en/0543%20Exact%20Values%20Explicit%20Bounds%20and%20Fast-Growing%20Hierarchy%20Classification%20for%20the%20Weakly%20In.pdf) |
| 0544 | [弱齐次路径函数的增长率](./growth-rate-zh/弱齐次路径函数的增长率.pdf) | [Growth of the Weakly Homogeneous Path Function](./growth-rate-en/0544%20Growth%20of%20the%20Weakly%20Homogeneous%20Path%20Function.pdf) |
| 0545 | [强制模式长函数的增长率](./growth-rate-zh/强制模式长函数的增长率.pdf) | [Growth Rate of the Forced Pattern Length Function](./growth-rate-en/0545%20Growth%20Rate%20of%20the%20Forced%20Pattern%20Length%20Function.pdf) |
| 0546 | [强制牌局极值函数的增长率](./growth-rate-zh/强制牌局极值函数的增长率.pdf) | [Growth Rate of the Forced-Game Extremal Function](./growth-rate-en/0546%20Growth%20Rate%20of%20the%20Forced-Game%20Extremal%20Function.pdf) |
| 0547 | [强控宽峰值函数的增长率](./growth-rate-zh/强控宽峰值函数的增长率.pdf) | [Growth of the Strongly Controlled Width and Peak Functions](./growth-rate-en/0547%20Growth%20of%20the%20Strongly%20Controlled%20Width%20and%20Peak%20Functions.pdf) |
| 0548 | [强相邻齐次函数的增长率](./growth-rate-zh/强相邻齐次函数的增长率.pdf) | [The Growth Rate of the Strong Adjacent Homogeneity Function](./growth-rate-en/0548%20The%20Growth%20Rate%20of%20the%20Strong%20Adjacent%20Homogeneity%20Function.pdf) |
| 0550 | [循环多基函数的增长率](./growth-rate-zh/循环多基函数的增长率.pdf) | [Growth of the Cyclic Multibase Function](./growth-rate-en/0550%20Growth%20of%20the%20Cyclic%20Multibase%20Function.pdf) |
| 0551 | [循环子群畸变函数的增长率](./growth-rate-zh/循环子群畸变函数的增长率.pdf) | [Growth Rate of the Cyclic Subgroup Distortion Function](./growth-rate-en/0551%20Growth%20Rate%20of%20the%20Cyclic%20Subgroup%20Distortion%20Function.pdf) |
| 0552 | [循环畸变函数的增长率](./growth-rate-zh/循环畸变函数的增长率.pdf) | [Growth Rate of the Cyclic Distortion Function](./growth-rate-en/0552%20Growth%20Rate%20of%20the%20Cyclic%20Distortion%20Function.pdf) |
| 0553 | [微分延长函数的增长率](./growth-rate-zh/微分延长函数的增长率.pdf) | [Growth Rate of the Differential Prolongation Function](./growth-rate-en/0553%20Growth%20Rate%20of%20the%20Differential%20Prolongation%20Function.pdf) |
| 0554 | [微分核延拓函数的增长率](./growth-rate-zh/微分核延拓函数的增长率.pdf) | [The Growth Rate of the Differential Kernel Prolongation Function](./growth-rate-en/0554%20The%20Growth%20Rate%20of%20the%20Differential%20Kernel%20Prolongation%20Function.pdf) |
| 0555 | [微分连通函数的增长率](./growth-rate-zh/微分连通函数的增长率.pdf) | [Growth of the Differential Connectivity Function](./growth-rate-en/0555%20Growth%20of%20the%20Differential%20Connectivity%20Function.pdf) |
| 0556 | [微型标签函数的增长率](./growth-rate-zh/微型标签函数的增长率.pdf) | [Growth of the Tiny Tag Function](./growth-rate-en/0556%20Growth%20of%20the%20Tiny%20Tag%20Function.pdf) |
| 0557 | [必停网运行长函数的增长率](./growth-rate-zh/必停网运行长函数的增长率.pdf) | [Growth Rate of the Longest Run Function for Universally Terminating Petri Nets](./growth-rate-en/0557%20Growth%20Rate%20of%20the%20Longest%20Run%20Function%20for%20Universally%20Terminating%20Petri%20Nets.pdf) |
| 0558 | [必停轨长函数的增长率](./growth-rate-zh/必停轨长函数的增长率.pdf) | [Growth Rate of the Longest-Run Function for Terminating Petri Nets](./growth-rate-en/0558%20Growth%20Rate%20of%20the%20Longest-Run%20Function%20for%20Terminating%20Petri%20Nets.pdf) |
| 0559 | [快速换底游走记号](./growth-rate-zh/快速换底游走记号.pdf) | [Fast Base-Change Walk Notation](./growth-rate-en/0559%20Fast%20Base-Change%20Walk%20Notation.pdf) |
| 0560 | [总偏差分割函数的增长率](./growth-rate-zh/总偏差分割函数的增长率.pdf) | [The Growth Rate of the Total-Deviation Partition Function](./growth-rate-en/0560%20The%20Growth%20Rate%20of%20the%20Total-Deviation%20Partition%20Function.pdf) |
| 0562 | [慢增单项式函数的增长率](./growth-rate-zh/慢增单项式函数的增长率.pdf) | [Growth of the Slow-Degree Monomial Function](./growth-rate-en/0562%20Growth%20of%20the%20Slow-Degree%20Monomial%20Function.pdf) |
| 0563 | [慢时钟基列函数的增长率](./growth-rate-zh/慢时钟基列函数的增长率.pdf) | [Growth Rate of the Slow-Clock Fundamental-Sequence Function](./growth-rate-en/0563%20Growth%20Rate%20of%20the%20Slow-Clock%20Fundamental-Sequence%20Function.pdf) |
| 0564 | [慢时钟换底函数的增长率](./growth-rate-zh/慢时钟换底函数的增长率.pdf) | [Growth Rate of the Slow-Clock Base-Change Function](./growth-rate-en/0564%20Growth%20Rate%20of%20the%20Slow-Clock%20Base-Change%20Function.pdf) |
| 0565 | [慢证明码函数的增长率](./growth-rate-zh/慢证明码函数的增长率.pdf) | [Growth Rate of the Slow-Proof Code Functions](./growth-rate-en/0565%20Growth%20Rate%20of%20the%20Slow-Proof%20Code%20Functions.pdf) |
| 0567 | [扩展Paris-Harrington函数的上下界与增长率](./growth-rate-zh/扩展Paris-Harrington函数的上下界与增长率.pdf) | [Asymptotic Bounds and the Fast-Growing Hierarchy for Extended Paris–Harrington Functions](./growth-rate-en/0567%20Asymptotic%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20for%20Extended%20Paris%20Harrington%20Functions.pdf) |
| 0573 | [扭元阶数函数的增长率](./growth-rate-zh/扭元阶数函数的增长率.pdf) | [Growth of the Torsion-Order Function](./growth-rate-en/0573%20Growth%20of%20the%20Torsion-Order%20Function.pdf) |
| 0574 | [投影齐次列函数的增长率](./growth-rate-zh/投影齐次列函数的增长率.pdf) | [Growth of the Projection-Homogeneous Sequence Function](./growth-rate-en/0574%20Growth%20of%20the%20Projection-Homogeneous%20Sequence%20Function.pdf) |
| 0575 | [折叠三元半径函数的增长率](./growth-rate-zh/折叠三元半径函数的增长率.pdf) | [Growth Rate of the Collapsing-Triple Radius Function](./growth-rate-en/0575%20Growth%20Rate%20of%20the%20Collapsing-Triple%20Radius%20Function.pdf) |
| 0580 | [括号清空函数的增长率](./growth-rate-zh/括号清空函数的增长率.pdf) | [Growth of the Bracket-Clearing Function](./growth-rate-en/0580%20Growth%20of%20the%20Bracket-Clearing%20Function.pdf) |
| 0581 | [指数列半径函数的增长率](./growth-rate-zh/指数列半径函数的增长率.pdf) | [Growth Rate of the Exponential Sequence Radius Function](./growth-rate-en/0581%20Growth%20Rate%20of%20the%20Exponential%20Sequence%20Radius%20Function.pdf) |
| 0582 | [指数反链函数的增长率](./growth-rate-zh/指数反链函数的增长率.pdf) | [Growth Rate of the Exponent-Antichain Function](./growth-rate-en/0582%20Growth%20Rate%20of%20the%20Exponent-Antichain%20Function.pdf) |
| 0585 | [指数尾段反例函数的增长率](./growth-rate-zh/指数尾段反例函数的增长率.pdf) | [Growth of the Exponential-Tail Counterexample Function](./growth-rate-en/0585%20Growth%20of%20the%20Exponential-Tail%20Counterexample%20Function.pdf) |
| 0587 | [指数计数函数不是快速增长的函数](./growth-rate-zh/指数计数函数不是快速增长的函数.pdf) | [Weiermann's Exponential-Norm Counting Function — Definition Audit, Exact Values, and Asymptotic Bounds](./growth-rate-en/0587%20Weiermann%20s%20Exponential-Norm%20Counting%20Function%20Definition%20Audit%20Exact%20Values%20and%20Asympto.pdf) |
| 0588 | [指针抽象机函数的增长率](./growth-rate-zh/指针抽象机函数的增长率.pdf) | [Growth Rate of the Pointer Abstract-Machine Function](./growth-rate-en/0588%20Growth%20Rate%20of%20the%20Pointer%20Abstract-Machine%20Function.pdf) |
| 0589 | [损耗覆盖证长函数的增长率](./growth-rate-zh/损耗覆盖证长函数的增长率.pdf) | [Growth Rate of the Lossy Coverability Witness-Length Function](./growth-rate-en/0589%20Growth%20Rate%20of%20the%20Lossy%20Coverability%20Witness-Length%20Function.pdf) |
| 0590 | [损耗计数器函数的增长率](./growth-rate-zh/损耗计数器函数的增长率.pdf) | [The Growth Rate of the Lossy Counter Function](./growth-rate-en/0590%20The%20Growth%20Rate%20of%20the%20Lossy%20Counter%20Function.pdf) |
| 0591 | [损耗通道函数的增长率](./growth-rate-zh/损耗通道函数的增长率.pdf) | [Growth of the Lossy Channel Function](./growth-rate-en/0591%20Growth%20of%20the%20Lossy%20Channel%20Function.pdf) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0592–0767（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0592 | [损耗通道证长函数的增长率](./growth-rate-zh/损耗通道证长函数的增长率.pdf) | [Growth of the Lossy Channel Witness-Length Function](./growth-rate-en/0592%20Growth%20of%20the%20Lossy%20Channel%20Witness-Length%20Function.pdf) |
| 0593 | [换位词阈函数的增长率](./growth-rate-zh/换位词阈函数的增长率.pdf) | [Growth Rate of the Commutator Word Threshold Function](./growth-rate-en/0593%20Growth%20Rate%20of%20the%20Commutator%20Word%20Threshold%20Function.pdf) |
| 0595 | [换能器步数函数的增长率](./growth-rate-zh/换能器步数函数的增长率.pdf) | [Growth Rate of the Transducer Step Function](./growth-rate-en/0595%20Growth%20Rate%20of%20the%20Transducer%20Step%20Function.pdf) |
| 0596 | [推箱最短值函数的增长率](./growth-rate-zh/推箱最短值函数的增长率.pdf) | [The Growth Rate of the Sokoban Shortest-Solution Function](./growth-rate-en/0596%20The%20Growth%20Rate%20of%20the%20Sokoban%20Shortest-Solution%20Function.pdf) |
| 0600 | [收敛慢证明函数的增长率](./growth-rate-zh/收敛慢证明函数的增长率.pdf) | [Growth of the Slow Proof Function for Convergence](./growth-rate-en/0600%20Growth%20of%20the%20Slow%20Proof%20Function%20for%20Convergence.pdf) |
| 0602 | [改写距离极值函数的增长率](./growth-rate-zh/改写距离极值函数的增长率.pdf) | [The Growth Rate of the Rewrite-Distance Extremal Function](./growth-rate-en/0602%20The%20Growth%20Rate%20of%20the%20Rewrite-Distance%20Extremal%20Function.pdf) |
| 0603 | [放球函数的增长率](./growth-rate-zh/放球函数的增长率.pdf) | [The Single-Round Output of a Three-Box Prime-Factor Replacement Process](./growth-rate-en/0603%20The%20Single-Round%20Output%20of%20a%20Three-Box%20Prime-Factor%20Replacement%20Process.pdf) |
| 0604 | [放球问题的上下界](./growth-rate-zh/放球问题的上下界.pdf) | [The Output After Sixty-Four Rounds of the Three-Box Prime-Factor Replacement Process](./growth-rate-en/0604%20The%20Output%20After%20Sixty-Four%20Rounds%20of%20the%20Three-Box%20Prime-Factor%20Replacement%20Process.pdf) |
| 0606 | [数值函数不等式的上下界与增长率](./growth-rate-zh/数值函数不等式的上下界与增长率.pdf) | [Numerical Bounds and Asymptotic Growth of Friedman's Finite Adjacent Ramsey Function](./growth-rate-en/0606%20Numerical%20Bounds%20and%20Asymptotic%20Growth%20of%20Friedman%20s%20Finite%20Adjacent%20Ramsey%20Function.pdf) |
| 0609 | [数据网步数函数的增长率](./growth-rate-zh/数据网步数函数的增长率.pdf) | [Growth of the Data-Net Step-Count Function](./growth-rate-en/0609%20Growth%20of%20the%20Data-Net%20Step-Count%20Function.pdf) |
| 0611 | [数组嵌入函数的精确值](./growth-rate-zh/数组嵌入函数的精确值.pdf) | [An Exact Formula and Ackermannian Growth for the Array Embedding Function](./growth-rate-en/0611%20An%20Exact%20Formula%20and%20Ackermannian%20Growth%20for%20the%20Array%20Embedding%20Function.pdf) |
| 0612 | [数组编程函数的增长率](./growth-rate-zh/数组编程函数的增长率.pdf) | [Growth Rate of the Array Programming Function](./growth-rate-en/0612%20Growth%20Rate%20of%20the%20Array%20Programming%20Function.pdf) |
| 0613 | [数论函数的上下界与增长率](./growth-rate-zh/数论函数的上下界与增长率.pdf) | [Finite Extremal Values and the Fast-Growing Hierarchy for Friedman's Divisibility Antichain Function](./growth-rate-en/0613%20Finite%20Extremal%20Values%20and%20the%20Fast-Growing%20Hierarchy%20for%20Friedman%20s%20Divisibility%20Antich.pdf) |
| 0614 | [整倍数差窗函数的增长率](./growth-rate-zh/整倍数差窗函数的增长率.pdf) | [The Growth Rate of the Multiple-Difference Window Function](./growth-rate-en/0614%20The%20Growth%20Rate%20of%20the%20Multiple-Difference%20Window%20Function.pdf) |
| 0615 | [整元脑语言函数的增长率](./growth-rate-zh/整元脑语言函数的增长率.pdf) | [The Growth Rate of the Integer-Cell Brainfuck Function](./growth-rate-en/0615%20The%20Growth%20Rate%20of%20the%20Integer-Cell%20Brainfuck%20Function.pdf) |
| 0617 | [整块同质界函数的增长率](./growth-rate-zh/整块同质界函数的增长率.pdf) | [Growth of the Homogeneous Full-Block Bound Function](./growth-rate-en/0617%20Growth%20of%20the%20Homogeneous%20Full-Block%20Bound%20Function.pdf) |
| 0619 | [整球分商函数的增长率](./growth-rate-zh/整球分商函数的增长率.pdf) | [Growth Rate of the Whole-Ball Quotient Function](./growth-rate-en/0619%20Growth%20Rate%20of%20the%20Whole-Ball%20Quotient%20Function.pdf) |
| 0620 | [整迭代模长函数的增长率](./growth-rate-zh/整迭代模长函数的增长率.pdf) | [The Growth Rate of the Iterated Entire-Function Maximum Modulus](./growth-rate-en/0620%20The%20Growth%20Rate%20of%20the%20Iterated%20Entire-Function%20Maximum%20Modulus.pdf) |
| 0621 | [整除性质函数的上下界与增长率](./growth-rate-zh/整除性质函数的上下界与增长率.pdf) | [Friedman's Divisibility Function — Exact Values, Explicit Bounds, and Ackermann-Type Growth](./growth-rate-en/0621%20Friedman%20s%20Divisibility%20Function%20Exact%20Values%20Explicit%20Bounds%20and%20Ackermann-Type%20Growth.pdf) |
| 0623 | [文法向量函数的增长率](./growth-rate-zh/文法向量函数的增长率.pdf) | [Growth of the Grammar Vector Function](./growth-rate-en/0623%20Growth%20of%20the%20Grammar%20Vector%20Function.pdf) |
| 0624 | [文法状态函数的增长率](./growth-rate-zh/文法状态函数的增长率.pdf) | [Growth Rate of the Grammar State Function](./growth-rate-en/0624%20Growth%20Rate%20of%20the%20Grammar%20State%20Function.pdf) |
| 0625 | [文法输出函数的增长率](./growth-rate-zh/文法输出函数的增长率.pdf) | [Growth Rate of the Grammar Output Function](./growth-rate-en/0625%20Growth%20Rate%20of%20the%20Grammar%20Output%20Function.pdf) |
| 0629 | [方块熵稳函数的增长率](./growth-rate-zh/方块熵稳函数的增长率.pdf) | [Growth of the Square-Block Entropy Stabilization Function](./growth-rate-en/0629%20Growth%20of%20the%20Square-Block%20Entropy%20Stabilization%20Function.pdf) |
| 0631 | [方程组极值函数的增长率](./growth-rate-zh/方程组极值函数的增长率.pdf) | [Growth Rate of the Equation-System Extremal Function](./growth-rate-en/0631%20Growth%20Rate%20of%20the%20Equation-System%20Extremal%20Function.pdf) |
| 0632 | [施氏区间函数的增长率](./growth-rate-zh/施氏区间函数的增长率.pdf) | [Growth Rates of Schreier Interval Functions](./growth-rate-en/0632%20Growth%20Rates%20of%20Schreier%20Interval%20Functions.pdf) |
| 0633 | [无函求值步函数的增长率](./growth-rate-zh/无函求值步函数的增长率.pdf) | [The Growth Rate of the Unlambda Evaluation-Step Function](./growth-rate-en/0633%20The%20Growth%20Rate%20of%20the%20Unlambda%20Evaluation-Step%20Function.pdf) |
| 0634 | [无参归纳类函数的增长率](./growth-rate-zh/无参归纳类函数的增长率.pdf) | [Growth Rates of Functions Provably Total under Parameter-Free Induction](./growth-rate-en/0634%20Growth%20Rates%20of%20Functions%20Provably%20Total%20under%20Parameter-Free%20Induction.pdf) |
| 0635 | [无序回归 Ramsey 数的上下界与增长率](./growth-rate-zh/无序回归%20Ramsey%20数的上下界与增长率.pdf) | [Exact Small Unordered Regressive Ramsey Numbers and the Fast-Growing Hierarchy](./growth-rate-en/0635%20Exact%20Small%20Unordered%20Regressive%20Ramsey%20Numbers%20and%20the%20Fast-Growing%20Hierarchy.pdf) |
| 0636 | [无序树下降函数的增长率](./growth-rate-zh/无序树下降函数的增长率.pdf) | [Growth Rate of the Unordered Tree Descent Function](./growth-rate-en/0636%20Growth%20Rate%20of%20the%20Unordered%20Tree%20Descent%20Function.pdf) |
| 0639 | [无收缩搜证函数的增长率](./growth-rate-zh/无收缩搜证函数的增长率.pdf) | [Growth of the Contraction-Free Proof-Search Function](./growth-rate-en/0639%20Growth%20of%20the%20Contraction-Free%20Proof-Search%20Function.pdf) |
| 0640 | [无星等价判函数的增长率](./growth-rate-zh/无星等价判函数的增长率.pdf) | [Growth Rates of the Star-Free Equivalence Functions](./growth-rate-en/0640%20Growth%20Rates%20of%20the%20Star-Free%20Equivalence%20Functions.pdf) |
| 0642 | [无结球复杂函数的增长率](./growth-rate-zh/无结球复杂函数的增长率.pdf) | [Growth Rate of the Unknotted Sphere Complexity Function](./growth-rate-en/0642%20Growth%20Rate%20of%20the%20Unknotted%20Sphere%20Complexity%20Function.pdf) |
| 0643 | [无阻挫截断函数的增长率](./growth-rate-zh/无阻挫截断函数的增长率.pdf) | [Growth Rate of the Frustration-Free Cutoff Function](./growth-rate-en/0643%20Growth%20Rate%20of%20the%20Frustration-Free%20Cutoff%20Function.pdf) |
| 0645 | [无限像描述函数的增长率](./growth-rate-zh/无限像描述函数的增长率.pdf) | [Growth of the Infinite-Image Description Function](./growth-rate-en/0645%20Growth%20of%20the%20Infinite-Image%20Description%20Function.pdf) |
| 0649 | [无限棋有限杀函数的增长率](./growth-rate-zh/无限棋有限杀函数的增长率.pdf) | [Growth Rate of the Finite-Mate Function in Infinite Chess](./growth-rate-en/0649%20Growth%20Rate%20of%20the%20Finite-Mate%20Function%20in%20Infinite%20Chess.pdf) |
| 0651 | [无限离散独立性函数的上下界与增长率](./growth-rate-zh/无限离散独立性函数的上下界与增长率.pdf) | [Exact Values and Growth Bounds for Friedman's Infinite Discrete Independence Function](./growth-rate-en/0651%20Exact%20Values%20and%20Growth%20Bounds%20for%20Friedman%20s%20Infinite%20Discrete%20Independence%20Function.pdf) |
| 0652 | [无限秩计数函数的增长率](./growth-rate-zh/无限秩计数函数的增长率.pdf) | [Growth of the Infinite-Rank Counting Function](./growth-rate-en/0652%20Growth%20of%20the%20Infinite-Rank%20Counting%20Function.pdf) |
| 0665 | [最大系数下降函数的增长率](./growth-rate-zh/最大系数下降函数的增长率.pdf) | [Growth of the Maximum-Coefficient Descent Function](./growth-rate-en/0665%20Growth%20of%20the%20Maximum-Coefficient%20Descent%20Function.pdf) |
| 0667 | [最小填充直径函数的增长率](./growth-rate-zh/最小填充直径函数的增长率.pdf) | [Growth Rate of the Minimum Filling Diameter Function](./growth-rate-en/0667%20Growth%20Rate%20of%20the%20Minimum%20Filling%20Diameter%20Function.pdf) |
| 0668 | [最小模型长函数的增长率](./growth-rate-zh/最小模型长函数的增长率.pdf) | [Growth Rates of Minimum Model Length Functions](./growth-rate-en/0668%20Growth%20Rates%20of%20Minimum%20Model%20Length%20Functions.pdf) |
| 0670 | [最小部分模型函数的增长率](./growth-rate-zh/最小部分模型函数的增长率.pdf) | [The Growth Rate of the Minimum Partial-Model Function](./growth-rate-en/0670%20The%20Growth%20Rate%20of%20the%20Minimum%20Partial-Model%20Function.pdf) |
| 0671 | [最小面积函数的增长率](./growth-rate-zh/最小面积函数的增长率.pdf) | [Growth of the Minimum Area Function](./growth-rate-en/0671%20Growth%20of%20the%20Minimum%20Area%20Function.pdf) |
| 0673 | [最短公共词函数的增长率](./growth-rate-zh/最短公共词函数的增长率.pdf) | [Growth Rate of the Shortest Common Word Function](./growth-rate-en/0673%20Growth%20Rate%20of%20the%20Shortest%20Common%20Word%20Function.pdf) |
| 0674 | [最短共轭长函数的增长率](./growth-rate-zh/最短共轭长函数的增长率.pdf) | [Growth Rates of the Shortest Conjugator Length Function](./growth-rate-en/0674%20Growth%20Rates%20of%20the%20Shortest%20Conjugator%20Length%20Function.pdf) |
| 0675 | [最短匹配长度函数的增长率](./growth-rate-zh/最短匹配长度函数的增长率.pdf) | [Growth of the Shortest-Match-Length Function](./growth-rate-en/0675%20Growth%20of%20the%20Shortest-Match-Length%20Function.pdf) |
| 0676 | [最短可达见证函数的增长率](./growth-rate-zh/最短可达见证函数的增长率.pdf) | [The Growth Rate of the Shortest Reachability-Witness Function](./growth-rate-en/0676%20The%20Growth%20Rate%20of%20the%20Shortest%20Reachability-Witness%20Function.pdf) |
| 0677 | [最短可达路函数的增长率](./growth-rate-zh/最短可达路函数的增长率.pdf) | [Growth of the Shortest Reachability Path Function](./growth-rate-en/0677%20Growth%20of%20the%20Shortest%20Reachability%20Path%20Function.pdf) |
| 0678 | [最短回文词函数的增长率](./growth-rate-zh/最短回文词函数的增长率.pdf) | [Growth Rate of the Shortest Palindrome Function](./growth-rate-en/0678%20Growth%20Rate%20of%20the%20Shortest%20Palindrome%20Function.pdf) |
| 0679 | [最短描述用时函数的增长率](./growth-rate-zh/最短描述用时函数的增长率.pdf) | [Growth Rate of the Running Time of Shortest Descriptions](./growth-rate-en/0679%20Growth%20Rate%20of%20the%20Running%20Time%20of%20Shortest%20Descriptions.pdf) |
| 0680 | [最短正规步数函数的增长率](./growth-rate-zh/最短正规步数函数的增长率.pdf) | [Growth Rates of the Shortest Normalization Length Function](./growth-rate-en/0680%20exact-budget%20split%2019%20and%2020%20fix%20leading%20Q%20count%20k.pdf) |
| 0681 | [最邻零点函数的增长率](./growth-rate-zh/最邻零点函数的增长率.pdf) | [Growth of the Nearest-Zero Function](./growth-rate-en/0681%20Growth%20of%20the%20Nearest-Zero%20Function.pdf) |
| 0682 | [最长归约链函数的增长率](./growth-rate-zh/最长归约链函数的增长率.pdf) | [The Growth Rate of the Longest Reduction-Chain Function](./growth-rate-en/0682%20The%20Growth%20Rate%20of%20the%20Longest%20Reduction-Chain%20Function.pdf) |
| 0683 | [最长正规步数函数的增长率](./growth-rate-zh/最长正规步数函数的增长率.pdf) | [Growth of the Longest Normalization Function](./growth-rate-en/0683%20Growth%20of%20the%20Longest%20Normalization%20Function.pdf) |
| 0684 | [最长消切链函数的增长率](./growth-rate-zh/最长消切链函数的增长率.pdf) | [Growth Rate of the Longest Cut-Elimination Chain Function](./growth-rate-en/0684%20Growth%20Rate%20of%20the%20Longest%20Cut-Elimination%20Chain%20Function.pdf) |
| 0685 | [最长非空段函数的增长率](./growth-rate-zh/最长非空段函数的增长率.pdf) | [Growth Rate of the Longest Nonempty Run Function](./growth-rate-en/0685%20Growth%20Rate%20of%20the%20Longest%20Nonempty%20Run%20Function.pdf) |
| 0691 | [有序树下降函数的增长率](./growth-rate-zh/有序树下降函数的增长率.pdf) | [Growth Rate of the Ordered-Tree Descent Function](./growth-rate-en/0691%20Growth%20Rate%20of%20the%20Ordered-Tree%20Descent%20Function.pdf) |
| 0693 | [有序紧路径函数的增长率](./growth-rate-zh/有序紧路径函数的增长率.pdf) | [Growth of the Ordered Tight-Path Function](./growth-rate-en/0693%20Growth%20of%20the%20Ordered%20Tight-Path%20Function.pdf) |
| 0697 | [有损向量分支函数的增长率](./growth-rate-zh/有损向量分支函数的增长率.pdf) | [Growth Rate of the Lossy Vector Branching Function](./growth-rate-en/0697%20Growth%20Rate%20of%20the%20Lossy%20Vector%20Branching%20Function.pdf) |
| 0698 | [有损改写轮数函数的增长率](./growth-rate-zh/有损改写轮数函数的增长率.pdf) | [Growth Rates of the Lossy Rewriting Round Function](./growth-rate-en/0698%20Growth%20Rates%20of%20the%20Lossy%20Rewriting%20Round%20Function.pdf) |
| 0705 | [有限Ramsey函数不是快速增长函数](./growth-rate-zh/有限Ramsey函数不是快速增长函数.pdf) | [Exact Values and Growth of a Finite Ramsey Density Function](./growth-rate-en/0705%20Exact%20Values%20and%20Growth%20of%20a%20Finite%20Ramsey%20Density%20Function.pdf) |
| 0707 | [有限下闭集函数的增长率](./growth-rate-zh/有限下闭集函数的增长率.pdf) | [Growth of the Finite Downset Function](./growth-rate-en/0707%20Growth%20of%20the%20Finite%20Downset%20Function.pdf) |
| 0708 | [有限反射见证函数的增长率](./growth-rate-zh/有限反射见证函数的增长率.pdf) | [The Growth Rate of the Finite Reflection Witness Function](./growth-rate-en/0708%20The%20Growth%20Rate%20of%20the%20Finite%20Reflection%20Witness%20Function.pdf) |
| 0709 | [有限可达规模函数的增长率](./growth-rate-zh/有限可达规模函数的增长率.pdf) | [Growth Rate of the Finite Reachability Size Functions](./growth-rate-en/0709%20Growth%20Rate%20of%20the%20Finite%20Reachability%20Size%20Functions.pdf) |
| 0710 | [有限和阈值函数的增长率](./growth-rate-zh/有限和阈值函数的增长率.pdf) | [Growth Rates of the Finite-Sums Threshold Function](./growth-rate-en/0710%20Growth%20Rates%20of%20the%20Finite-Sums%20Threshold%20Function.pdf) |
| 0711 | [有限商分离函数的增长率](./growth-rate-zh/有限商分离函数的增长率.pdf) | [Growth of the Finite-Quotient Separation Function](./growth-rate-en/0711%20Growth%20of%20the%20Finite-Quotient%20Separation%20Function.pdf) |
| 0712 | [有限层换底函数的增长率](./growth-rate-zh/有限层换底函数的增长率.pdf) | [The Growth Rate of the Finite-Level Base-Change Function](./growth-rate-en/0712%20The%20Growth%20Rate%20of%20the%20Finite-Level%20Base-Change%20Function.pdf) |
| 0713 | [有限承诺游戏的上下界与增长率](./growth-rate-zh/有限承诺游戏的上下界与增长率.pdf) | [Large-Number Functions from Finite Promise Games](./growth-rate-en/0713%20Large-Number%20Functions%20from%20Finite%20Promise%20Games.pdf) |
| 0716 | [有限树宽函数的上下界与增长率](./growth-rate-zh/有限树宽函数的上下界与增长率.pdf) | [Numerical Bounds for Finite Bounded-Treewidth Graph Minor Functions and the Critical Buchholz Growth Level](./growth-rate-en/0716%20Numerical%20Bounds%20for%20Finite%20Bounded-Treewidth%20Graph%20Minor%20Functions%20and%20the%20Critical%20Buc.pdf) |
| 0718 | [有限树间隙嵌入函数的上下界与增长率](./growth-rate-zh/有限树间隙嵌入函数的上下界与增长率.pdf) | [Quantitative Growth of Internal Finite-Tree Gap-Embedding Functions and Descent-Recursive Upper Bounds Near the Takeuti Ordinal](./growth-rate-en/0718%20Quantitative%20Growth%20of%20Internal%20Finite-Tree%20Gap-Embedding%20Functions%20and%20Descent-Recursiv.pdf) |
| 0719 | [有限模型极值函数的增长率](./growth-rate-zh/有限模型极值函数的增长率.pdf) | [Growth of the Finite-Model Extremal Function](./growth-rate-en/0719%20Growth%20of%20the%20Finite-Model%20Extremal%20Function.pdf) |
| 0721 | [有限相邻Ramsey函数的上下界与增长率](./growth-rate-zh/有限相邻Ramsey函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Finite Adjacent Ramsey Numbers](./growth-rate-en/0721%20Exact%20Values%20and%20Fast-Growing%20Bounds%20for%20Finite%20Adjacent%20Ramsey%20Numbers.pdf) |
| 0722 | [有限相邻比较函数的增长率](./growth-rate-zh/有限相邻比较函数的增长率.pdf) | [Growth Rates of the Finite Adjacent Comparison Function](./growth-rate-en/0722%20Growth%20Rates%20of%20the%20Finite%20Adjacent%20Comparison%20Function.pdf) |
| 0723 | [有限着色证明函数的增长率](./growth-rate-zh/有限着色证明函数的增长率.pdf) | [Growth of the Finite-Coloring Proof Function](./growth-rate-en/0723%20Growth%20of%20the%20Finite-Coloring%20Proof%20Function.pdf) |
| 0727 | [有限网规模函数的增长率](./growth-rate-zh/有限网规模函数的增长率.pdf) | [Growth Rate of the Finite Net Size Function](./growth-rate-en/0727%20Growth%20Rate%20of%20the%20Finite%20Net%20Size%20Function.pdf) |
| 0728 | [有限词汉夫函数的增长率](./growth-rate-zh/有限词汉夫函数的增长率.pdf) | [Growth Rates of Finite-Word Hanf Functions](./growth-rate-en/0728%20Growth%20Rates%20of%20Finite-Word%20Hanf%20Functions.pdf) |
| 0729 | [有限贝蒂函数的增长率](./growth-rate-zh/有限贝蒂函数的增长率.pdf) | [Growth of the Finite Betti-Number Function](./growth-rate-en/0729%20Growth%20of%20the%20Finite%20Betti-Number%20Function.pdf) |
| 0730 | [有限跳跃极值函数的增长率](./growth-rate-zh/有限跳跃极值函数的增长率.pdf) | [The Growth Rate of the Finite-Jump Extremal Function](./growth-rate-en/0730%20The%20Growth%20Rate%20of%20the%20Finite-Jump%20Extremal%20Function.pdf) |
| 0732 | [有限递减分配函数的上下界与增长率](./growth-rate-zh/有限递减分配函数的上下界与增长率.pdf) | [Exact Values, Quantitative Bounds, and Proof-Theoretic Strength of the Finite Decreasing Assignment Function](./growth-rate-en/0732%20Exact%20Values%20Quantitative%20Bounds%20and%20Proof-Theoretic%20Strength%20of%20the%20Finite%20Decreasing%20A.pdf) |
| 0733 | [有限递增约减函数的上下界与增长率](./growth-rate-zh/有限递增约减函数的上下界与增长率.pdf) | [Bounds and Fast-Growing Hierarchy Classification of the Revised Finite Increasing Reducer Function](./growth-rate-en/0733%20Bounds%20and%20Fast-Growing%20Hierarchy%20Classification%20of%20the%20Revised%20Finite%20Increasing%20Reduce.pdf) |
| 0734 | [有限重写函数的增长率](./growth-rate-zh/有限重写函数的增长率.pdf) | [Growth Rates of the Finite Rewriting Function](./growth-rate-en/0734%20terms%20prefix%20strings%20each%20char%20a%20node%20binary.pdf) |
| 0737 | [末次鸣叫函数的增长率](./growth-rate-zh/末次鸣叫函数的增长率.pdf) | [Growth of the Last-Beep Function](./growth-rate-en/0737%20Growth%20of%20the%20Last-Beep%20Function.pdf) |
| 0738 | [条件矩阵函数的增长率](./growth-rate-zh/条件矩阵函数的增长率.pdf) | [The Growth Rate of the Conditional Matrix Function](./growth-rate-en/0738%20The%20Growth%20Rate%20of%20the%20Conditional%20Matrix%20Function.pdf) |
| 0739 | [极大低前驱函数的增长率](./growth-rate-zh/极大低前驱函数的增长率.pdf) | [Growth Rate of the Maximal Low-Predecessor Function](./growth-rate-en/0739%20Growth%20Rate%20of%20the%20Maximal%20Low-Predecessor%20Function.pdf) |
| 0740 | [极大因子函数不是快速增长函数](./growth-rate-zh/极大因子函数不是快速增长函数.pdf) | [Exact Values, Ramsey Reductions, and Fast-Growing Levels for Friedman's Maximal-Factor Functions](./growth-rate-en/0740%20Exact%20Values%20Ramsey%20Reductions%20and%20Fast-Growing%20Levels%20for%20Friedman%20s%20Maximal-Factor%20Fun.pdf) |
| 0741 | [极大游走函数的增长率](./growth-rate-zh/极大游走函数的增长率.pdf) | [Growth of the Maximal Walk Function](./growth-rate-en/0741%20Growth%20of%20the%20Maximal%20Walk%20Function.pdf) |
| 0742 | [极小标识函数的增长率](./growth-rate-zh/极小标识函数的增长率.pdf) | [Growth Rate of the Minimal-Marking Function](./growth-rate-en/0742%20Growth%20Rate%20of%20the%20Minimal-Marking%20Function.pdf) |
| 0743 | [极小标识范数函数的增长率](./growth-rate-zh/极小标识范数函数的增长率.pdf) | [Growth of the Minimal-Marking Norm Function](./growth-rate-en/0743%20Growth%20of%20the%20Minimal-Marking%20Norm%20Function.pdf) |
| 0745 | [析取分支证明函数的增长率](./growth-rate-zh/析取分支证明函数的增长率.pdf) | [Growth Rate of the Disjunctive Branch Proof Function](./growth-rate-en/0745%20Growth%20Rate%20of%20the%20Disjunctive%20Branch%20Proof%20Function.pdf) |
| 0746 | [析取择证明函数的增长率](./growth-rate-zh/析取择证明函数的增长率.pdf) | [Growth Rates of the Disjunctive Proof-Selection Function](./growth-rate-en/0746%20Growth%20Rates%20of%20the%20Disjunctive%20Proof-Selection%20Function.pdf) |
| 0747 | [标记Kruscal树定理的上下界与增长率](./growth-rate-zh/标记Kruscal树定理的上下界与增长率.pdf) | [The Exact Fast-Growing Level of the Kruskal Bad-Sequence Function with Finite Natural-Number Labels](./growth-rate-en/0747%20The%20Exact%20Fast-Growing%20Level%20of%20the%20Kruskal%20Bad-Sequence%20Function%20with%20Finite%20Natural-Nu.pdf) |
| 0748 | [标记孩子输出函数的增长率](./growth-rate-zh/标记孩子输出函数的增长率.pdf) | [Growth Rate of the Marked-Child Output Function](./growth-rate-en/0748%20Growth%20Rate%20of%20the%20Marked-Child%20Output%20Function.pdf) |
| 0751 | [栈式双语言函数的增长率](./growth-rate-zh/栈式双语言函数的增长率.pdf) | [Growth Rate of the Two Stack-Language Functions](./growth-rate-en/0751%20Growth%20Rate%20of%20the%20Two%20Stack-Language%20Functions.pdf) |
| 0753 | [树弱嵌入函数的上下界与增长率](./growth-rate-zh/树弱嵌入函数的上下界与增长率.pdf) | [Weak Tree Embeddings — Exact Small Values and Fast-Growing Bounds](./growth-rate-en/0753%20Weak%20Tree%20Embeddings%20Exact%20Small%20Values%20and%20Fast-Growing%20Bounds.pdf) |
| 0754 | [树时序量化函数的增长率](./growth-rate-zh/树时序量化函数的增长率.pdf) | [Growth Rate of the Tree Temporal Quantification Function](./growth-rate-en/0754%20Growth%20Rate%20of%20the%20Tree%20Temporal%20Quantification%20Function.pdf) |
| 0755 | [根式回归函数的增长率](./growth-rate-zh/根式回归函数的增长率.pdf) | [Growth of the Root-Regressive Function](./growth-rate-en/0755%20Growth%20of%20the%20Root-Regressive%20Function.pdf) |
| 0756 | [根式回归数函数的增长率](./growth-rate-zh/根式回归数函数的增长率.pdf) | [The Growth Rate of the Root-Bounded Regressive Ramsey Function](./growth-rate-en/0756%20The%20Growth%20Rate%20of%20the%20Root-Bounded%20Regressive%20Ramsey%20Function.pdf) |
| 0757 | [根式多项式不是快速增长函数](./growth-rate-zh/根式多项式不是快速增长函数.pdf) | [Exact Evaluation, Fast-Growing Hierarchy, and Proof-Theoretic Analysis of the Radical Polynomial Behavior Function](./growth-rate-en/0757%20Exact%20Evaluation%20Fast-Growing%20Hierarchy%20and%20Proof-Theoretic%20Analysis%20of%20the%20Radical%20Poly.pdf) |
| 0758 | [格点染色径函数的增长率](./growth-rate-zh/格点染色径函数的增长率.pdf) | [Growth Rates of the Lattice Coloring Radius Function](./growth-rate-en/0758%20Growth%20Rates%20of%20the%20Lattice%20Coloring%20Radius%20Function.pdf) |
| 0759 | [格点游走函数的上下界与增长率](./growth-rate-zh/格点游走函数的上下界与增长率.pdf) | [Exact Initial Values and Ackermann-Level Asymptotic Growth of the Lattice Self-Avoiding Walk Function](./growth-rate-en/0759%20Exact%20Initial%20Values%20and%20Ackermann-Level%20Asymptotic%20Growth%20of%20the%20Lattice%20Self-Avoiding%20.pdf) |
| 0767 | [模态类型数函数的增长率](./growth-rate-zh/模态类型数函数的增长率.pdf) | [Growth of the Modal Type-Count Function](./growth-rate-en/0767%20Growth%20of%20the%20Modal%20Type-Count%20Function.pdf) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0768–0951（100 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0768 | [模拟极值函数的增长率](./growth-rate-zh/模拟极值函数的增长率.pdf) | [The Growth Rate of the Simulation Extremum Function](./growth-rate-en/0768%20The%20Growth%20Rate%20of%20the%20Simulation%20Extremum%20Function.pdf) |
| 0769 | [模板统一见证函数的增长率](./growth-rate-zh/模板统一见证函数的增长率.pdf) | [Growth Rate of the Uniform Template Witness Function](./growth-rate-en/0769%20Growth%20Rate%20of%20the%20Uniform%20Template%20Witness%20Function.pdf) |
| 0770 | [次数反链长度函数的增长率](./growth-rate-zh/次数反链长度函数的增长率.pdf) | [Growth Rates of the Degree-Bounded Antichain Length Function](./growth-rate-en/0770%20Growth%20Rates%20of%20the%20Degree-Bounded%20Antichain%20Length%20Function.pdf) |
| 0771 | [正切块函数的上下界与增长率](./growth-rate-zh/正切块函数的上下界与增长率.pdf) | [Exact Values and Fast-Growing Bounds for Friedman's Tangent Block Function](./growth-rate-en/0771%20Exact%20Values%20and%20Fast-Growing%20Bounds%20for%20Friedman%20s%20Tangent%20Block%20Function.pdf) |
| 0776 | [正多边形嵌入函数的上下界与增长率](./growth-rate-zh/正多边形嵌入函数的上下界与增长率.pdf) | [Numerical Bounds and Fast-Growing Levels for Regular-Polygon Embedding Functions](./growth-rate-en/0776%20Numerical%20Bounds%20and%20Fast-Growing%20Levels%20for%20Regular-Polygon%20Embedding%20Functions.pdf) |
| 0779 | [正弦原理函数不是快速增长的函数](./growth-rate-zh/正弦原理函数不是快速增长的函数.pdf) | [Quantitative Analysis of Friedman’s Sine Principle and the Riemann Zeta Function](./growth-rate-en/0779%20Quantitative%20Analysis%20of%20Friedman%20s%20Sine%20Principle%20and%20the%20Riemann%20Zeta%20Function.pdf) |
| 0781 | [正整解极值函数的增长率](./growth-rate-zh/正整解极值函数的增长率.pdf) | [Growth Rate of the Positive-Integer Solution Extremum Functions](./growth-rate-en/0781%20Growth%20Rate%20of%20the%20Positive-Integer%20Solution%20Extremum%20Functions.pdf) |
| 0782 | [正规不等式组函数的增长率](./growth-rate-zh/正规不等式组函数的增长率.pdf) | [Growth Rates of the Regular Inequality-System Function](./growth-rate-en/0782%20Growth%20Rates%20of%20the%20Regular%20Inequality-System%20Function.pdf) |
| 0784 | [正规归约步函数的增长率](./growth-rate-zh/正规归约步函数的增长率.pdf) | [Growth Rate of the Normal-Reduction Step Function](./growth-rate-en/0784%20Growth%20Rate%20of%20the%20Normal-Reduction%20Step%20Function.pdf) |
| 0785 | [正词水螅函数的增长率](./growth-rate-zh/正词水螅函数的增长率.pdf) | [Growth of the Positive-Word Hydra Function](./growth-rate-en/0785%20Growth%20of%20the%20Positive-Word%20Hydra%20Function.pdf) |
| 0786 | [正词蛇寿命函数的增长率](./growth-rate-zh/正词蛇寿命函数的增长率.pdf) | [The Growth Rate of the Positive-Word Hydra Lifetime Function](./growth-rate-en/0786%20The%20Growth%20Rate%20of%20the%20Positive-Word%20Hydra%20Lifetime%20Function.pdf) |
| 0789 | [求值回升函数的增长率](./growth-rate-zh/求值回升函数的增长率.pdf) | [Growth of the Evaluation Rebound Function](./growth-rate-en/0789%20Growth%20of%20the%20Evaluation%20Rebound%20Function.pdf) |
| 0791 | [沙堆半径函数的增长率](./growth-rate-zh/沙堆半径函数的增长率.pdf) | [Growth of the Sandpile Radius Function](./growth-rate-en/0791%20Growth%20of%20the%20Sandpile%20Radius%20Function.pdf) |
| 0794 | [流水计数函数的增长率](./growth-rate-zh/流水计数函数的增长率.pdf) | [Growth Rates of Waterfall Counting Functions](./growth-rate-en/0794%20Growth%20Rates%20of%20Waterfall%20Counting%20Functions.pdf) |
| 0795 | [消切峰值顶点函数的增长率](./growth-rate-zh/消切峰值顶点函数的增长率.pdf) | [Growth Rate of the Cut-Elimination Peak Vertex Function](./growth-rate-en/0795%20Growth%20Rate%20of%20the%20Cut-Elimination%20Peak%20Vertex%20Function.pdf) |
| 0797 | [消零次数函数的增长率](./growth-rate-zh/消零次数函数的增长率.pdf) | [Growth of the Zero-Elimination Degree Function](./growth-rate-en/0797%20Growth%20of%20the%20Zero-Elimination%20Degree%20Function.pdf) |
| 0799 | [混合归纳类函数的增长率](./growth-rate-zh/混合归纳类函数的增长率.pdf) | [Growth Rate of the Mixed Induction Function Classes](./growth-rate-en/0799%20Growth%20Rate%20of%20the%20Mixed%20Induction%20Function%20Classes.pdf) |
| 0800 | [温和跨度界函数的增长率](./growth-rate-zh/温和跨度界函数的增长率.pdf) | [Growth Rates of the Tame Span Bound Function](./growth-rate-en/0800%20Growth%20Rates%20of%20the%20Tame%20Span%20Bound%20Function.pdf) |
| 0801 | [点集反向匹配函数的增长率](./growth-rate-zh/点集反向匹配函数的增长率.pdf) | [Growth Rate of the Reverse Point-Set Matching Function](./growth-rate-en/0801%20Growth%20Rate%20of%20the%20Reverse%20Point-Set%20Matching%20Function.pdf) |
| 0802 | [点集反配函数的增长率](./growth-rate-zh/点集反配函数的增长率.pdf) | [Growth Rate of the Point-Set Minoring Function](./growth-rate-en/0802%20Growth%20Rate%20of%20the%20Point-Set%20Minoring%20Function.pdf) |
| 0803 | [点集向上匹配函数的增长率](./growth-rate-zh/点集向上匹配函数的增长率.pdf) | [Growth of the Finite Point-Set Majoring Function](./growth-rate-en/0803%20Growth%20of%20the%20Finite%20Point-Set%20Majoring%20Function.pdf) |
| 0804 | [点集正配函数的增长率](./growth-rate-zh/点集正配函数的增长率.pdf) | [Growth Rate of the Point-Set Majoring Function](./growth-rate-en/0804%20Growth%20Rate%20of%20the%20Point-Set%20Majoring%20Function.pdf) |
| 0805 | [热门公差函数的增长率](./growth-rate-zh/热门公差函数的增长率.pdf) | [Growth Rate of the Popular Difference Function](./growth-rate-en/0805%20Growth%20Rate%20of%20the%20Popular%20Difference%20Function.pdf) |
| 0807 | [燃烧数f(4) f(5)的取值](./growth-rate-zh/燃烧数f%284%29%20f%285%29的取值.pdf) | [Estimates for the Burning Function at the Integers 4 and 5](./growth-rate-en/0807%20Estimates%20for%20the%20Burning%20Function%20at%20the%20Integers%204%20and%205.pdf) |
| 0808 | [特定有限树函数上下界与增长率](./growth-rate-zh/特定有限树函数上下界与增长率.pdf) | [Exact Counts, Knuth Up-Arrow Bounds, and the Fast-Growing Hierarchy for Friedman's Specific Finite Ordered Trees](./growth-rate-en/0808%20Exact%20Counts%20Knuth%20Up-Arrow%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20for%20Friedman%20s%20Specifi.pdf) |
| 0809 | [特征集阶函数的增长率](./growth-rate-zh/特征集阶函数的增长率.pdf) | [Growth of the Characteristic-Set Order Function](./growth-rate-en/0809%20Growth%20of%20the%20Characteristic-Set%20Order%20Function.pdf) |
| 0810 | [特殊辫战斗函数的增长率](./growth-rate-zh/特殊辫战斗函数的增长率.pdf) | [Growth Rate of the Special Braid Battle Function](./growth-rate-en/0810%20Growth%20Rate%20of%20the%20Special%20Braid%20Battle%20Function.pdf) |
| 0811 | [独立支撑函数的增长率](./growth-rate-zh/独立支撑函数的增长率.pdf) | [Growth Rate of the Independent Support Function](./growth-rate-en/0811%20Growth%20Rate%20of%20the%20Independent%20Support%20Function.pdf) |
| 0813 | [球面延拓函数的增长率](./growth-rate-zh/球面延拓函数的增长率.pdf) | [Growth Rate of the Sphere Extension Function](./growth-rate-en/0813%20Growth%20Rate%20of%20the%20Sphere%20Extension%20Function.pdf) |
| 0815 | [理想坏序函数的增长率](./growth-rate-zh/理想坏序函数的增长率.pdf) | [Growth of the Ideal Bad-Sequence Function](./growth-rate-en/0815%20Growth%20of%20the%20Ideal%20Bad-Sequence%20Function.pdf) |
| 0816 | [理想扩张函数的增长率](./growth-rate-zh/理想扩张函数的增长率.pdf) | [Growth Rate of the Ideal Expansion Function](./growth-rate-en/0816%20Growth%20Rate%20of%20the%20Ideal%20Expansion%20Function.pdf) |
| 0817 | [理解不动点函数的增长率](./growth-rate-zh/理解不动点函数的增长率.pdf) | [Growth Rate of the Comprehension Fixed-Point Functions](./growth-rate-en/0817%20Growth%20Rate%20of%20the%20Comprehension%20Fixed-Point%20Functions.pdf) |
| 0833 | [相容序列函数的上下界与增长率](./growth-rate-zh/相容序列函数的上下界与增长率.pdf) | [Parameter Envelopes for Friedman's Compatible Sequences](./growth-rate-en/0833%20Parameter%20Envelopes%20for%20Friedman%20s%20Compatible%20Sequences.pdf) |
| 0834 | [相对停机极值函数的增长率](./growth-rate-zh/相对停机极值函数的增长率.pdf) | [Growth Rate of the Relative Halting Maximum](./growth-rate-en/0834%20Growth%20Rate%20of%20the%20Relative%20Halting%20Maximum.pdf) |
| 0839 | [相邻向量函数的增长率](./growth-rate-zh/相邻向量函数的增长率.pdf) | [Growth of the Adjacent-Vector Function](./growth-rate-en/0839%20Growth%20of%20the%20Adjacent-Vector%20Function.pdf) |
| 0840 | [相邻着色阈值函数的增长率](./growth-rate-zh/相邻着色阈值函数的增长率.pdf) | [Growth Rate of the Adjacent Coloring Threshold Function](./growth-rate-en/0840%20Growth%20Rate%20of%20the%20Adjacent%20Coloring%20Threshold%20Function.pdf) |
| 0841 | [相邻逻辑判函数的增长率](./growth-rate-zh/相邻逻辑判函数的增长率.pdf) | [Growth Rate of the Adjacent-Logic Decision Function](./growth-rate-en/0841%20Growth%20Rate%20of%20the%20Adjacent-Logic%20Decision%20Function.pdf) |
| 0856 | [真正的燃烧函数](./growth-rate-zh/真正的燃烧函数.pdf) | [The Exact Distance to the Next Fusible Number](./growth-rate-en/0856%20The%20Exact%20Distance%20to%20the%20Next%20Fusible%20Number.pdf) |
| 0857 | [着色慢证明函数的增长率](./growth-rate-zh/着色慢证明函数的增长率.pdf) | [Growth of the Coloring Slow-Proof Functions](./growth-rate-en/0857%20Growth%20of%20the%20Coloring%20Slow-Proof%20Functions.pdf) |
| 0859 | [着色独立性函数的上下界与增长率](./growth-rate-zh/着色独立性函数的上下界与增长率.pdf) | [Finite Values and Fast-Growing Levels of Friedman's Three Coloring Independence Threshold Functions](./growth-rate-en/0859%20Finite%20Values%20and%20Fast-Growing%20Levels%20of%20Friedman%20s%20Three%20Coloring%20Independence%20Threshol.pdf) |
| 0860 | [矩形铺砖面积函数的增长率](./growth-rate-zh/矩形铺砖面积函数的增长率.pdf) | [Growth Rates of the Rectangular Tiling Area Function](./growth-rate-en/0860%20cover%20the%20k%20by%20k%20corner%20with%20disjoint%20whole%20pieces%20in%20quadrant%20can%20go%20outside%20window.pdf) |
| 0861 | [短博弈值数函数的增长率](./growth-rate-zh/短博弈值数函数的增长率.pdf) | [Growth Rate of the Counting Function for Short Game Values](./growth-rate-en/0861%20Growth%20Rate%20of%20the%20Counting%20Function%20for%20Short%20Game%20Values.pdf) |
| 0862 | [短证停机输出函数的增长率](./growth-rate-zh/短证停机输出函数的增长率.pdf) | [The Growth Rate of the Largest Output under Short Halting Proofs](./growth-rate-en/0862%20The%20Growth%20Rate%20of%20the%20Largest%20Output%20under%20Short%20Halting%20Proofs.pdf) |
| 0863 | [短证见证界函数的增长率](./growth-rate-zh/短证见证界函数的增长率.pdf) | [Growth of the Short-Proof Witness-Bound Function](./growth-rate-en/0863%20Growth%20of%20the%20Short-Proof%20Witness-Bound%20Function.pdf) |
| 0865 | [破律词长函数的增长率](./growth-rate-zh/破律词长函数的增长率.pdf) | [Growth of the Law-Breaking Word-Length Function](./growth-rate-en/0865%20Growth%20of%20the%20Law-Breaking%20Word-Length%20Function.pdf) |
| 0866 | [神话树的上下界和增长率](./growth-rate-zh/神话树的上下界和增长率.pdf) | [Friedman’s Mythical Trees — Exact Values, Exponent-Tower Bounds, and the Fast-Growing Hierarchy](./growth-rate-en/0866%20W%204%203%20D%201%202%20D-1%20-2%20symbolic%20only.pdf) |
| 0868 | [禁升子列函数的增长率](./growth-rate-zh/禁升子列函数的增长率.pdf) | [The Growth Rate of the Forbidden Increasing Subsequence Function](./growth-rate-en/0868%20The%20Growth%20Rate%20of%20the%20Forbidden%20Increasing%20Subsequence%20Function.pdf) |
| 0871 | [禁长增链函数的增长率](./growth-rate-zh/禁长增链函数的增长率.pdf) | [Growth of the Function Forbidding Long Increasing Chains](./growth-rate-en/0871%20Growth%20of%20the%20Function%20Forbidding%20Long%20Increasing%20Chains.pdf) |
| 0872 | [秩覆盖半径函数的增长率](./growth-rate-zh/秩覆盖半径函数的增长率.pdf) | [Growth Rates of the Rank-Cover Radius Function](./growth-rate-en/0872%20Growth%20Rates%20of%20the%20Rank-Cover%20Radius%20Function.pdf) |
| 0873 | [移位同值界函数的增长率](./growth-rate-zh/移位同值界函数的增长率.pdf) | [Growth Rate of the Equal-Value Shift Bound](./growth-rate-en/0873%20Growth%20Rate%20of%20the%20Equal-Value%20Shift%20Bound.pdf) |
| 0874 | [移位图三染函数的增长率](./growth-rate-zh/移位图三染函数的增长率.pdf) | [The Growth Rate of the Three-Colorability Threshold for Shift Graphs](./growth-rate-en/0874%20The%20Growth%20Rate%20of%20the%20Three-Colorability%20Threshold%20for%20Shift%20Graphs.pdf) |
| 0875 | [移位生成径函数的增长率](./growth-rate-zh/移位生成径函数的增长率.pdf) | [Growth of the Shift Coding-Radius Function](./growth-rate-en/0875%20Growth%20of%20the%20Shift%20Coding-Radius%20Function.pdf) |
| 0876 | [移位素数深函数的增长率](./growth-rate-zh/移位素数深函数的增长率.pdf) | [Growth Rate of the Shifted-Prime Factorization Depth Function](./growth-rate-en/0876%20Growth%20Rate%20of%20the%20Shifted-Prime%20Factorization%20Depth%20Function.pdf) |
| 0877 | [稀疏正则函数的增长率](./growth-rate-zh/稀疏正则函数的增长率.pdf) | [Growth of the Sparse Regularity Function](./growth-rate-en/0877%20Growth%20of%20the%20Sparse%20Regularity%20Function.pdf) |
| 0878 | [稳定序函数的上下界与增长率](./growth-rate-zh/稳定序函数的上下界与增长率.pdf) | [Idempotence Obstruction, Coordinate-Closure Revision, and Growth Rates of Stable Order Functions](./growth-rate-en/0878%20Idempotence%20Obstruction%20Coordinate-Closure%20Revision%20and%20Growth%20Rates%20of%20Stable%20Order%20Fun.pdf) |
| 0879 | [竞赛图反例函数的增长率](./growth-rate-zh/竞赛图反例函数的增长率.pdf) | [Growth of the Tournament Counterexample Function](./growth-rate-en/0879%20Growth%20of%20the%20Tournament%20Counterexample%20Function.pdf) |
| 0880 | [端齐次性组合原理的上下界与增长率](./growth-rate-zh/端齐次性组合原理的上下界与增长率.pdf) | [The End-Homogeneity Function — Finite Bounds and Ordinal Analysis](./growth-rate-en/0880%20The%20End-Homogeneity%20Function%20Finite%20Bounds%20and%20Ordinal%20Analysis.pdf) |
| 0881 | [符号内核函数的增长率](./growth-rate-zh/符号内核函数的增长率.pdf) | [Growth of the Symbolic Kernel Function](./growth-rate-en/0881%20Growth%20of%20the%20Symbolic%20Kernel%20Function.pdf) |
| 0882 | [第三同调阶函数的增长率](./growth-rate-zh/第三同调阶函数的增长率.pdf) | [Growth Rate of the Third Homology Order Function](./growth-rate-en/0882%20Growth%20Rate%20of%20the%20Third%20Homology%20Order%20Function.pdf) |
| 0884 | [等大正则块函数的增长率](./growth-rate-zh/等大正则块函数的增长率.pdf) | [Growth Rates of the Equitable Regular Partition Function](./growth-rate-en/0884%20Growth%20Rates%20of%20the%20Equitable%20Regular%20Partition%20Function.pdf) |
| 0887 | [算术描述极值函数的增长率](./growth-rate-zh/算术描述极值函数的增长率.pdf) | [Growth of the Arithmetic Description Extremum Functions](./growth-rate-en/0887%20Growth%20of%20the%20Arithmetic%20Description%20Extremum%20Functions.pdf) |
| 0889 | [算术正则度函数的增长率](./growth-rate-zh/算术正则度函数的增长率.pdf) | [Growth of the Arithmetic Regularity Function](./growth-rate-en/0889%20Growth%20of%20the%20Arithmetic%20Regularity%20Function.pdf) |
| 0890 | [算术移除率函数的增长率](./growth-rate-zh/算术移除率函数的增长率.pdf) | [Growth Rates of the Arithmetic Removal Rate Function](./growth-rate-en/0890%20Growth%20Rates%20of%20the%20Arithmetic%20Removal%20Rate%20Function.pdf) |
| 0892 | [类型项归约长记号](./growth-rate-zh/类型项归约长记号.pdf) | [Notation for Reduction Lengths of Typed Terms](./growth-rate-en/0892%20Notation%20for%20Reduction%20Lengths%20of%20Typed%20Terms.pdf) |
| 0893 | [类型项换算函数的增长率](./growth-rate-zh/类型项换算函数的增长率.pdf) | [Growth of the Typed-Term Conversion Function](./growth-rate-en/0893%20Growth%20of%20the%20Typed-Term%20Conversion%20Function.pdf) |
| 0895 | [系数下降长度函数的增长率](./growth-rate-zh/系数下降长度函数的增长率.pdf) | [Growth of the Coefficient-Controlled Descent Length Function](./growth-rate-en/0895%20Growth%20of%20the%20Coefficient-Controlled%20Descent%20Length%20Function.pdf) |
| 0896 | [系数受限下降函数的增长率](./growth-rate-zh/系数受限下降函数的增长率.pdf) | [Growth of the Coefficient-Bounded Descent Function](./growth-rate-en/0896%201%20Problem%20Definition%20and%20Main%20Results.pdf) |
| 0897 | [系统可定义类函数的增长率](./growth-rate-zh/系统可定义类函数的增长率.pdf) | [Growth of the Function Classes Definable in Gödel's System](./growth-rate-en/0897%20Growth%20of%20the%20Function%20Classes%20Definable%20in%20G%20del%20s%20System.pdf) |
| 0898 | [系统归约长度函数的增长率](./growth-rate-zh/系统归约长度函数的增长率.pdf) | [The Growth Rate of the Reduction-Length Function for System T](./growth-rate-en/0898%20The%20Growth%20Rate%20of%20the%20Reduction-Length%20Function%20for%20System%20T.pdf) |
| 0899 | [系统数值最大函数的增长率](./growth-rate-zh/系统数值最大函数的增长率.pdf) | [Growth of the System Value-Maximum Function](./growth-rate-en/0899%20Growth%20of%20the%20System%20Value-Maximum%20Function.pdf) |
| 0900 | [素剖分极距函数的增长率](./growth-rate-zh/素剖分极距函数的增长率.pdf) | [The Growth of the Extremal Distance Function for Prime Triangulations](./growth-rate-en/0900%20The%20Growth%20of%20the%20Extremal%20Distance%20Function%20for%20Prime%20Triangulations.pdf) |
| 0901 | [素因子下降函数的增长率](./growth-rate-zh/素因子下降函数的增长率.pdf) | [Growth of the Prime-Factor Descent Function](./growth-rate-en/0901%20Growth%20of%20the%20Prime-Factor%20Descent%20Function.pdf) |
| 0902 | [素因子深度函数的增长率](./growth-rate-zh/素因子深度函数的增长率.pdf) | [Growth of the Prime Factorization Depth Function](./growth-rate-en/0902%201%20Definitions%20and%20Exact%20Values%20for%20All%20Parameters.pdf) |
| 0903 | [素数同余链函数的增长率](./growth-rate-zh/素数同余链函数的增长率.pdf) | [Growth of the Prime Congruence Chain Function](./growth-rate-en/0903%20Growth%20of%20the%20Prime%20Congruence%20Chain%20Function.pdf) |
| 0905 | [素积下降链函数的增长率](./growth-rate-zh/素积下降链函数的增长率.pdf) | [Growth of the Prime-Product Descent Function](./growth-rate-en/0905%20Growth%20of%20the%20Prime-Product%20Descent%20Function.pdf) |
| 0907 | [纠缠维数函数的增长率](./growth-rate-zh/纠缠维数函数的增长率.pdf) | [Growth of the Entanglement Dimension Function](./growth-rate-en/0907%20Growth%20of%20the%20Entanglement%20Dimension%20Function.pdf) |
| 0908 | [红宝石整数函数的增长率](./growth-rate-zh/红宝石整数函数的增长率.pdf) | [Growth of the Ruby Integer Output Function](./growth-rate-en/0908%201%20The%20Original%20Problem%20and%20Specification%20of%20the%20Model.pdf) |
| 0912 | [纯函数演算函数的增长率](./growth-rate-zh/纯函数演算函数的增长率.pdf) | [The Growth of Extremal Functions for Pure Functional Programs](./growth-rate-en/0912%20The%20Growth%20of%20Extremal%20Functions%20for%20Pure%20Functional%20Programs.pdf) |
| 0914 | [纸带头反向函数的增长率](./growth-rate-zh/纸带头反向函数的增长率.pdf) | [Growth of the Tape-Head Reversal Function](./growth-rate-en/0914%201%20Definitions%20and%20Main%20Results.pdf) |
| 0915 | [纸带清空函数的增长率](./growth-rate-zh/纸带清空函数的增长率.pdf) | [Growth of the Blanking Beaver Function](./growth-rate-en/0915%20Growth%20of%20the%20Blanking%20Beaver%20Function.pdf) |
| 0916 | [线性性质函数的上下界与增长率](./growth-rate-zh/线性性质函数的上下界与增长率.pdf) | [The Growth Rate of the Linear-Property Function Lin(n)](./growth-rate-en/0916%20The%20Growth%20Rate%20of%20the%20Linear-Property%20Function%20operatorname%20Lin%20n.pdf) |
| 0917 | [线性配置反例函数的增长率](./growth-rate-zh/线性配置反例函数的增长率.pdf) | [Growth of the Linear-Configuration Counterexample Function](./growth-rate-en/0917%20Growth%20of%20the%20Linear-Configuration%20Counterexample%20Function.pdf) |
| 0918 | [线段嵌入函数的上下界与增长率](./growth-rate-zh/线段嵌入函数的上下界与增长率.pdf) | [Finite Values of the Line-Segment Embedding Function LF and Its Fast-Growing Hierarchy Analysis](./growth-rate-en/0918%20Finite%20Values%20of%20the%20Line-Segment%20Embedding%20Function%20LF%20and%20Its%20Fast-Growing%20Hierarchy%20A.pdf) |
| 0920 | [组合子正规形函数的增长率](./growth-rate-zh/组合子正规形函数的增长率.pdf) | [Growth of the Combinator Normal-Form Function](./growth-rate-en/0920%201%20Exact%20Definition%20of%20the%20Problem.pdf) |
| 0921 | [组合直线数函数的增长率](./growth-rate-zh/组合直线数函数的增长率.pdf) | [Growth of the Hales–Jewett Number Function](./growth-rate-en/0921%20Growth%20of%20the%20Hales%20Jewett%20Number%20Function.pdf) |
| 0922 | [组合良基性原理的上下界与增长率](./growth-rate-zh/组合良基性原理的上下界与增长率.pdf) | [Quantitative Analysis of the Combinatorial Well-Foundedness Principle](./growth-rate-en/0922%20Quantitative%20Analysis%20of%20the%20Combinatorial%20Well-Foundedness%20Principle.pdf) |
| 0923 | [终止代入编码函数的增长率](./growth-rate-zh/终止代入编码函数的增长率.pdf) | [Growth of the Terminal Substitution Code Function](./growth-rate-en/0923%20Growth%20of%20the%20Terminal%20Substitution%20Code%20Function.pdf) |
| 0924 | [经典停机步函数的增长率](./growth-rate-zh/经典停机步函数的增长率.pdf) | [The Growth of the Classical Busy Beaver Running-Time Function](./growth-rate-en/0924%20The%20Growth%20of%20the%20Classical%20Busy%20Beaver%20Running-Time%20Function.pdf) |
| 0926 | [编码字母函数的增长率](./growth-rate-zh/编码字母函数的增长率.pdf) | [Growth of the Network-Coding Alphabet-Size Function](./growth-rate-en/0926%201%20The%20Object%20of%20Study%20and%20Main%20Results.pdf) |
| 0931 | [群填充空间函数的增长率](./growth-rate-zh/群填充空间函数的增长率.pdf) | [Growth of the Group Filling Space Function](./growth-rate-en/0931%20Growth%20of%20the%20Group%20Filling%20Space%20Function.pdf) |
| 0932 | [翻转函数的上下界与增长率](./growth-rate-zh/翻转函数的上下界与增长率.pdf) | [The Flipping Function — Exact Initial Values, Ordinal Bounds, and Fast Growth at Level ε₀](./growth-rate-en/0932%201%20Problem%20Conventions%20and%20Main%20Results.pdf) |
| 0933 | [能量群阶函数的增长率](./growth-rate-zh/能量群阶函数的增长率.pdf) | [Growth of the Additive-Energy Group-Order Function](./growth-rate-en/0933%20Growth%20of%20the%20Additive-Energy%20Group-Order%20Function.pdf) |
| 0934 | [脚本大整数函数的增长率](./growth-rate-zh/脚本大整数函数的增长率.pdf) | [The Growth Rate of the Script Big-Integer Function](./growth-rate-en/0934%20The%20Growth%20Rate%20of%20the%20Script%20Big-Integer%20Function.pdf) |
| 0938 | [自定界程序函数的增长率](./growth-rate-zh/自定界程序函数的增长率.pdf) | [Growth of the Self-Delimiting Program Function](./growth-rate-en/0938%201%20Problem%20Definition%20and%20Main%20Results.pdf) |
| 0942 | [自然数集有限分布函数的上下界与增长率](./growth-rate-zh/自然数集有限分布函数的上下界与增长率.pdf) | [Friedman's Finite Distribution Functions on Sets of Natural Numbers](./growth-rate-en/0942%20Friedman%20s%20Finite%20Distribution%20Functions%20on%20Sets%20of%20Natural%20Numbers.pdf) |
| 0945 | [良基组合子函数的增长率](./growth-rate-zh/良基组合子函数的增长率.pdf) | [Growth of the Well-Founded Combinator Function](./growth-rate-en/0945%20Growth%20of%20the%20Well-Founded%20Combinator%20Function.pdf) |
| 0946 | [良拟序组合类的上下界与增长率](./growth-rate-zh/良拟序组合类的上下界与增长率.pdf) | [Controlled Bad Sequences in Well-Quasi-Ordered Combinatorial Classes and the Fast-Growing Hierarchy](./growth-rate-en/0946%20Controlled%20Bad%20Sequences%20in%20Well-Quasi-Ordered%20Combinatorial%20Classes%20and%20the%20Fast-Growin.pdf) |
| 0947 | [范数后继计数函数的增长率](./growth-rate-zh/范数后继计数函数的增长率.pdf) | [Growth of the Norm Successor-Counting Function](./growth-rate-en/0947%20Growth%20of%20the%20Norm%20Successor-Counting%20Function.pdf) |
| 0948 | [葛立恒问题下界](./growth-rate-zh/葛立恒问题下界.pdf) | [A Nine-Level Exponential-Tower Upper Bound for Graham's Hypercube Problem](./growth-rate-en/0948%20A%20Nine-Level%20Exponential-Tower%20Upper%20Bound%20for%20Graham%20s%20Hypercube%20Problem.pdf) |
| 0951 | [蛇群填充面积函数的增长率](./growth-rate-zh/蛇群填充面积函数的增长率.pdf) | [Growth of the Hydra Group Filling-Area Function](./growth-rate-en/0951%20Growth%20of%20the%20Hydra%20Group%20Filling-Area%20Function.pdf) |

</details>

<details>
<summary>函数值、上下界与增长率 · 0952–1162（99 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0952 | [蛇群子群畸变函数的增长率](./growth-rate-zh/蛇群子群畸变函数的增长率.pdf) | [The Growth Rate of Subgroup Distortion in Hydra Groups](./growth-rate-en/0952%20The%20Growth%20Rate%20of%20Subgroup%20Distortion%20in%20Hydra%20Groups.pdf) |
| 0953 | [蟒蛇大整数函数的增长率](./growth-rate-zh/蟒蛇大整数函数的增长率.pdf) | [Growth of the Python Large-Integer Function](./growth-rate-en/0953%20Growth%20of%20the%20Python%20Large-Integer%20Function.pdf) |
| 0954 | [衔尾蛇换底记号](./growth-rate-zh/衔尾蛇换底记号.pdf) | [Ouroboros Base-Change Notation](./growth-rate-en/0954%20Ouroboros%20Base-Change%20Notation.pdf) |
| 0956 | [装置延迟极值函数的增长率](./growth-rate-zh/装置延迟极值函数的增长率.pdf) | [Growth of the Device-Delay Extremal Function](./growth-rate-en/0956%201%20The%20Problem%20and%20the%20Limits%20of%20Each%20Model.pdf) |
| 0957 | [规范着色阈值函数的增长率](./growth-rate-zh/规范着色阈值函数的增长率.pdf) | [Growth of the Canonical Coloring Threshold Function](./growth-rate-en/0957%20Growth%20of%20the%20Canonical%20Coloring%20Threshold%20Function.pdf) |
| 0958 | [规范稠密函数的上下界与增长率](./growth-rate-zh/规范稠密函数的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and ε₀-Level Growth of the Canonical Density Function CD(n,a)](./growth-rate-en/0958%20Exact%20Values%20Explicit%20Bounds%20and%20varepsilon%200%20-Level%20Growth%20of%20the%20Canonical%20Density%20Fun.pdf) |
| 0959 | [角零乘积长度函数的增长率](./growth-rate-zh/角零乘积长度函数的增长率.pdf) | [Growth of the Zero-in-the-Corner Product Length Function](./growth-rate-en/0959%20Growth%20of%20the%20Zero-in-the-Corner%20Product%20Length%20Function.pdf) |
| 0961 | [计数脚本计时函数的增长率](./growth-rate-zh/计数脚本计时函数的增长率.pdf) | [Growth of the CounterScript Timing Function](./growth-rate-en/0961%20Growth%20of%20the%20CounterScript%20Timing%20Function.pdf) |
| 0965 | [访格空间函数的增长率](./growth-rate-zh/访格空间函数的增长率.pdf) | [Growth of the Visited-Cell Space Function](./growth-rate-en/0965%20Growth%20of%20the%20Visited-Cell%20Space%20Function.pdf) |
| 0966 | [证明加速界函数的增长率](./growth-rate-zh/证明加速界函数的增长率.pdf) | [The Growth of the Proof-Speedup Bound Function](./growth-rate-en/0966%20The%20Growth%20of%20the%20Proof-Speedup%20Bound%20Function.pdf) |
| 0969 | [词列嵌入长函数的增长率](./growth-rate-zh/词列嵌入长函数的增长率.pdf) | [Growth of the Word-List Embedding Length Function](./growth-rate-en/0969%20Growth%20of%20the%20Word-List%20Embedding%20Length%20Function.pdf) |
| 0970 | [词列顺序嵌入函数的增长率](./growth-rate-zh/词列顺序嵌入函数的增长率.pdf) | [The Growth Rate of the Ordered Word-List Embedding Function](./growth-rate-en/0970%20The%20Growth%20Rate%20of%20the%20Ordered%20Word-List%20Embedding%20Function.pdf) |
| 0971 | [词族单射匹配函数的增长率](./growth-rate-zh/词族单射匹配函数的增长率.pdf) | [Growth of the Injective Word-Family Matching Function](./growth-rate-en/0971%20Growth%20of%20the%20Injective%20Word-Family%20Matching%20Function.pdf) |
| 0972 | [词球嵌商函数的增长率](./growth-rate-zh/词球嵌商函数的增长率.pdf) | [The Growth of the Finite-Quotient Word-Ball Embedding Function](./growth-rate-en/0972%20The%20Growth%20of%20the%20Finite-Quotient%20Word-Ball%20Embedding%20Function.pdf) |
| 0973 | [词长峰值函数的增长率](./growth-rate-zh/词长峰值函数的增长率.pdf) | [Growth of the Word-Length Peak Function](./growth-rate-en/0973%20Growth%20of%20the%20Word-Length%20Peak%20Function.pdf) |
| 0974 | [词集嵌入长函数的增长率](./growth-rate-zh/词集嵌入长函数的增长率.pdf) | [Growth of the Word-Set Embedding Length Function](./growth-rate-en/0974%202%2011%2010%2010%2010.pdf) |
| 0975 | [诱导图移除函数的增长率](./growth-rate-zh/诱导图移除函数的增长率.pdf) | [Growth Rate of the Induced Graph Removal Function](./growth-rate-en/0975%20Growth%20Rate%20of%20the%20Induced%20Graph%20Removal%20Function.pdf) |
| 0976 | [谱隙倒数函数的增长率](./growth-rate-zh/谱隙倒数函数的增长率.pdf) | [The Growth Rate of the Reciprocal Spectral-Gap Function](./growth-rate-en/0976%20The%20Growth%20Rate%20of%20the%20Reciprocal%20Spectral-Gap%20Function.pdf) |
| 0977 | [象限纤维计数函数的增长率](./growth-rate-zh/象限纤维计数函数的增长率.pdf) | [Growth of the Orthant Fiber Counting Function](./growth-rate-en/0977%20Growth%20of%20the%20Orthant%20Fiber%20Counting%20Function.pdf) |
| 0978 | [贪心团序列函数的上下界与增长率](./growth-rate-zh/贪心团序列函数的上下界与增长率.pdf) | [Degeneration, Repair, and SRP/HUGE-Level Growth for Greedy Clique Sequences](./growth-rate-en/0978%20Degeneration%20Repair%20and%20SRP%20HUGE-Level%20Growth%20for%20Greedy%20Clique%20Sequences.pdf) |
| 0979 | [贪心构造函数的上下界与增长率](./growth-rate-zh/贪心构造函数的上下界与增长率.pdf) | [Friedman's Greedy Construction Functions](./growth-rate-en/0979%20Friedman%20s%20Greedy%20Construction%20Functions.pdf) |
| 0988 | [超图正则函数的增长率](./growth-rate-zh/超图正则函数的增长率.pdf) | [The Growth Rate of the Hypergraph Regularity Function](./growth-rate-en/0988%20The%20Growth%20Rate%20of%20the%20Hypergraph%20Regularity%20Function.pdf) |
| 0994 | [超收敛性函数的上下界与增长率](./growth-rate-zh/超收敛性函数的上下界与增长率.pdf) | [Finite Values and the Fast-Growing Hierarchy of Ultra-Convergence Functions](./growth-rate-en/0994%20Finite%20Values%20and%20the%20Fast-Growing%20Hierarchy%20of%20Ultra-Convergence%20Functions.pdf) |
| 0999 | [超算术极值函数的增长率](./growth-rate-zh/超算术极值函数的增长率.pdf) | [Growth Rate of a Hyperarithmetical Extremal Function](./growth-rate-en/0999%20Growth%20Rate%20of%20a%20Hyperarithmetical%20Extremal%20Function.pdf) |
| 1002 | [超限归纳类函数的增长率](./growth-rate-zh/超限归纳类函数的增长率.pdf) | [The Growth Rate of Functions from Transfinite-Induction Rules](./growth-rate-en/1002%20The%20Growth%20Rate%20of%20Functions%20from%20Transfinite-Induction%20Rules.pdf) |
| 1003 | [超限机器极值函数的增长率](./growth-rate-zh/超限机器极值函数的增长率.pdf) | [Growth of the Transfinite Machine Extremum Function](./growth-rate-en/1003%20Growth%20of%20the%20Transfinite%20Machine%20Extremum%20Function.pdf) |
| 1007 | [跨底好对函数的增长率](./growth-rate-zh/跨底好对函数的增长率.pdf) | [Growth of the Cross-Base Good-Pair Function](./growth-rate-en/1007%20Growth%20of%20the%20Cross-Base%20Good-Pair%20Function.pdf) |
| 1009 | [路径序归约函数的增长率](./growth-rate-zh/路径序归约函数的增长率.pdf) | [Growth of the Path-Ordering Reduction Function](./growth-rate-en/1009%20Growth%20of%20the%20Path-Ordering%20Reduction%20Function.pdf) |
| 1014 | [辫子词长度的上下界与增长率](./growth-rate-zh/辫子词长度的上下界与增长率.pdf) | [Exact Evaluation and the Fast-Growing Hierarchy for the Braid Word-Length Function](./growth-rate-en/1014%20Exact%20Evaluation%20and%20the%20Fast-Growing%20Hierarchy%20for%20the%20Braid%20Word-Length%20Function.pdf) |
| 1015 | [辫群变换序列的上下界与增长率](./growth-rate-zh/辫群变换序列的上下界与增长率.pdf) | [Exact Values, Ordinal Descent, and the Fast-Growing Hierarchy for Braid Transformation Sequences](./growth-rate-en/1015%20Exact%20Values%20Ordinal%20Descent%20and%20the%20Fast-Growing%20Hierarchy%20for%20Braid%20Transformation%20Seq.pdf) |
| 1016 | [辫群复杂度的上下界与增长率](./growth-rate-zh/辫群复杂度的上下界与增长率.pdf) | [Exact Evaluation and the Fast-Growing Hierarchy of the Braid Garside Complexity Function](./growth-rate-en/1016%20Exact%20Evaluation%20and%20the%20Fast-Growing%20Hierarchy%20of%20the%20Braid%20Garside%20Complexity%20Function.pdf) |
| 1017 | [边数拉姆齐函数的增长率](./growth-rate-zh/边数拉姆齐函数的增长率.pdf) | [Growth Rate of the Edge-Count Ramsey Function](./growth-rate-en/1017%20Growth%20Rate%20of%20the%20Edge-Count%20Ramsey%20Function.pdf) |
| 1018 | [边界连续模函数的增长率](./growth-rate-zh/边界连续模函数的增长率.pdf) | [Growth of the Boundary Modulus Function](./growth-rate-en/1018%20Growth%20of%20the%20Boundary%20Modulus%20Function.pdf) |
| 1019 | [连分指稳函数的增长率](./growth-rate-zh/连分指稳函数的增长率.pdf) | [Growth of the Continued-Fraction Exponent Stabilization Function](./growth-rate-en/1019%20Growth%20of%20the%20Continued-Fraction%20Exponent%20Stabilization%20Function.pdf) |
| 1021 | [连续段控词函数的增长率](./growth-rate-zh/连续段控词函数的增长率.pdf) | [Growth of the Run-Controlled Word Function](./growth-rate-en/1021%20Growth%20of%20the%20Run-Controlled%20Word%20Function.pdf) |
| 1022 | [连续深分解函数的增长率](./growth-rate-zh/连续深分解函数的增长率.pdf) | [Growth of the Consecutive Deep-Factorization Function](./growth-rate-en/1022%20General%20fixed-U%20search%20r%202%20m%20Returns%20proof%20counts.pdf) |
| 1023 | [迫敛goodstein函数的上下界与增长率](./growth-rate-zh/迫敛goodstein函数的上下界与增长率.pdf) | [Exact Small Values of the Sandwiched Goodstein Function and Its Γ₀-Level Growth](./growth-rate-en/1023%20Exact%20Small%20Values%20of%20the%20Sandwiched%20Goodstein%20Function%20and%20Its%20Gamma%200%20-Level%20Growth.pdf) |
| 1024 | [迭代Paris-Harrington函数的上下界与增长率](./growth-rate-zh/迭代Paris-Harrington函数的上下界与增长率.pdf) | [Asymptotic Bounds and the Fast-Growing Hierarchy of Iterated Paris–Harrington Functions](./growth-rate-en/1024%20Asymptotic%20Bounds%20and%20the%20Fast-Growing%20Hierarchy%20of%20Iterated%20Paris%20Harrington%20Functions.pdf) |
| 1025 | [迭代下集宽函数的增长率](./growth-rate-zh/迭代下集宽函数的增长率.pdf) | [Growth of the Iterated Downset Width Function](./growth-rate-en/1025%20Growth%20of%20the%20Iterated%20Downset%20Width%20Function.pdf) |
| 1026 | [迭代不动点函数的增长率](./growth-rate-zh/迭代不动点函数的增长率.pdf) | [The Growth Rate of Functions from Iterated Fixed-Point Theories](./growth-rate-en/1026%20The%20Growth%20Rate%20of%20Functions%20from%20Iterated%20Fixed-Point%20Theories.pdf) |
| 1027 | [迭代序列标签树的上下界与增长率](./growth-rate-zh/迭代序列标签树的上下界与增长率.pdf) | [Numerical Bounds and Ordinal Growth of the Iterated Sequence-Labeled Tree Function](./growth-rate-en/1027%20Numerical%20Bounds%20and%20Ordinal%20Growth%20of%20the%20Iterated%20Sequence-Labeled%20Tree%20Function.pdf) |
| 1028 | [迭代换底数列记号](./growth-rate-zh/迭代换底数列记号.pdf) | [Ordinal Notation by Iterated Base Change](./growth-rate-en/1028%20Ordinal%20Notation%20by%20Iterated%20Base%20Change.pdf) |
| 1029 | [迭代有限序列的上下界与增长率](./growth-rate-zh/迭代有限序列的上下界与增长率.pdf) | [Numerical Bounds and Γ₀ Growth for Iterated Finite-Sequence WPS](./growth-rate-en/1029%20Numerical%20Bounds%20and%20Gamma%200%20Growth%20for%20Iterated%20Finite-Sequence%20WPS.pdf) |
| 1030 | [迭代树函数的上下界与增长率](./growth-rate-zh/迭代树函数的上下界与增长率.pdf) | [Exact Small Values and Fast-Growing Hierarchy Estimates for the Iterated-Tree Slow-WQO Function](./growth-rate-en/1030%20Exact%20Small%20Values%20and%20Fast-Growing%20Hierarchy%20Estimates%20for%20the%20Iterated-Tree%20Slow-WQO%20F.pdf) |
| 1032 | [迭代群共轭函数的增长率](./growth-rate-zh/迭代群共轭函数的增长率.pdf) | [Growth of the Conjugator Length Function for Iterated Groups](./growth-rate-en/1032%20Growth%20of%20the%20Conjugator%20Length%20Function%20for%20Iterated%20Groups.pdf) |
| 1034 | [逆哈代临界线问题](./growth-rate-zh/逆哈代临界线问题.pdf) | [The Inverse Hardy Threshold Problem](./growth-rate-en/1034%20The%20Inverse%20Hardy%20Threshold%20Problem.pdf) |
| 1036 | [逐坐标增量函数的增长率](./growth-rate-zh/逐坐标增量函数的增长率.pdf) | [Growth Rate of the Coordinatewise Increment Function](./growth-rate-en/1036%20Growth%20Rate%20of%20the%20Coordinatewise%20Increment%20Function.pdf) |
| 1037 | [逐层最短消切函数的增长率](./growth-rate-zh/逐层最短消切函数的增长率.pdf) | [Growth of the Shortest Level-by-Level Cut-Elimination Function](./growth-rate-en/1037%20Growth%20of%20the%20Shortest%20Level-by-Level%20Cut-Elimination%20Function.pdf) |
| 1044 | [递归树坏序列的上下界与增长率](./growth-rate-zh/递归树坏序列的上下界与增长率.pdf) | [Linear Control and Fast-Growing Bounds for Bad Sequences of Recursive Trees](./growth-rate-en/1044%20Linear%20Control%20and%20Fast-Growing%20Bounds%20for%20Bad%20Sequences%20of%20Recursive%20Trees.pdf) |
| 1045 | [递归树检测函数的增长率](./growth-rate-zh/递归树检测函数的增长率.pdf) | [Growth of the Recursive-Tree Detection Function](./growth-rate-en/1045%20Growth%20of%20the%20Recursive-Tree%20Detection%20Function.pdf) |
| 1046 | [递归表语言函数的增长率](./growth-rate-zh/递归表语言函数的增长率.pdf) | [Growth of the Recursive List-Language Function](./growth-rate-en/1046%20Growth%20of%20the%20Recursive%20List-Language%20Function.pdf) |
| 1049 | [逻辑深度降幅函数的增长率](./growth-rate-zh/逻辑深度降幅函数的增长率.pdf) | [Growth of the Logical-Depth Drop Function](./growth-rate-en/1049%20Growth%20of%20the%20Logical-Depth%20Drop%20Function.pdf) |
| 1050 | [逻辑首解函数的增长率](./growth-rate-zh/逻辑首解函数的增长率.pdf) | [The Growth Rate of the Logic-Program First-Answer Function](./growth-rate-en/1050%20The%20Growth%20Rate%20of%20the%20Logic-Program%20First-Answer%20Function.pdf) |
| 1051 | [遗传有限集函数的增长率](./growth-rate-zh/遗传有限集函数的增长率.pdf) | [Growth of the Hereditarily Finite Set Counting Functions](./growth-rate-en/1051%20Growth%20of%20the%20Hereditarily%20Finite%20Set%20Counting%20Functions.pdf) |
| 1052 | [遗传超图分函数的增长率](./growth-rate-zh/遗传超图分函数的增长率.pdf) | [Growth of the Partition Function for Hereditary Hypergraph Classes](./growth-rate-en/1052%201%20Objects%20conventions%20and%20quantifiers.pdf) |
| 1054 | [避模自动机函数的增长率](./growth-rate-zh/避模自动机函数的增长率.pdf) | [Growth of the Pattern-Avoidance Automaton Function](./growth-rate-en/1054%20Growth%20of%20the%20Pattern-Avoidance%20Automaton%20Function.pdf) |
| 1056 | [重叠同色率函数的增长率](./growth-rate-zh/重叠同色率函数的增长率.pdf) | [The Growth Rate of the Overlapping-Window Color-Collision Function](./growth-rate-en/1056%20The%20Growth%20Rate%20of%20the%20Overlapping-Window%20Color-Collision%20Function.pdf) |
| 1057 | [重置终读函数的增长率](./growth-rate-zh/重置终读函数的增长率.pdf) | [Growth of the Reset Final-Readout Function](./growth-rate-en/1057%20Growth%20of%20the%20Reset%20Final-Readout%20Function.pdf) |
| 1058 | [重置网步数函数的增长率](./growth-rate-zh/重置网步数函数的增长率.pdf) | [Growth of the Reset-Net Step-Count Function](./growth-rate-en/1058%201%20Exact%20definition%20of%20the%20problem%20and%20encoding.pdf) |
| 1060 | [重集单配函数的增长率](./growth-rate-zh/重集单配函数的增长率.pdf) | [Growth of the Multiset Injective Matching Function](./growth-rate-en/1060%20Growth%20of%20the%20Multiset%20Injective%20Matching%20Function.pdf) |
| 1063 | [量子三色函数的增长率](./growth-rate-zh/量子三色函数的增长率.pdf) | [Growth of the Quantum Three-Coloring Function](./growth-rate-en/1063%20Growth%20of%20the%20Quantum%20Three-Coloring%20Function.pdf) |
| 1064 | [间隙子序列函数的上下界与增长率](./growth-rate-zh/间隙子序列函数的上下界与增长率.pdf) | [Explicit Bounds and Fast Growth at Epsilon Zero for the Gap-Subsequence Function](./growth-rate-en/1064%201%20Problem%20conventions%20and%20main%20results.pdf) |
| 1065 | [间隙条件变体的上下界与增长率](./growth-rate-zh/间隙条件变体的上下界与增长率.pdf) | [Exact Values, Explicit Bounds, and Fast-Growing Levels of Large-Number Functions from Gap-Condition Variants](./growth-rate-en/1065%20Exact%20Values%20Explicit%20Bounds%20and%20Fast-Growing%20Levels%20of%20Large-Number%20Functions%20from%20Gap-.pdf) |
| 1068 | [限元丢番图函数的增长率](./growth-rate-zh/限元丢番图函数的增长率.pdf) | [Growth of Bounded-Unknown Diophantine Functions](./growth-rate-en/1068%20Growth%20of%20Bounded-Unknown%20Diophantine%20Functions.pdf) |
| 1069 | [限定指令数函数的增长率](./growth-rate-zh/限定指令数函数的增长率.pdf) | [Growth of the Instruction-Limited Busy Beaver Function](./growth-rate-en/1069%201566%2068892473171147257997497665389343.pdf) |
| 1070 | [限次丢番图函数的增长率](./growth-rate-zh/限次丢番图函数的增长率.pdf) | [Growth of the Degree-Bounded Diophantine Function](./growth-rate-en/1070%201%20Definitions%20summary%20of%20results%20and%20initial%20values.pdf) |
| 1071 | [限深图下降函数的增长率](./growth-rate-zh/限深图下降函数的增长率.pdf) | [Growth of the Bounded-Depth Graph Descent Function](./growth-rate-en/1071%20Growth%20of%20the%20Bounded-Depth%20Graph%20Descent%20Function.pdf) |
| 1073 | [限色紧路径函数的增长率](./growth-rate-zh/限色紧路径函数的增长率.pdf) | [Growth of the Color-Limited Tight Path Function](./growth-rate-en/1073%20Growth%20of%20the%20Color-Limited%20Tight%20Path%20Function.pdf) |
| 1074 | [限路图下降函数的增长率](./growth-rate-zh/限路图下降函数的增长率.pdf) | [The Growth Rate of the Bounded-Path Graph Descent Function](./growth-rate-en/1074%20The%20Growth%20Rate%20of%20the%20Bounded-Path%20Graph%20Descent%20Function.pdf) |
| 1075 | [限高嵌树函数的增长率](./growth-rate-zh/限高嵌树函数的增长率.pdf) | [Growth of the Height-Bounded Tree Embedding Function](./growth-rate-en/1075%20Growth%20of%20the%20Height-Bounded%20Tree%20Embedding%20Function.pdf) |
| 1077 | [集合描述极值函数的增长率](./growth-rate-zh/集合描述极值函数的增长率.pdf) | [Growth of the Set-Description Extremal Function](./growth-rate-en/1077%20Growth%20of%20the%20Set-Description%20Extremal%20Function.pdf) |
| 1079 | [非共轭商函数的增长率](./growth-rate-zh/非共轭商函数的增长率.pdf) | [Growth of the Nonconjugacy Quotient Function](./growth-rate-en/1079%20Growth%20of%20the%20Nonconjugacy%20Quotient%20Function.pdf) |
| 1080 | [非对角超图函数的增长率](./growth-rate-zh/非对角超图函数的增长率.pdf) | [Growth of the Off-Diagonal Hypergraph Ramsey Function](./growth-rate-en/1080%20Growth%20of%20the%20Off-Diagonal%20Hypergraph%20Ramsey%20Function.pdf) |
| 1081 | [非确定性算法的上下界与增长率](./growth-rate-zh/非确定性算法的上下界与增长率.pdf) | [Exact Values, Combinatorial Bounds and Proof-Theoretic Growth of Friedman’s Nondeterministic Algorithm Function](./growth-rate-en/1081%20Exact%20Values%20Combinatorial%20Bounds%20and%20Proof-Theoretic%20Growth%20of%20Friedman%20s%20Nondeterminis.pdf) |
| 1085 | [非递归计数函数1的上下界与增长率](./growth-rate-zh/非递归计数函数1的上下界与增长率.pdf) | [Asymptotic Growth and Turing Degree of Friedman’s Nonrecursive Counting Function](./growth-rate-en/1085%20Asymptotic%20Growth%20and%20Turing%20Degree%20of%20Friedman%20s%20Nonrecursive%20Counting%20Function.pdf) |
| 1086 | [非递归计数函数2的上下界与增长率](./growth-rate-zh/非递归计数函数2的上下界与增长率.pdf) | [Asymptotic Bounds and Fast-Growing Classification of Friedman's Impossible Counting Functions](./growth-rate-en/1086%20Asymptotic%20Bounds%20and%20Fast-Growing%20Classification%20of%20Friedman%20s%20Impossible%20Counting%20Func.pdf) |
| 1088 | [项回升点函数的增长率](./growth-rate-zh/项回升点函数的增长率.pdf) | [Growth of the Term Rebound-Point Function](./growth-rate-en/1088%201%20Definitions%20conventions%20and%20summary%20of%20results.pdf) |
| 1089 | [项归约极值函数的增长率](./growth-rate-zh/项归约极值函数的增长率.pdf) | [Growth of the Term-Reduction Extremal Functions](./growth-rate-en/1089%20Growth%20of%20the%20Term-Reduction%20Extremal%20Functions.pdf) |
| 1090 | [项归约高函数的增长率](./growth-rate-zh/项归约高函数的增长率.pdf) | [Growth of the Term Reduction Height Function](./growth-rate-en/1090%201%20Problem%20rules%20and%20size%20measure.pdf) |
| 1091 | [项的消去函数的增长率](./growth-rate-zh/项的消去函数的增长率.pdf) | [Growth of the Term-Elimination Function](./growth-rate-en/1091%20Growth%20of%20the%20Term-Elimination%20Function.pdf) |
| 1092 | [项重写函数的上下界与增长率](./growth-rate-zh/项重写函数的上下界与增长率.pdf) | [Exact Small Values and Small-Veblen Growth of a Diagonal Lexicographic Path Rewriting Function](./growth-rate-en/1092%20Exact%20Small%20Values%20and%20Small-Veblen%20Growth%20of%20a%20Diagonal%20Lexicographic%20Path%20Rewriting%20Fu.pdf) |
| 1093 | [预算字典下降函数的增长率](./growth-rate-zh/预算字典下降函数的增长率.pdf) | [Growth Rate of the Budgeted Lexicographic Descent Function](./growth-rate-en/1093%20Growth%20Rate%20of%20the%20Budgeted%20Lexicographic%20Descent%20Function.pdf) |
| 1094 | [预言机演算函数的增长率](./growth-rate-zh/预言机演算函数的增长率.pdf) | [Growth of the Oracle Calculus Function](./growth-rate-en/1094%201%20Restatement%20and%20precise%20definitions.pdf) |
| 1095 | [马蹄熵稳函数的增长率](./growth-rate-zh/马蹄熵稳函数的增长率.pdf) | [Growth of the Horseshoe Entropy Stabilization Function](./growth-rate-en/1095%20Growth%20of%20the%20Horseshoe%20Entropy%20Stabilization%20Function.pdf) |
| 1096 | [马蹄观察时函数的增长率](./growth-rate-zh/马蹄观察时函数的增长率.pdf) | [Growth of the Horseshoe Observation-Time Function](./growth-rate-en/1096%201%20Definitions%20and%20distinction%20between%20the%20problems.pdf) |
| 1098 | [高元回归函数的增长率](./growth-rate-zh/高元回归函数的增长率.pdf) | [The Growth Rate of the Higher-Arity Regressive Function](./growth-rate-en/1098%20The%20Growth%20Rate%20of%20the%20Higher-Arity%20Regressive%20Function.pdf) |
| 1099 | [高元回归齐次函数的增长率](./growth-rate-zh/高元回归齐次函数的增长率.pdf) | [Growth of the Higher-Arity Regressive Homogeneity Function](./growth-rate-en/1099%20Growth%20of%20the%20Higher-Arity%20Regressive%20Homogeneity%20Function.pdf) |
| 1100 | [高元滑窗函数的增长率](./growth-rate-zh/高元滑窗函数的增长率.pdf) | [Growth of the Higher-Arity Sliding-Window Function](./growth-rate-en/1100%201%20Definitions%20results%20and%20initial%20values.pdf) |
| 1101 | [高元相邻齐次函数的增长率](./growth-rate-zh/高元相邻齐次函数的增长率.pdf) | [Growth of the Higher-Arity Adjacent Homogeneity Function](./growth-rate-en/1101%20Growth%20of%20the%20Higher-Arity%20Adjacent%20Homogeneity%20Function.pdf) |
| 1102 | [高尔夫语言函数的增长率](./growth-rate-zh/高尔夫语言函数的增长率.pdf) | [Growth of the Golfing-Language Functions](./growth-rate-en/1102%201%20Definition%20and%20model%20boundaries.pdf) |
| 1103 | [高斯负积函数的增长率](./growth-rate-zh/高斯负积函数的增长率.pdf) | [Growth of the Gaussian Negative-Part Integral Function](./growth-rate-en/1103%20Growth%20of%20the%20Gaussian%20Negative-Part%20Integral%20Function.pdf) |
| 1104 | [高维仿射子空间下的Graham问题](./growth-rate-zh/高维仿射子空间下的Graham问题.pdf) | [Affine Subspaces and Monochromatic Complete Graphs in Edge Colorings of the Cube](./growth-rate-en/1104%20Affine%20Subspaces%20and%20Monochromatic%20Complete%20Graphs%20in%20Edge%20Colorings%20of%20the%20Cube.pdf) |
| 1105 | [高阶circle函数的上下界与增长率](./growth-rate-zh/高阶circle函数的上下界与增长率.pdf) | [Exact Values, Quantitative Reductions and Growth of Friedman's Higher Circle Function](./growth-rate-en/1105%20Exact%20Values%20Quantitative%20Reductions%20and%20Growth%20of%20Friedman%20s%20Higher%20Circle%20Function.pdf) |
| 1107 | [高阶栈博弈函数的增长率](./growth-rate-zh/高阶栈博弈函数的增长率.pdf) | [Growth of the Higher-Order Stack Game Function](./growth-rate-en/1107%20Growth%20of%20the%20Higher-Order%20Stack%20Game%20Function.pdf) |
| 1108 | [鲍姆群共轭函数的增长率](./growth-rate-zh/鲍姆群共轭函数的增长率.pdf) | [Growth of the Baumslag–Gersten Conjugator Length Function](./growth-rate-en/1108%201%20Problem%20definition%20and%20main%20results.pdf) |
| 1109 | [鲍姆群面积函数的增长率](./growth-rate-zh/鲍姆群面积函数的增长率.pdf) | [Growth of the Baumslag–Gersten Group Area Function](./growth-rate-en/1109%20Growth%20of%20the%20Baumslag%20Gersten%20Group%20Area%20Function.pdf) |
| 1110 | [鸽巢原理的上下界与增长率](./growth-rate-zh/鸽巢原理的上下界与增长率.pdf) | [Exact Recurrences, Initial Values and Fast-Growing Hierarchy Bounds for the Pigeonhole Density Function PHP(n,a)](./growth-rate-en/1110%20Exact%20Recurrences%20Initial%20Values%20and%20Fast-Growing%20Hierarchy%20Bounds%20for%20the%20Pigeonhole%20De.pdf) |
| 1111 | [齐次扩张限制函数的增长率](./growth-rate-zh/齐次扩张限制函数的增长率.pdf) | [Growth of the Restricted-Function Homogeneous Extension Threshold](./growth-rate-en/1111%20Growth%20of%20the%20Restricted-Function%20Homogeneous%20Extension%20Threshold.pdf) |
| 1162 | [ESCG与VSCG的证明论强度和增长率](./growth-rate-zh/ESCG与VSCG的证明论强度和增长率.pdf) | [Proof-Theoretic Strength and Growth Rates of ESCG and VSCG](./growth-rate-en/Proof-Theoretic_Strength_and_Growth_Rates_of_ESCG_and_VSCG.pdf) |

</details>

<details>
<summary>计算复杂度、归约与可计算性 · 0136–0461（79 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0136 | [万智牌强制残局问题](./growth-rate-zh/万智牌强制残局问题.pdf) | [Forced Endgames in Magic — The Gathering](./growth-rate-en/0136%20Forced%20Endgames%20in%20Magic%20The%20Gathering.pdf) |
| 0141 | [三元齐次停机问题](./growth-rate-zh/三元齐次停机问题.pdf) | [The Homogeneous-Triple Halting Problem](./growth-rate-en/0141%20The%20Homogeneous-Triple%20Halting%20Problem.pdf) |
| 0143 | [三变量词逻辑问题的计算复杂度](./growth-rate-zh/三变量词逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Three-Variable Word Logic](./growth-rate-en/0143%20The%20Computational%20Complexity%20of%20Three-Variable%20Word%20Logic.pdf) |
| 0145 | [三正计数器问题的计算复杂度](./growth-rate-zh/三正计数器问题的计算复杂度.pdf) | [Computational Complexity of the Three Nonnegative-Counter Problem](./growth-rate-en/0145%20Computational%20Complexity%20of%20the%20Three%20Nonnegative-Counter%20Problem.pdf) |
| 0150 | [下推双模拟问题的计算复杂度](./growth-rate-zh/下推双模拟问题的计算复杂度.pdf) | [The Computational Complexity of Pushdown Bisimilarity](./growth-rate-en/0150%20The%20Computational%20Complexity%20of%20Pushdown%20Bisimilarity.pdf) |
| 0161 | [丢番图方程对非递归函数的表示能力](./growth-rate-zh/丢番图方程对非递归函数的表示能力.pdf) | [What Nonrecursive Functions Can Diophantine Equations Represent?](./growth-rate-en/0161%20What%20Nonrecursive%20Functions%20Can%20Diophantine%20Equations%20Represent.pdf) |
| 0162 | [丢番图方程的图灵完备性](./growth-rate-zh/丢番图方程的图灵完备性.pdf) | [The Turing Completeness of Diophantine Equations](./growth-rate-en/0162%20The%20Turing%20Completeness%20of%20Diophantine%20Equations.pdf) |
| 0163 | [两类极大输出问题](./growth-rate-zh/两类极大输出问题.pdf) | [Two Maximal-Output Problems](./growth-rate-en/0163%20Two%20Maximal-Output%20Problems.pdf) |
| 0167 | [严格策略逻辑问题的计算复杂度](./growth-rate-zh/严格策略逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Strict Strategy Logic](./growth-rate-en/0167%20The%20Computational%20Complexity%20of%20Strict%20Strategy%20Logic.pdf) |
| 0171 | [临界可观测问题的计算复杂度](./growth-rate-zh/临界可观测问题的计算复杂度.pdf) | [The Computational Complexity of Critical Observability](./growth-rate-en/0171%20The%20Computational%20Complexity%20of%20Critical%20Observability.pdf) |
| 0189 | [二进估值算术问题的计算复杂度](./growth-rate-zh/二进估值算术问题的计算复杂度.pdf) | [The Computational Complexity of Binary Valuation Arithmetic](./growth-rate-en/0189%20The%20Computational%20Complexity%20of%20Binary%20Valuation%20Arithmetic.pdf) |
| 0195 | [交换收缩演算问题的计算复杂度](./growth-rate-zh/交换收缩演算问题的计算复杂度.pdf) | [The Computational Complexity of the Exchange–Contraction Lambek Calculus](./growth-rate-en/0195%20The%20Computational%20Complexity%20of%20the%20Exchange%20Contraction%20Lambek%20Calculus.pdf) |
| 0196 | [交替词寄存问题的计算复杂度](./growth-rate-zh/交替词寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Alternating Word-Register Problem](./growth-rate-en/0196%20The%20Computational%20Complexity%20of%20the%20Alternating%20Word-Register%20Problem.pdf) |
| 0213 | [仿射线性证明问题的计算复杂度](./growth-rate-zh/仿射线性证明问题的计算复杂度.pdf) | [The Computational Complexity of Affine Linear Logic Provability](./growth-rate-en/0213%20The%20Computational%20Complexity%20of%20Affine%20Linear%20Logic%20Provability.pdf) |
| 0214 | [仿射网覆盖问题的计算复杂度](./growth-rate-zh/仿射网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Affine Net Coverability](./growth-rate-en/0214%20The%20Computational%20Complexity%20of%20Affine%20Net%20Coverability.pdf) |
| 0215 | [优先信道可达问题的计算复杂度](./growth-rate-zh/优先信道可达问题的计算复杂度.pdf) | [The Computational Complexity of Priority Channel Reachability](./growth-rate-en/0215%20The%20Computational%20Complexity%20of%20Priority%20Channel%20Reachability.pdf) |
| 0219 | [传递树量化问题的计算复杂度](./growth-rate-zh/传递树量化问题的计算复杂度.pdf) | [The Computational Complexity of Quantification on Transitive Trees](./growth-rate-en/0219%20The%20Computational%20Complexity%20of%20Quantification%20on%20Transitive%20Trees.pdf) |
| 0227 | [信道必经判定问题的计算复杂度](./growth-rate-zh/信道必经判定问题的计算复杂度.pdf) | [The Computational Complexity of Unavoidability in Priority Channel Systems](./growth-rate-en/0227%20The%20Computational%20Complexity%20of%20Unavoidability%20in%20Priority%20Channel%20Systems.pdf) |
| 0229 | [停机概率前缀问题](./growth-rate-zh/停机概率前缀问题.pdf) | [The Halting Probability Prefix Problem](./growth-rate-en/0229%20The%20Halting%20Probability%20Prefix%20Problem.pdf) |
| 0235 | [兰贝克推导问题的计算复杂度](./growth-rate-zh/兰贝克推导问题的计算复杂度.pdf) | [Computational Complexity of the Lambek Deduction Problem](./growth-rate-en/0235%20Computational%20Complexity%20of%20the%20Lambek%20Deduction%20Problem.pdf) |
| 0241 | [关系最大包含问题的计算复杂度](./growth-rate-zh/关系最大包含问题的计算复杂度.pdf) | [Computational Complexity of Relational Maximum-Model Inclusion](./growth-rate-en/0241%20Computational%20Complexity%20of%20Relational%20Maximum-Model%20Inclusion.pdf) |
| 0242 | [关系最大同问题的计算复杂度](./growth-rate-zh/关系最大同问题的计算复杂度.pdf) | [Complexity of Equality of Maximum Relational Models](./growth-rate-en/0242%20Complexity%20of%20Equality%20of%20Maximum%20Relational%20Models.pdf) |
| 0243 | [关系模型谱同问题的计算复杂度](./growth-rate-zh/关系模型谱同问题的计算复杂度.pdf) | [The Computational Complexity of Relational Model Spectrum Equality](./growth-rate-en/0243%20The%20Computational%20Complexity%20of%20Relational%20Model%20Spectrum%20Equality.pdf) |
| 0244 | [关系模型谱含问题的计算复杂度](./growth-rate-zh/关系模型谱含问题的计算复杂度.pdf) | [Complexity of Spectrum Inclusion for Relational Models](./growth-rate-en/0244%20Complexity%20of%20Spectrum%20Inclusion%20for%20Relational%20Models.pdf) |
| 0260 | [函数总数奇偶问题的计算复杂度](./growth-rate-zh/函数总数奇偶问题的计算复杂度.pdf) | [Computational Complexity of the Parity of the Total Function Count](./growth-rate-en/0260%20Computational%20Complexity%20of%20the%20Parity%20of%20the%20Total%20Function%20Count.pdf) |
| 0261 | [函数最大偶阶问题的计算复杂度](./growth-rate-zh/函数最大偶阶问题的计算复杂度.pdf) | [The Computational Complexity of the Maximum Even Size Problem for Functions](./growth-rate-en/0261%20The%20Computational%20Complexity%20of%20the%20Maximum%20Even%20Size%20Problem%20for%20Functions.pdf) |
| 0262 | [函数最大包含问题的计算复杂度](./growth-rate-zh/函数最大包含问题的计算复杂度.pdf) | [Complexity of Maximum Inclusion for Function Equality Types](./growth-rate-en/0262%20Complexity%20of%20Maximum%20Inclusion%20for%20Function%20Equality%20Types.pdf) |
| 0263 | [函数最大同问题的计算复杂度](./growth-rate-zh/函数最大同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Largest Function Objects](./growth-rate-en/0263%20The%20Computational%20Complexity%20of%20Equality%20of%20Largest%20Function%20Objects.pdf) |
| 0264 | [函数最大唯一问题的计算复杂度](./growth-rate-zh/函数最大唯一问题的计算复杂度.pdf) | [The Computational Complexity of Unique Maximum Function Types](./growth-rate-en/0264%20The%20Computational%20Complexity%20of%20Unique%20Maximum%20Function%20Types.pdf) |
| 0265 | [函数最大奇偶问题的计算复杂度](./growth-rate-zh/函数最大奇偶问题的计算复杂度.pdf) | [Computational Complexity of Parity at the Maximum for Functions](./growth-rate-en/0265%20Computational%20Complexity%20of%20Parity%20at%20the%20Maximum%20for%20Functions.pdf) |
| 0266 | [函数最大谱同问题的计算复杂度](./growth-rate-zh/函数最大谱同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Function Spectra](./growth-rate-en/0266%20Computational%20Complexity%20of%20Equality%20of%20Maximum%20Function%20Spectra.pdf) |
| 0267 | [函数比数问题的计算复杂度](./growth-rate-zh/函数比数问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Function Counts](./growth-rate-en/0267%20The%20Computational%20Complexity%20of%20Comparing%20Function%20Counts.pdf) |
| 0268 | [函数等数问题的计算复杂度](./growth-rate-zh/函数等数问题的计算复杂度.pdf) | [Complexity of Equinumerosity for Function Equality Types](./growth-rate-en/0268%20Complexity%20of%20Equinumerosity%20for%20Function%20Equality%20Types.pdf) |
| 0269 | [函数规模谱同问题的计算复杂度](./growth-rate-zh/函数规模谱同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Function-Size Spectra](./growth-rate-en/0269%20The%20Computational%20Complexity%20of%20Equality%20of%20Function-Size%20Spectra.pdf) |
| 0270 | [函数规模谱含问题的计算复杂度](./growth-rate-zh/函数规模谱含问题的计算复杂度.pdf) | [The Computational Complexity of Function Size-Spectrum Inclusion](./growth-rate-en/0270%20The%20Computational%20Complexity%20of%20Function%20Size-Spectrum%20Inclusion.pdf) |
| 0280 | [分支轨迹检测问题的计算复杂度](./growth-rate-zh/分支轨迹检测问题的计算复杂度.pdf) | [Complexity of Branching-Trace Model Checking](./growth-rate-en/0280%20Complexity%20of%20Branching-Trace%20Model%20Checking.pdf) |
| 0281 | [分数表零检验问题](./growth-rate-zh/分数表零检验问题.pdf) | [The Zero-Test Problem for Fraction Tables](./growth-rate-en/0281%20The%20Zero-Test%20Problem%20for%20Fraction%20Tables.pdf) |
| 0284 | [分段递推停机问题](./growth-rate-zh/分段递推停机问题.pdf) | [The Piecewise Recurrence Halting Problem](./growth-rate-en/0284%20The%20Piecewise%20Recurrence%20Halting%20Problem.pdf) |
| 0287 | [初等仿射证明问题的计算复杂度](./growth-rate-zh/初等仿射证明问题的计算复杂度.pdf) | [The Computational Complexity of Elementary Affine Provability](./growth-rate-en/0287%20The%20Computational%20Complexity%20of%20Elementary%20Affine%20Provability.pdf) |
| 0290 | [初等表达式恒等问题](./growth-rate-zh/初等表达式恒等问题.pdf) | [The Identity Problem for Elementary Expressions](./growth-rate-en/0290%20The%20Identity%20Problem%20for%20Elementary%20Expressions.pdf) |
| 0295 | [剩余格准式问题的计算复杂度](./growth-rate-zh/剩余格准式问题的计算复杂度.pdf) | [Computational Complexity of the Residuated Lattice Quasi-Identity Problem](./growth-rate-en/0295%20Computational%20Complexity%20of%20the%20Residuated%20Lattice%20Quasi-Identity%20Problem.pdf) |
| 0296 | [剩余格等式问题的计算复杂度](./growth-rate-zh/剩余格等式问题的计算复杂度.pdf) | [The Computational Complexity of the Equational Problem for Residuated Lattices](./growth-rate-en/0296%20The%20Computational%20Complexity%20of%20the%20Equational%20Problem%20for%20Residuated%20Lattices.pdf) |
| 0304 | [动作约束满足问题的计算复杂度](./growth-rate-zh/动作约束满足问题的计算复杂度.pdf) | [Computational Complexity of Action-Constrained Satisfiability](./growth-rate-en/0304%20Computational%20Complexity%20of%20Action-Constrained%20Satisfiability.pdf) |
| 0305 | [动态超性质问题的计算复杂度](./growth-rate-zh/动态超性质问题的计算复杂度.pdf) | [Computational Complexity of the Dynamic Hyperproperties Problem](./growth-rate-en/0305%20Computational%20Complexity%20of%20the%20Dynamic%20Hyperproperties%20Problem.pdf) |
| 0306 | [匹配模型奇偶问题的计算复杂度](./growth-rate-zh/匹配模型奇偶问题的计算复杂度.pdf) | [The Computational Complexity of the Matching-Model Parity Problem](./growth-rate-en/0306%20The%20Computational%20Complexity%20of%20the%20Matching-Model%20Parity%20Problem.pdf) |
| 0307 | [匹配模型比数问题的计算复杂度](./growth-rate-zh/匹配模型比数问题的计算复杂度.pdf) | [Computational Complexity of Comparing Matching-Model Counts](./growth-rate-en/0307%20Computational%20Complexity%20of%20Comparing%20Matching-Model%20Counts.pdf) |
| 0308 | [匹配模型等数问题的计算复杂度](./growth-rate-zh/匹配模型等数问题的计算复杂度.pdf) | [The Computational Complexity of Equinumerosity of Matching Models](./growth-rate-en/0308%20The%20Computational%20Complexity%20of%20Equinumerosity%20of%20Matching%20Models.pdf) |
| 0313 | [半线性命中问题的计算复杂度](./growth-rate-zh/半线性命中问题的计算复杂度.pdf) | [Computational Complexity of Semilinear Target Reachability](./growth-rate-en/0313%20Computational%20Complexity%20of%20Semilinear%20Target%20Reachability.pdf) |
| 0314 | [半线性归宿问题的计算复杂度](./growth-rate-zh/半线性归宿问题的计算复杂度.pdf) | [The Computational Complexity of the Semilinear Home-Space Problem](./growth-rate-en/0314%20The%20Computational%20Complexity%20of%20the%20Semilinear%20Home-Space%20Problem.pdf) |
| 0319 | [单复合规划问题的计算复杂度](./growth-rate-zh/单复合规划问题的计算复杂度.pdf) | [Computational Complexity of Planning with a Single Compound Task](./growth-rate-en/0319%20Computational%20Complexity%20of%20Planning%20with%20a%20Single%20Compound%20Task.pdf) |
| 0320 | [单寄存冻结问题的计算复杂度](./growth-rate-zh/单寄存冻结问题的计算复杂度.pdf) | [The Computational Complexity of the One-Register Freeze Problem](./growth-rate-en/0320%20The%20Computational%20Complexity%20of%20the%20One-Register%20Freeze%20Problem.pdf) |
| 0324 | [单空库所问题的计算复杂度](./growth-rate-zh/单空库所问题的计算复杂度.pdf) | [The Computational Complexity of the Single-Empty-Place Problem](./growth-rate-en/0324%20The%20Computational%20Complexity%20of%20the%20Single-Empty-Place%20Problem.pdf) |
| 0329 | [单调不可计算极限问题](./growth-rate-zh/单调不可计算极限问题.pdf) | [The Problem of Noncomputable Monotone Limits](./growth-rate-en/0329%20The%20Problem%20of%20Noncomputable%20Monotone%20Limits.pdf) |
| 0330 | [单钟交替空性问题的计算复杂度](./growth-rate-zh/单钟交替空性问题的计算复杂度.pdf) | [The Computational Complexity of One-Clock Alternating Emptiness](./growth-rate-en/0330%20The%20Computational%20Complexity%20of%20One-Clock%20Alternating%20Emptiness.pdf) |
| 0333 | [历史寄存问题的计算复杂度](./growth-rate-zh/历史寄存问题的计算复杂度.pdf) | [The Computational Complexity of the History-Register Problem](./growth-rate-en/0333%20The%20Computational%20Complexity%20of%20the%20History-Register%20Problem.pdf) |
| 0335 | [压缩子序列问题](./growth-rate-zh/压缩子序列问题.pdf) | [The Compressed Subsequence Problem](./growth-rate-en/0335%20The%20Compressed%20Subsequence%20Problem.pdf) |
| 0336 | [压缩连续匹配问题](./growth-rate-zh/压缩连续匹配问题.pdf) | [Compressed Substring Matching](./growth-rate-en/0336%20Compressed%20Substring%20Matching.pdf) |
| 0341 | [双变量数据问题的计算复杂度](./growth-rate-zh/双变量数据问题的计算复杂度.pdf) | [Computational Complexity of the Two-Variable Data Problem](./growth-rate-en/0341%20Computational%20Complexity%20of%20the%20Two-Variable%20Data%20Problem.pdf) |
| 0342 | [双变量链表问题的计算复杂度](./growth-rate-zh/双变量链表问题的计算复杂度.pdf) | [The Computational Complexity of the Two-Variable List Problem](./growth-rate-en/0342%20The%20Computational%20Complexity%20of%20the%20Two-Variable%20List%20Problem.pdf) |
| 0347 | [双计数有界问题的计算复杂度](./growth-rate-zh/双计数有界问题的计算复杂度.pdf) | [Computational Complexity of the Bounded Two-Counter Problem](./growth-rate-en/0347%20Computational%20Complexity%20of%20the%20Bounded%20Two-Counter%20Problem.pdf) |
| 0353 | [变量分离逻辑问题的计算复杂度](./growth-rate-zh/变量分离逻辑问题的计算复杂度.pdf) | [Computational Complexity of Variable-Separated Logic](./growth-rate-en/0353%20Computational%20Complexity%20of%20Variable-Separated%20Logic.pdf) |
| 0364 | [可达模态效问题的计算复杂度](./growth-rate-zh/可达模态效问题的计算复杂度.pdf) | [The Computational Complexity of Validity with Reachability Modalities](./growth-rate-en/0364%20The%20Computational%20Complexity%20of%20Validity%20with%20Reachability%20Modalities.pdf) |
| 0365 | [可达语分离问题的计算复杂度](./growth-rate-zh/可达语分离问题的计算复杂度.pdf) | [Computational Complexity of Separating Reachability Languages](./growth-rate-en/0365%20Computational%20Complexity%20of%20Separating%20Reachability%20Languages.pdf) |
| 0369 | [同步不动点问题的计算复杂度](./growth-rate-zh/同步不动点问题的计算复杂度.pdf) | [The Computational Complexity of the Synchronous Fixpoint Problem](./growth-rate-en/0369%20The%20Computational%20Complexity%20of%20the%20Synchronous%20Fixpoint%20Problem.pdf) |
| 0370 | [同步子词相交问题的计算复杂度](./growth-rate-zh/同步子词相交问题的计算复杂度.pdf) | [The Computational Complexity of the Synchronous Subword Intersection Problem](./growth-rate-en/0370%20The%20Computational%20Complexity%20of%20the%20Synchronous%20Subword%20Intersection%20Problem.pdf) |
| 0382 | [周期方格铺砖问题的计算复杂度](./growth-rate-zh/周期方格铺砖问题的计算复杂度.pdf) | [The Computational Complexity of Periodic Square-Grid Tiling](./growth-rate-en/0382%20The%20Computational%20Complexity%20of%20Periodic%20Square-Grid%20Tiling.pdf) |
| 0383 | [周期计数逻辑问题的计算复杂度](./growth-rate-zh/周期计数逻辑问题的计算复杂度.pdf) | [Computational Complexity of Periodic Counting Logic](./growth-rate-en/0383%20Computational%20Complexity%20of%20Periodic%20Counting%20Logic.pdf) |
| 0384 | [命题轨迹量化问题的计算复杂度](./growth-rate-zh/命题轨迹量化问题的计算复杂度.pdf) | [The Computational Complexity of Propositional Trace Quantification](./growth-rate-en/0384%20The%20Computational%20Complexity%20of%20Propositional%20Trace%20Quantification.pdf) |
| 0387 | [四模区间问题的计算复杂度](./growth-rate-zh/四模区间问题的计算复杂度.pdf) | [The Computational Complexity of the Four-Modality Interval Problem](./growth-rate-en/0387%20The%20Computational%20Complexity%20of%20the%20Four-Modality%20Interval%20Problem.pdf) |
| 0402 | [固定维可达问题的计算复杂度](./growth-rate-zh/固定维可达问题的计算复杂度.pdf) | [The Computational Complexity of Fixed-Dimensional Reachability](./growth-rate-en/0402%20The%20Computational%20Complexity%20of%20Fixed-Dimensional%20Reachability.pdf) |
| 0412 | [圆周率跳位提取问题](./growth-rate-zh/圆周率跳位提取问题.pdf) | [The Problem of Extracting Distant Digits of Pi](./growth-rate-en/0412%20The%20Problem%20of%20Extracting%20Distant%20Digits%20of%20Pi.pdf) |
| 0415 | [均匀观察博弈问题的计算复杂度](./growth-rate-zh/均匀观察博弈问题的计算复杂度.pdf) | [The Computational Complexity of the Uniform-Observation Game Problem](./growth-rate-en/0415%20The%20Computational%20Complexity%20of%20the%20Uniform-Observation%20Game%20Problem.pdf) |
| 0419 | [基本仿射推导问题的计算复杂度](./growth-rate-zh/基本仿射推导问题的计算复杂度.pdf) | [Computational Complexity of Basic Affine Deduction](./growth-rate-en/0419%20Computational%20Complexity%20of%20Basic%20Affine%20Deduction.pdf) |
| 0421 | [增益交替系问题的计算复杂度](./growth-rate-zh/增益交替系问题的计算复杂度.pdf) | [The Computational Complexity of Increasing Alternating Systems](./growth-rate-en/0421%20The%20Computational%20Complexity%20of%20Increasing%20Alternating%20Systems.pdf) |
| 0422 | [增益机可达问题的计算复杂度](./growth-rate-zh/增益机可达问题的计算复杂度.pdf) | [Computational Complexity of Reachability for Gainy Counter Machines](./growth-rate-en/0422%20Computational%20Complexity%20of%20Reachability%20for%20Gainy%20Counter%20Machines.pdf) |
| 0429 | [多属性时序问题的计算复杂度](./growth-rate-zh/多属性时序问题的计算复杂度.pdf) | [The Computational Complexity of the Multi-Attribute Temporal Problem](./growth-rate-en/0429%20The%20Computational%20Complexity%20of%20the%20Multi-Attribute%20Temporal%20Problem.pdf) |
| 0459 | [安全时距式问题的计算复杂度](./growth-rate-zh/安全时距式问题的计算复杂度.pdf) | [The Computational Complexity of Safety Metric Temporal Logic Satisfiability](./growth-rate-en/0459%20The%20Computational%20Complexity%20of%20Safety%20Metric%20Temporal%20Logic%20Satisfiability.pdf) |
| 0460 | [安全树寄存问题的计算复杂度](./growth-rate-zh/安全树寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Safety Register Tree Problem](./growth-rate-en/0460%20The%20Computational%20Complexity%20of%20the%20Safety%20Register%20Tree%20Problem.pdf) |
| 0461 | [完整策略逻辑问题的计算复杂度](./growth-rate-zh/完整策略逻辑问题的计算复杂度.pdf) | [Computational Complexity of Full Strategy Logic](./growth-rate-en/0461%20Computational%20Complexity%20of%20Full%20Strategy%20Logic.pdf) |

</details>

<details>
<summary>计算复杂度、归约与可计算性 · 0463–0764（79 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0463 | [定字母嵌入问题的计算复杂度](./growth-rate-zh/定字母嵌入问题的计算复杂度.pdf) | [Computational Complexity of the Fixed-Alphabet Embedding Problem](./growth-rate-en/0463%20Computational%20Complexity%20of%20the%20Fixed-Alphabet%20Embedding%20Problem.pdf) |
| 0465 | [定底指数算术问题的计算复杂度](./growth-rate-zh/定底指数算术问题的计算复杂度.pdf) | [The Computational Complexity of Fixed-Base Exponential Arithmetic](./growth-rate-en/0465%20The%20Computational%20Complexity%20of%20Fixed-Base%20Exponential%20Arithmetic.pdf) |
| 0473 | [寄存广播覆盖问题的计算复杂度](./growth-rate-zh/寄存广播覆盖问题的计算复杂度.pdf) | [Computational Complexity of Coverability in Register Broadcast Networks](./growth-rate-en/0473%20Computational%20Complexity%20of%20Coverability%20in%20Register%20Broadcast%20Networks.pdf) |
| 0486 | [局部几何维问题的计算复杂度](./growth-rate-zh/局部几何维问题的计算复杂度.pdf) | [Computational Complexity with Bounded Local Geometric Dimension](./growth-rate-en/0486%20Computational%20Complexity%20with%20Bounded%20Local%20Geometric%20Dimension.pdf) |
| 0495 | [嵌套等价守卫问题的计算复杂度](./growth-rate-zh/嵌套等价守卫问题的计算复杂度.pdf) | [The Computational Complexity of the Guarded Fragment with Nested Equivalences](./growth-rate-en/0495%20The%20Computational%20Complexity%20of%20the%20Guarded%20Fragment%20with%20Nested%20Equivalences.pdf) |
| 0497 | [嵌套计数覆盖问题的计算复杂度](./growth-rate-zh/嵌套计数覆盖问题的计算复杂度.pdf) | [Computational Complexity of Nested Counter Coverability](./growth-rate-en/0497%20Computational%20Complexity%20of%20Nested%20Counter%20Coverability.pdf) |
| 0499 | [巨型幂积比较问题](./growth-rate-zh/巨型幂积比较问题.pdf) | [Comparing Huge Products of Powers](./growth-rate-en/0499%20Comparing%20Huge%20Products%20of%20Powers.pdf) |
| 0503 | [布尔赋值逻辑问题的计算复杂度](./growth-rate-zh/布尔赋值逻辑问题的计算复杂度.pdf) | [Computational Complexity of Boolean Assignment Logic](./growth-rate-en/0503%20Computational%20Complexity%20of%20Boolean%20Assignment%20Logic.pdf) |
| 0507 | [幂域阈值比较问题的计算复杂度](./growth-rate-zh/幂域阈值比较问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Thresholds on Powers of Two](./growth-rate-en/0507%20The%20Computational%20Complexity%20of%20Comparing%20Thresholds%20on%20Powers%20of%20Two.pdf) |
| 0508 | [幂域阈值相等问题的计算复杂度](./growth-rate-zh/幂域阈值相等问题的计算复杂度.pdf) | [The Computational Complexity of Threshold Equality over Powers of Two](./growth-rate-en/0508%20The%20Computational%20Complexity%20of%20Threshold%20Equality%20over%20Powers%20of%20Two.pdf) |
| 0510 | [幂塔求余分解问题](./growth-rate-zh/幂塔求余分解问题.pdf) | [Extracting Square Factors with Modular Power Towers](./growth-rate-en/0510%20Extracting%20Square%20Factors%20with%20Modular%20Power%20Towers.pdf) |
| 0511 | [幂电路的比较问题](./growth-rate-zh/幂电路的比较问题.pdf) | [Comparing Power Circuits](./growth-rate-en/0511%20Comparing%20Power%20Circuits.pdf) |
| 0522 | [广播状态覆盖问题的计算复杂度](./growth-rate-zh/广播状态覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Broadcast State Coverability](./growth-rate-en/0522%20The%20Computational%20Complexity%20of%20Broadcast%20State%20Coverability.pdf) |
| 0532 | [异域阈值比较问题的计算复杂度](./growth-rate-zh/异域阈值比较问题的计算复杂度.pdf) | [The Computational Complexity of Heterogeneous-Domain Threshold Comparison](./growth-rate-en/0532%20The%20Computational%20Complexity%20of%20Heterogeneous-Domain%20Threshold%20Comparison.pdf) |
| 0533 | [异域阈值相等问题的计算复杂度](./growth-rate-zh/异域阈值相等问题的计算复杂度.pdf) | [Computational Complexity of the Cross-Domain Threshold Equality Problem](./growth-rate-en/0533%20Computational%20Complexity%20of%20the%20Cross-Domain%20Threshold%20Equality%20Problem.pdf) |
| 0538 | [弱单后继问题的计算复杂度](./growth-rate-zh/弱单后继问题的计算复杂度.pdf) | [The Computational Complexity of Weak Monadic Second-Order Logic of One Successor](./growth-rate-en/0538%20The%20Computational%20Complexity%20of%20Weak%20Monadic%20Second-Order%20Logic%20of%20One%20Successor.pdf) |
| 0539 | [弱嵌套记忆问题的计算复杂度](./growth-rate-zh/弱嵌套记忆问题的计算复杂度.pdf) | [Computational Complexity of the Weak Nested Memory Problem](./growth-rate-en/0539%20Computational%20Complexity%20of%20the%20Weak%20Nested%20Memory%20Problem.pdf) |
| 0566 | [截断量可达问题的计算复杂度](./growth-rate-zh/截断量可达问题的计算复杂度.pdf) | [The Computational Complexity of Monus Reachability](./growth-rate-en/0566%20The%20Computational%20Complexity%20of%20Monus%20Reachability.pdf) |
| 0570 | [扩张分支系问题的计算复杂度](./growth-rate-zh/扩张分支系问题的计算复杂度.pdf) | [Computational Complexity of the Expansive Branching Systems Problem](./growth-rate-en/0570%20Computational%20Complexity%20of%20the%20Expansive%20Branching%20Systems%20Problem.pdf) |
| 0572 | [扫掠计数网问题的计算复杂度](./growth-rate-zh/扫掠计数网问题的计算复杂度.pdf) | [The Computational Complexity of Sweeping Counter Nets](./growth-rate-en/0572%20The%20Computational%20Complexity%20of%20Sweeping%20Counter%20Nets.pdf) |
| 0584 | [指数塔级及以上计算复杂度的数学问题](./growth-rate-zh/指数塔级及以上计算复杂度的数学问题.pdf) | [Computational Complexity at and Beyond Exponential-Tower Level](./growth-rate-en/0584%20Computational%20Complexity%20at%20and%20Beyond%20Exponential-Tower%20Level.pdf) |
| 0586 | [指数恒等式判定问题](./growth-rate-zh/指数恒等式判定问题.pdf) | [The Exponential Identity Decision Problem](./growth-rate-en/0586%20The%20Exponential%20Identity%20Decision%20Problem.pdf) |
| 0597 | [描述开销判据问题](./growth-rate-zh/描述开销判据问题.pdf) | [The Description Overhead Criterion](./growth-rate-en/0597%20The%20Description%20Overhead%20Criterion.pdf) |
| 0598 | [插入信道终止问题的计算复杂度](./growth-rate-zh/插入信道终止问题的计算复杂度.pdf) | [Computational Complexity of Termination for Insertion Channel Machines](./growth-rate-en/0598%20Computational%20Complexity%20of%20Termination%20for%20Insertion%20Channel%20Machines.pdf) |
| 0599 | [插入公平终止问题的计算复杂度](./growth-rate-zh/插入公平终止问题的计算复杂度.pdf) | [Computational Complexity of Fair Termination with Insertion Errors](./growth-rate-en/0599%20Computational%20Complexity%20of%20Fair%20Termination%20with%20Insertion%20Errors.pdf) |
| 0601 | [收缩线性逻辑问题的计算复杂度](./growth-rate-zh/收缩线性逻辑问题的计算复杂度.pdf) | [Computational Complexity of Contractive Linear Logic](./growth-rate-en/0601%20Computational%20Complexity%20of%20Contractive%20Linear%20Logic.pdf) |
| 0605 | [数位奇偶换底问题](./growth-rate-zh/数位奇偶换底问题.pdf) | [Digit-Sum Parity under Change of Base](./growth-rate-en/0605%20Digit-Sum%20Parity%20under%20Change%20of%20Base.pdf) |
| 0607 | [数对齐次避锥问题](./growth-rate-zh/数对齐次避锥问题.pdf) | [The Cone-Avoidance Problem for Homogeneous Sets of Pairs](./growth-rate-en/0607%20The%20Cone-Avoidance%20Problem%20for%20Homogeneous%20Sets%20of%20Pairs.pdf) |
| 0608 | [数据复位有界问题的计算复杂度](./growth-rate-zh/数据复位有界问题的计算复杂度.pdf) | [The Computational Complexity of Boundedness for Data Reset Nets](./growth-rate-en/0608%20The%20Computational%20Complexity%20of%20Boundedness%20for%20Data%20Reset%20Nets.pdf) |
| 0610 | [数据自动机问题的计算复杂度](./growth-rate-zh/数据自动机问题的计算复杂度.pdf) | [The Computational Complexity of the Data Automaton Problem](./growth-rate-en/0610%20The%20Computational%20Complexity%20of%20the%20Data%20Automaton%20Problem.pdf) |
| 0622 | [文法双模拟问题的计算复杂度](./growth-rate-zh/文法双模拟问题的计算复杂度.pdf) | [Computational Complexity of the Grammar Bisimilarity Problem](./growth-rate-en/0622%20Computational%20Complexity%20of%20the%20Grammar%20Bisimilarity%20Problem.pdf) |
| 0627 | [新名网覆盖问题的计算复杂度](./growth-rate-zh/新名网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Coverability in Fresh-Name Nets](./growth-rate-en/0627%20The%20Computational%20Complexity%20of%20Coverability%20in%20Fresh-Name%20Nets.pdf) |
| 0628 | [方块描述复杂性问题](./growth-rate-zh/方块描述复杂性问题.pdf) | [The Description Complexity of Square Tile Patterns](./growth-rate-en/0628%20The%20Description%20Complexity%20of%20Square%20Tile%20Patterns.pdf) |
| 0630 | [方程参数奇偶问题](./growth-rate-zh/方程参数奇偶问题.pdf) | [The Equation Parameter Parity Problem](./growth-rate-en/0630%20The%20Equation%20Parameter%20Parity%20Problem.pdf) |
| 0637 | [无序网终止问题的计算复杂度](./growth-rate-zh/无序网终止问题的计算复杂度.pdf) | [Computational Complexity of Termination for Unordered Data Nets](./growth-rate-en/0637%20Computational%20Complexity%20of%20Termination%20for%20Unordered%20Data%20Nets.pdf) |
| 0638 | [无序网覆盖问题的计算复杂度](./growth-rate-zh/无序网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Coverability for Unordered Data Nets](./growth-rate-en/0638%20The%20Computational%20Complexity%20of%20Coverability%20for%20Unordered%20Data%20Nets.pdf) |
| 0650 | [无限棋有限步杀问题](./growth-rate-zh/无限棋有限步杀问题.pdf) | [The Mate-in-n Problem in Infinite Chess](./growth-rate-en/0650%20The%20Mate-in-n%20Problem%20in%20Infinite%20Chess.pdf) |
| 0653 | [无限词寄存问题的计算复杂度](./growth-rate-zh/无限词寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Infinite-Word Register Problem](./growth-rate-en/0653%20The%20Computational%20Complexity%20of%20the%20Infinite-Word%20Register%20Problem.pdf) |
| 0655 | [时弧网有界问题的计算复杂度](./growth-rate-zh/时弧网有界问题的计算复杂度.pdf) | [Computational Complexity of Boundedness for Timed-Arc Nets](./growth-rate-en/0655%20Computational%20Complexity%20of%20Boundedness%20for%20Timed-Arc%20Nets.pdf) |
| 0656 | [时弧网终止问题的计算复杂度](./growth-rate-zh/时弧网终止问题的计算复杂度.pdf) | [The Computational Complexity of Termination for Timed-Arc Petri Nets](./growth-rate-en/0656%20The%20Computational%20Complexity%20of%20Termination%20for%20Timed-Arc%20Petri%20Nets.pdf) |
| 0657 | [时弧网覆盖问题的计算复杂度](./growth-rate-zh/时弧网覆盖问题的计算复杂度.pdf) | [Computational Complexity of Coverability in Timed-Arc Petri Nets](./growth-rate-en/0657%20Computational%20Complexity%20of%20Coverability%20in%20Timed-Arc%20Petri%20Nets.pdf) |
| 0658 | [普通网可达问题的计算复杂度](./growth-rate-zh/普通网可达问题的计算复杂度.pdf) | [The Computational Complexity of Reachability in Ordinary Petri Nets](./growth-rate-en/0658%20The%20Computational%20Complexity%20of%20Reachability%20in%20Ordinary%20Petri%20Nets.pdf) |
| 0660 | [最大模型偶基问题的计算复杂度](./growth-rate-zh/最大模型偶基问题的计算复杂度.pdf) | [The Computational Complexity of Even Cardinality of a Largest Model](./growth-rate-en/0660%20The%20Computational%20Complexity%20of%20Even%20Cardinality%20of%20a%20Largest%20Model.pdf) |
| 0661 | [最大模型唯一问题的计算复杂度](./growth-rate-zh/最大模型唯一问题的计算复杂度.pdf) | [Computational Complexity of the Unique Largest-Model Problem](./growth-rate-en/0661%20Computational%20Complexity%20of%20the%20Unique%20Largest-Model%20Problem.pdf) |
| 0662 | [最大模型奇偶问题的计算复杂度](./growth-rate-zh/最大模型奇偶问题的计算复杂度.pdf) | [The Computational Complexity of Maximum-Model Parity](./growth-rate-en/0662%20The%20Computational%20Complexity%20of%20Maximum-Model%20Parity.pdf) |
| 0663 | [最大模型比数问题的计算复杂度](./growth-rate-zh/最大模型比数问题的计算复杂度.pdf) | [Computational Complexity of Comparing Maximum-Model Counts](./growth-rate-en/0663%20Computational%20Complexity%20of%20Comparing%20Maximum-Model%20Counts.pdf) |
| 0664 | [最大模型等数问题的计算复杂度](./growth-rate-zh/最大模型等数问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Maximum-Model Counts](./growth-rate-en/0664%20The%20Computational%20Complexity%20of%20Comparing%20Maximum-Model%20Counts.pdf) |
| 0669 | [最小禁图去重问题](./growth-rate-zh/最小禁图去重问题.pdf) | [Deduplicating Minimal Forbidden Minors](./growth-rate-en/0669%20Deduplicating%20Minimal%20Forbidden%20Minors.pdf) |
| 0672 | [最左网控问题的计算复杂度](./growth-rate-zh/最左网控问题的计算复杂度.pdf) | [The Computational Complexity of the Leftmost Petri Net Control Problem](./growth-rate-en/0672%20The%20Computational%20Complexity%20of%20the%20Leftmost%20Petri%20Net%20Control%20Problem.pdf) |
| 0686 | [有序培氏有界问题的计算复杂度](./growth-rate-zh/有序培氏有界问题的计算复杂度.pdf) | [The Computational Complexity of Boundedness for Ordered Petri Data Nets](./growth-rate-en/0686%20The%20Computational%20Complexity%20of%20Boundedness%20for%20Ordered%20Petri%20Data%20Nets.pdf) |
| 0687 | [有序培氏终止问题的计算复杂度](./growth-rate-zh/有序培氏终止问题的计算复杂度.pdf) | [Computational Complexity of Termination in Ordered Petri Data Nets](./growth-rate-en/0687%20Computational%20Complexity%20of%20Termination%20in%20Ordered%20Petri%20Data%20Nets.pdf) |
| 0688 | [有序培氏覆盖问题的计算复杂度](./growth-rate-zh/有序培氏覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Petri Data Net Coverability](./growth-rate-en/0688%20The%20Computational%20Complexity%20of%20Ordered%20Petri%20Data%20Net%20Coverability.pdf) |
| 0689 | [有序数据终止问题的计算复杂度](./growth-rate-zh/有序数据终止问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Data Net Termination](./growth-rate-en/0689%20The%20Computational%20Complexity%20of%20Ordered%20Data%20Net%20Termination.pdf) |
| 0690 | [有序数据覆盖问题的计算复杂度](./growth-rate-zh/有序数据覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Data Coverability](./growth-rate-en/0690%20The%20Computational%20Complexity%20of%20Ordered%20Data%20Coverability.pdf) |
| 0692 | [有序猜散问题的计算复杂度](./growth-rate-zh/有序猜散问题的计算复杂度.pdf) | [The Computational Complexity of Ordered Guess-and-Spread Emptiness](./growth-rate-en/0692%20The%20Computational%20Complexity%20of%20Ordered%20Guess-and-Spread%20Emptiness.pdf) |
| 0694 | [有损信道可达问题的计算复杂度](./growth-rate-zh/有损信道可达问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Channel Reachability](./growth-rate-en/0694%20The%20Computational%20Complexity%20of%20Lossy%20Channel%20Reachability.pdf) |
| 0695 | [有损信道终止问题的计算复杂度](./growth-rate-zh/有损信道终止问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Channel Termination](./growth-rate-en/0695%20The%20Computational%20Complexity%20of%20Lossy%20Channel%20Termination.pdf) |
| 0696 | [有损分支系统问题的计算复杂度](./growth-rate-zh/有损分支系统问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Branching Systems](./growth-rate-en/0696%20The%20Computational%20Complexity%20of%20Lossy%20Branching%20Systems.pdf) |
| 0699 | [有损机可达问题的计算复杂度](./growth-rate-zh/有损机可达问题的计算复杂度.pdf) | [Computational Complexity of Reachability in Lossy Counter Machines](./growth-rate-en/0699%20Computational%20Complexity%20of%20Reachability%20in%20Lossy%20Counter%20Machines.pdf) |
| 0700 | [有损机终止问题的计算复杂度](./growth-rate-zh/有损机终止问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Counter Machine Termination](./growth-rate-en/0700%20The%20Computational%20Complexity%20of%20Lossy%20Counter%20Machine%20Termination.pdf) |
| 0701 | [有损重写可达问题的计算复杂度](./growth-rate-zh/有损重写可达问题的计算复杂度.pdf) | [The Computational Complexity of Lossy Rewrite Reachability](./growth-rate-en/0701%20The%20Computational%20Complexity%20of%20Lossy%20Rewrite%20Reachability.pdf) |
| 0702 | [有损重写终止问题的计算复杂度](./growth-rate-zh/有损重写终止问题的计算复杂度.pdf) | [The Computational Complexity of Termination for Lossy Rewriting](./growth-rate-en/0702%20The%20Computational%20Complexity%20of%20Termination%20for%20Lossy%20Rewriting.pdf) |
| 0704 | [有界路广播问题的计算复杂度](./growth-rate-zh/有界路广播问题的计算复杂度.pdf) | [The Computational Complexity of Bounded-Path Broadcast Coverability](./growth-rate-en/0704%20The%20Computational%20Complexity%20of%20Bounded-Path%20Broadcast%20Coverability.pdf) |
| 0714 | [有限时序满足问题的计算复杂度](./growth-rate-zh/有限时序满足问题的计算复杂度.pdf) | [The Computational Complexity of Finite Timed Satisfiability](./growth-rate-en/0714%20The%20Computational%20Complexity%20of%20Finite%20Timed%20Satisfiability.pdf) |
| 0715 | [有限时模态问题的计算复杂度](./growth-rate-zh/有限时模态问题的计算复杂度.pdf) | [Computational Complexity of the Finite-Time Modal Problem](./growth-rate-en/0715%20Computational%20Complexity%20of%20the%20Finite-Time%20Modal%20Problem.pdf) |
| 0717 | [有限树寄存问题的计算复杂度](./growth-rate-zh/有限树寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Finite-Tree Register Problem](./growth-rate-en/0717%20The%20Computational%20Complexity%20of%20the%20Finite-Tree%20Register%20Problem.pdf) |
| 0720 | [有限状态满足问题的计算复杂度](./growth-rate-zh/有限状态满足问题的计算复杂度.pdf) | [The Computational Complexity of Finite-State Satisfiability](./growth-rate-en/0720%20The%20Computational%20Complexity%20of%20Finite-State%20Satisfiability.pdf) |
| 0724 | [有限类型集问题的计算复杂度](./growth-rate-zh/有限类型集问题的计算复杂度.pdf) | [The Computational Complexity of Finite-Type Sets](./growth-rate-en/0724%20The%20Computational%20Complexity%20of%20Finite-Type%20Sets.pdf) |
| 0725 | [有限网包含问题的计算复杂度](./growth-rate-zh/有限网包含问题的计算复杂度.pdf) | [Computational Complexity of Finite Net Containment](./growth-rate-en/0725%20Computational%20Complexity%20of%20Finite%20Net%20Containment.pdf) |
| 0726 | [有限网相等问题的计算复杂度](./growth-rate-zh/有限网相等问题的计算复杂度.pdf) | [The Computational Complexity of Finite Petri-Net Equality](./growth-rate-en/0726%20The%20Computational%20Complexity%20of%20Finite%20Petri-Net%20Equality.pdf) |
| 0731 | [有限迹包含问题的计算复杂度](./growth-rate-zh/有限迹包含问题的计算复杂度.pdf) | [Computational Complexity of Finite Trace Inclusion](./growth-rate-en/0731%20Computational%20Complexity%20of%20Finite%20Trace%20Inclusion.pdf) |
| 0736 | [未来冻结式问题的计算复杂度](./growth-rate-zh/未来冻结式问题的计算复杂度.pdf) | [The Computational Complexity of Future Freeze Satisfiability](./growth-rate-en/0736%20The%20Computational%20Complexity%20of%20Future%20Freeze%20Satisfiability.pdf) |
| 0749 | [栈加向量系问题的计算复杂度](./growth-rate-zh/栈加向量系问题的计算复杂度.pdf) | [Computational Complexity of Pushdown Vector Addition Systems](./growth-rate-en/0749%20Computational%20Complexity%20of%20Pushdown%20Vector%20Addition%20Systems.pdf) |
| 0750 | [栈同步检测问题的计算复杂度](./growth-rate-zh/栈同步检测问题的计算复杂度.pdf) | [The Computational Complexity of Stack-Synchronized Model Checking](./growth-rate-en/0750%20The%20Computational%20Complexity%20of%20Stack-Synchronized%20Model%20Checking.pdf) |
| 0752 | [树序冻结问题的计算复杂度](./growth-rate-zh/树序冻结问题的计算复杂度.pdf) | [The Computational Complexity of Tree-Ordered Freeze Logic](./growth-rate-en/0752%20The%20Computational%20Complexity%20of%20Tree-Ordered%20Freeze%20Logic.pdf) |
| 0760 | [格相干逻辑问题的计算复杂度](./growth-rate-zh/格相干逻辑问题的计算复杂度.pdf) | [Computational Complexity of the Lattice Relevance Logic Problem](./growth-rate-en/0760%20Computational%20Complexity%20of%20the%20Lattice%20Relevance%20Logic%20Problem.pdf) |
| 0762 | [棋局超算术对手问题](./growth-rate-zh/棋局超算术对手问题.pdf) | [The Problem of Hyperarithmetical Opponents in Infinite Chess](./growth-rate-en/0762%20The%20Problem%20of%20Hyperarithmetical%20Opponents%20in%20Infinite%20Chess.pdf) |
| 0763 | [森林分离合取问题的计算复杂度](./growth-rate-zh/森林分离合取问题的计算复杂度.pdf) | [Computational Complexity of the Forest Separating Conjunction Problem](./growth-rate-en/0763%20Computational%20Complexity%20of%20the%20Forest%20Separating%20Conjunction%20Problem.pdf) |
| 0764 | [概率终稳定问题的计算复杂度](./growth-rate-zh/概率终稳定问题的计算复杂度.pdf) | [The Computational Complexity of Probabilistic Eventual Stabilization](./growth-rate-en/0764%20The%20Computational%20Complexity%20of%20Probabilistic%20Eventual%20Stabilization.pdf) |

</details>

<details>
<summary>计算复杂度、归约与可计算性 · 0765–1143（79 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0765 | [模态全局蕴问题的计算复杂度](./growth-rate-zh/模态全局蕴问题的计算复杂度.pdf) | [The Computational Complexity of Global Modal Entailment](./growth-rate-en/0765%20The%20Computational%20Complexity%20of%20Global%20Modal%20Entailment.pdf) |
| 0766 | [模态堆分离问题的计算复杂度](./growth-rate-zh/模态堆分离问题的计算复杂度.pdf) | [Computational Complexity of the Modal Heap Separation Problem](./growth-rate-en/0766%20Computational%20Complexity%20of%20the%20Modal%20Heap%20Separation%20Problem.pdf) |
| 0774 | [正则波斯特问题的计算复杂度](./growth-rate-zh/正则波斯特问题的计算复杂度.pdf) | [The Computational Complexity of the Regular Post Embedding Problem](./growth-rate-en/0774%20The%20Computational%20Complexity%20of%20the%20Regular%20Post%20Embedding%20Problem.pdf) |
| 0775 | [正则补等价问题的计算复杂度](./growth-rate-zh/正则补等价问题的计算复杂度.pdf) | [Computational Complexity of Regular Expression Equivalence with Complement](./growth-rate-en/0775%20Computational%20Complexity%20of%20Regular%20Expression%20Equivalence%20with%20Complement.pdf) |
| 0780 | [正数值规划问题的计算复杂度](./growth-rate-zh/正数值规划问题的计算复杂度.pdf) | [The Computational Complexity of Positive Numeric Planning](./growth-rate-en/0780%20The%20Computational%20Complexity%20of%20Positive%20Numeric%20Planning.pdf) |
| 0787 | [歧义语含入问题的计算复杂度](./growth-rate-zh/歧义语含入问题的计算复杂度.pdf) | [Computational Complexity of Language Inclusion for Boundedly Ambiguous VASS](./growth-rate-en/0787%20Computational%20Complexity%20of%20Language%20Inclusion%20for%20Boundedly%20Ambiguous%20VASS.pdf) |
| 0788 | [歧义语等价问题的计算复杂度](./growth-rate-zh/歧义语等价问题的计算复杂度.pdf) | [The Computational Complexity of Language Equivalence under Bounded Ambiguity](./growth-rate-en/0788%20The%20Computational%20Complexity%20of%20Language%20Equivalence%20under%20Bounded%20Ambiguity.pdf) |
| 0792 | [沙堆单点崩塌问题](./growth-rate-zh/沙堆单点崩塌问题.pdf) | [The Single-Site Toppling Problem for Sandpiles](./growth-rate-en/0792%20The%20Single-Site%20Toppling%20Problem%20for%20Sandpiles.pdf) |
| 0796 | [消息群协议问题的计算复杂度](./growth-rate-zh/消息群协议问题的计算复杂度.pdf) | [Computational Complexity of the Message-Passing Population Protocol Problem](./growth-rate-en/0796%20Computational%20Complexity%20of%20the%20Message-Passing%20Population%20Protocol%20Problem.pdf) |
| 0798 | [深度界进程问题的计算复杂度](./growth-rate-zh/深度界进程问题的计算复杂度.pdf) | [The Complexity of the Depth-Bounded Process Problem](./growth-rate-en/0798%20The%20Complexity%20of%20the%20Depth-Bounded%20Process%20Problem.pdf) |
| 0812 | [猜散寄存问题的计算复杂度](./growth-rate-zh/猜散寄存问题的计算复杂度.pdf) | [The Computational Complexity of the Guess-and-Spread Register Problem](./growth-rate-en/0812%20The%20Computational%20Complexity%20of%20the%20Guess-and-Spread%20Register%20Problem.pdf) |
| 0828 | [生命游戏逆步问题](./growth-rate-zh/生命游戏逆步问题.pdf) | [The One-Step Preimage Problem in the Game of Life](./growth-rate-en/0828%20The%20One-Step%20Preimage%20Problem%20in%20the%20Game%20of%20Life.pdf) |
| 0837 | [相干合取问题的计算复杂度](./growth-rate-zh/相干合取问题的计算复杂度.pdf) | [Computational Complexity of the Relevant Conjunction Problem](./growth-rate-en/0837%20Computational%20Complexity%20of%20the%20Relevant%20Conjunction%20Problem.pdf) |
| 0838 | [相邻一阶逻辑问题的计算复杂度](./growth-rate-zh/相邻一阶逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Satisfiability in Adjacent First-Order Logic](./growth-rate-en/0838%20The%20Computational%20Complexity%20of%20Satisfiability%20in%20Adjacent%20First-Order%20Logic.pdf) |
| 0842 | [省略全类同问题的计算复杂度](./growth-rate-zh/省略全类同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Omission Classes](./growth-rate-en/0842%20The%20Computational%20Complexity%20of%20Equality%20of%20Omission%20Classes.pdf) |
| 0843 | [省略全类含问题的计算复杂度](./growth-rate-zh/省略全类含问题的计算复杂度.pdf) | [Computational Complexity of Full Omission-Class Inclusion](./growth-rate-en/0843%20Computational%20Complexity%20of%20Full%20Omission-Class%20Inclusion.pdf) |
| 0844 | [省略总数偶问题的计算复杂度](./growth-rate-zh/省略总数偶问题的计算复杂度.pdf) | [The Computational Complexity of Deciding Whether the Total Number of Avoiding Tables Is Even](./growth-rate-en/0844%20The%20Computational%20Complexity%20of%20Deciding%20Whether%20the%20Total%20Number%20of%20Avoiding%20Tables%20Is%20.pdf) |
| 0845 | [省略总量同问题的计算复杂度](./growth-rate-zh/省略总量同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Omission Totals](./growth-rate-en/0845%20Computational%20Complexity%20of%20Equality%20of%20Omission%20Totals.pdf) |
| 0846 | [省略总量比问题的计算复杂度](./growth-rate-zh/省略总量比问题的计算复杂度.pdf) | [The Computational Complexity of Comparing Omission Totals](./growth-rate-en/0846%20The%20Computational%20Complexity%20of%20Comparing%20Omission%20Totals.pdf) |
| 0847 | [省略最大偶阶问题的计算复杂度](./growth-rate-zh/省略最大偶阶问题的计算复杂度.pdf) | [Computational Complexity of the Even Maximum Omission Problem](./growth-rate-en/0847%20Computational%20Complexity%20of%20the%20Even%20Maximum%20Omission%20Problem.pdf) |
| 0848 | [省略最大同问题的计算复杂度](./growth-rate-zh/省略最大同问题的计算复杂度.pdf) | [The Computational Complexity of Equality of Maximal Omission Families](./growth-rate-en/0848%20The%20Computational%20Complexity%20of%20Equality%20of%20Maximal%20Omission%20Families.pdf) |
| 0849 | [省略最大含问题的计算复杂度](./growth-rate-zh/省略最大含问题的计算复杂度.pdf) | [Computational Complexity of Maximum Omission-Class Inclusion](./growth-rate-en/0849%20Computational%20Complexity%20of%20Maximum%20Omission-Class%20Inclusion.pdf) |
| 0850 | [省略最大唯一问题的计算复杂度](./growth-rate-zh/省略最大唯一问题的计算复杂度.pdf) | [The Computational Complexity of Unique Maximum Avoidance](./growth-rate-en/0850%20The%20Computational%20Complexity%20of%20Unique%20Maximum%20Avoidance.pdf) |
| 0851 | [省略最大谱问题的计算复杂度](./growth-rate-zh/省略最大谱问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Omission Spectra](./growth-rate-en/0851%20Computational%20Complexity%20of%20Equality%20of%20Maximum%20Omission%20Spectra.pdf) |
| 0852 | [省略最大量偶问题的计算复杂度](./growth-rate-zh/省略最大量偶问题的计算复杂度.pdf) | [The Computational Complexity of Evenness at the Maximum Omission Level](./growth-rate-en/0852%20The%20Computational%20Complexity%20of%20Evenness%20at%20the%20Maximum%20Omission%20Level.pdf) |
| 0853 | [省略最大量比问题的计算复杂度](./growth-rate-zh/省略最大量比问题的计算复杂度.pdf) | [Computational Complexity of Comparing Maximum Omission Counts](./growth-rate-en/0853%20Computational%20Complexity%20of%20Comparing%20Maximum%20Omission%20Counts.pdf) |
| 0854 | [省略谱包含问题的计算复杂度](./growth-rate-zh/省略谱包含问题的计算复杂度.pdf) | [The Computational Complexity of Inclusion of Omission Spectra](./growth-rate-en/0854%20The%20Computational%20Complexity%20of%20Inclusion%20of%20Omission%20Spectra.pdf) |
| 0855 | [省略谱等同问题的计算复杂度](./growth-rate-zh/省略谱等同问题的计算复杂度.pdf) | [Computational Complexity of Omission Spectrum Equality](./growth-rate-en/0855%20Computational%20Complexity%20of%20Omission%20Spectrum%20Equality.pdf) |
| 0867 | [票据合取问题的计算复杂度](./growth-rate-zh/票据合取问题的计算复杂度.pdf) | [Computational Complexity of Conjunction in Ticket Entailment](./growth-rate-en/0867%20Computational%20Complexity%20of%20Conjunction%20in%20Ticket%20Entailment.pdf) |
| 0869 | [禁图停机计数问题](./growth-rate-zh/禁图停机计数问题.pdf) | [The Forbidden-Graph Halting Count Problem](./growth-rate-en/0869%20The%20Forbidden-Graph%20Halting%20Count%20Problem.pdf) |
| 0870 | [禁图清单不可求问题](./growth-rate-zh/禁图清单不可求问题.pdf) | [The Noncomputability of Extracting Excluded-Minor Lists](./growth-rate-en/0870%20The%20Noncomputability%20of%20Extracting%20Excluded-Minor%20Lists.pdf) |
| 0885 | [等待全同步问题的计算复杂度](./growth-rate-zh/等待全同步问题的计算复杂度.pdf) | [The Computational Complexity of Wait-Only Full Synchronization](./growth-rate-en/0885%20The%20Computational%20Complexity%20of%20Wait-Only%20Full%20Synchronization.pdf) |
| 0886 | [策略上下文问题的计算复杂度](./growth-rate-zh/策略上下文问题的计算复杂度.pdf) | [The Computational Complexity of Model Checking with Strategy Contexts](./growth-rate-en/0886%20The%20Computational%20Complexity%20of%20Model%20Checking%20with%20Strategy%20Contexts.pdf) |
| 0891 | [类型约化问题的计算复杂度](./growth-rate-zh/类型约化问题的计算复杂度.pdf) | [The Computational Complexity of Typed Reduction](./growth-rate-en/0891%20The%20Computational%20Complexity%20of%20Typed%20Reduction.pdf) |
| 0894 | [类记忆空性问题的计算复杂度](./growth-rate-zh/类记忆空性问题的计算复杂度.pdf) | [The Computational Complexity of Emptiness for Class Memory Automata](./growth-rate-en/0894%20The%20Computational%20Complexity%20of%20Emptiness%20for%20Class%20Memory%20Automata.pdf) |
| 0906 | [紧树性质问题的计算复杂度](./growth-rate-zh/紧树性质问题的计算复杂度.pdf) | [The Computational Complexity of the Tight Tree Property](./growth-rate-en/0906%20The%20Computational%20Complexity%20of%20the%20Tight%20Tree%20Property.pdf) |
| 0909 | [约束多集有界问题的计算复杂度](./growth-rate-zh/约束多集有界问题的计算复杂度.pdf) | [The Computational Complexity of Constrained Multiset Boundedness](./growth-rate-en/0909%20The%20Computational%20Complexity%20of%20Constrained%20Multiset%20Boundedness.pdf) |
| 0910 | [约束多集终止问题的计算复杂度](./growth-rate-zh/约束多集终止问题的计算复杂度.pdf) | [The Computational Complexity of Constrained Multiset Termination](./growth-rate-en/0910%20The%20Computational%20Complexity%20of%20Constrained%20Multiset%20Termination.pdf) |
| 0911 | [约束多集覆盖问题的计算复杂度](./growth-rate-zh/约束多集覆盖问题的计算复杂度.pdf) | [Computational Complexity of Constrained Multiset Coverability](./growth-rate-en/0911%20Computational%20Complexity%20of%20Constrained%20Multiset%20Coverability.pdf) |
| 0913 | [纯线性序问题的计算复杂度](./growth-rate-zh/纯线性序问题的计算复杂度.pdf) | [Computational Complexity of the Pure Linear-Order Problem](./growth-rate-en/0913%20Computational%20Complexity%20of%20the%20Pure%20Linear-Order%20Problem.pdf) |
| 0919 | [组件可实现问题的计算复杂度](./growth-rate-zh/组件可实现问题的计算复杂度.pdf) | [Computational Complexity of Component Achievability](./growth-rate-en/0919%20Computational%20Complexity%20of%20Component%20Achievability.pdf) |
| 0927 | [网控文法问题的计算复杂度](./growth-rate-zh/网控文法问题的计算复杂度.pdf) | [The Computational Complexity of Net-Controlled Grammars](./growth-rate-en/0927%20The%20Computational%20Complexity%20of%20Net-Controlled%20Grammars.pdf) |
| 0928 | [群协正确性问题的计算复杂度](./growth-rate-zh/群协正确性问题的计算复杂度.pdf) | [The Computational Complexity of Population-Protocol Correctness](./growth-rate-en/0928%20The%20Computational%20Complexity%20of%20Population-Protocol%20Correctness.pdf) |
| 0929 | [群协良定义问题的计算复杂度](./growth-rate-zh/群协良定义问题的计算复杂度.pdf) | [Computational Complexity of Well-Specification for Population Protocols](./growth-rate-en/0929%20Computational%20Complexity%20of%20Well-Specification%20for%20Population%20Protocols.pdf) |
| 0930 | [群协静默问题的计算复杂度](./growth-rate-zh/群协静默问题的计算复杂度.pdf) | [The Computational Complexity of Silence in Population Protocols](./growth-rate-en/0930%20The%20Computational%20Complexity%20of%20Silence%20in%20Population%20Protocols.pdf) |
| 0941 | [自然序着色问题的计算复杂度](./growth-rate-zh/自然序着色问题的计算复杂度.pdf) | [Computational Complexity of Coloring the Natural Order](./growth-rate-en/0941%20Computational%20Complexity%20of%20Coloring%20the%20Natural%20Order.pdf) |
| 0949 | [蕴涵合取问题的计算复杂度](./growth-rate-zh/蕴涵合取问题的计算复杂度.pdf) | [Computational Complexity of the Implication–Conjunction Problem](./growth-rate-en/0949%20Computational%20Complexity%20of%20the%20Implication%20Conjunction%20Problem.pdf) |
| 0950 | [蕴涵指数证明问题的计算复杂度](./growth-rate-zh/蕴涵指数证明问题的计算复杂度.pdf) | [Computational Complexity of Provability with Implication and the Exponential](./growth-rate-en/0950%201%20Formal%20Problem%20and%20Main%20Results.pdf) |
| 0955 | [衰老树可达问题的计算复杂度](./growth-rate-zh/衰老树可达问题的计算复杂度.pdf) | [Computational Complexity of Senescent-Tree Reachability](./growth-rate-en/0955%20Computational%20Complexity%20of%20Senescent-Tree%20Reachability.pdf) |
| 0962 | [计数证明核验问题的计算复杂度](./growth-rate-zh/计数证明核验问题的计算复杂度.pdf) | [Computational Complexity of Counting-Proof Checking](./growth-rate-en/0962%201%20Main%20Results%20and%20Scope.pdf) |
| 0963 | [计数迹全称问题的计算复杂度](./growth-rate-zh/计数迹全称问题的计算复杂度.pdf) | [The Computational Complexity of One-Counter Trace Universality](./growth-rate-en/0963%20The%20Computational%20Complexity%20of%20One-Counter%20Trace%20Universality.pdf) |
| 0964 | [计算树检验问题的计算复杂度](./growth-rate-zh/计算树检验问题的计算复杂度.pdf) | [The Computational Complexity of Computation-Tree Model Checking](./growth-rate-en/0964%20The%20Computational%20Complexity%20of%20Computation-Tree%20Model%20Checking.pdf) |
| 0980 | [超图总数奇偶问题的计算复杂度](./growth-rate-zh/超图总数奇偶问题的计算复杂度.pdf) | [Computational Complexity of the Total-Parity Problem for Hypergraphs](./growth-rate-en/0980%20Computational%20Complexity%20of%20the%20Total-Parity%20Problem%20for%20Hypergraphs.pdf) |
| 0981 | [超图最大偶阶问题的计算复杂度](./growth-rate-zh/超图最大偶阶问题的计算复杂度.pdf) | [Computational Complexity of the Even Maximum Hypergraph Order Problem](./growth-rate-en/0981%20Computational%20Complexity%20of%20the%20Even%20Maximum%20Hypergraph%20Order%20Problem.pdf) |
| 0982 | [超图最大包含问题的计算复杂度](./growth-rate-zh/超图最大包含问题的计算复杂度.pdf) | [The Computational Complexity of Hypergraph Maximum-Family Inclusion](./growth-rate-en/0982%20The%20Computational%20Complexity%20of%20Hypergraph%20Maximum-Family%20Inclusion.pdf) |
| 0983 | [超图最大同问题的计算复杂度](./growth-rate-zh/超图最大同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Hypergraph Families](./growth-rate-en/0983%20Computational%20Complexity%20of%20Equality%20of%20Maximum%20Hypergraph%20Families.pdf) |
| 0984 | [超图最大唯一问题的计算复杂度](./growth-rate-zh/超图最大唯一问题的计算复杂度.pdf) | [The Computational Complexity of Hypergraph Maximum Uniqueness](./growth-rate-en/0984%20The%20Computational%20Complexity%20of%20Hypergraph%20Maximum%20Uniqueness.pdf) |
| 0985 | [超图最大奇偶问题的计算复杂度](./growth-rate-zh/超图最大奇偶问题的计算复杂度.pdf) | [Computational Complexity of the Maximum-Parity Problem for Hypergraphs](./growth-rate-en/0985%20Computational%20Complexity%20of%20the%20Maximum-Parity%20Problem%20for%20Hypergraphs.pdf) |
| 0986 | [超图最大比数问题的计算复杂度](./growth-rate-zh/超图最大比数问题的计算复杂度.pdf) | [Computational Complexity of Comparing Maximum Hypergraph Counts](./growth-rate-en/0986%20Computational%20Complexity%20of%20Comparing%20Maximum%20Hypergraph%20Counts.pdf) |
| 0987 | [超图最大谱同问题的计算复杂度](./growth-rate-zh/超图最大谱同问题的计算复杂度.pdf) | [Computational Complexity of Equality of Maximum Hypergraph Spectra](./growth-rate-en/0987%20Computational%20Complexity%20of%20Equality%20of%20Maximum%20Hypergraph%20Spectra.pdf) |
| 0989 | [超图比数问题的计算复杂度](./growth-rate-zh/超图比数问题的计算复杂度.pdf) | [Computational Complexity of the Hypergraph Counting Comparison Problem](./growth-rate-en/0989%20Computational%20Complexity%20of%20the%20Hypergraph%20Counting%20Comparison%20Problem.pdf) |
| 0990 | [超图等数问题的计算复杂度](./growth-rate-zh/超图等数问题的计算复杂度.pdf) | [The Computational Complexity of Hypergraph Equinumerosity](./growth-rate-en/0990%20The%20Computational%20Complexity%20of%20Hypergraph%20Equinumerosity.pdf) |
| 0991 | [超图规模谱同问题的计算复杂度](./growth-rate-zh/超图规模谱同问题的计算复杂度.pdf) | [Computational Complexity of Hypergraph Size-Spectrum Equality](./growth-rate-en/0991%20Computational%20Complexity%20of%20Hypergraph%20Size-Spectrum%20Equality.pdf) |
| 0992 | [超图规模谱含问题的计算复杂度](./growth-rate-zh/超图规模谱含问题的计算复杂度.pdf) | [Computational Complexity of Size-Spectrum Inclusion for Hypergraphs](./growth-rate-en/0992%20Computational%20Complexity%20of%20Size-Spectrum%20Inclusion%20for%20Hypergraphs.pdf) |
| 1010 | [路径比较查询问题的计算复杂度](./growth-rate-zh/路径比较查询问题的计算复杂度.pdf) | [Computational Complexity of Path-Comparison Queries](./growth-rate-en/1010%20Computational%20Complexity%20of%20Path-Comparison%20Queries.pdf) |
| 1011 | [轨迹模型检测问题的计算复杂度](./growth-rate-zh/轨迹模型检测问题的计算复杂度.pdf) | [Computational Complexity of Trace Model Checking](./growth-rate-en/1011%20Computational%20Complexity%20of%20Trace%20Model%20Checking.pdf) |
| 1012 | [转移网覆盖问题的计算复杂度](./growth-rate-zh/转移网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Coverability in Transfer Petri Nets](./growth-rate-en/1012%20The%20Computational%20Complexity%20of%20Coverability%20in%20Transfer%20Petri%20Nets.pdf) |
| 1013 | [辅助森林逻辑问题的计算复杂度](./growth-rate-zh/辅助森林逻辑问题的计算复杂度.pdf) | [Computational Complexity of the Auxiliary Forest Logic Problem](./growth-rate-en/1013%20Computational%20Complexity%20of%20the%20Auxiliary%20Forest%20Logic%20Problem.pdf) |
| 1047 | [递归轨迹逻辑问题的计算复杂度](./growth-rate-zh/递归轨迹逻辑问题的计算复杂度.pdf) | [The Computational Complexity of Recursive Trace Logic](./growth-rate-en/1047%20The%20Computational%20Complexity%20of%20Recursive%20Trace%20Logic.pdf) |
| 1055 | [配对函数问题的计算复杂度](./growth-rate-zh/配对函数问题的计算复杂度.pdf) | [Computational Complexity of the Pairing Function Problem](./growth-rate-en/1055%20Computational%20Complexity%20of%20the%20Pairing%20Function%20Problem.pdf) |
| 1059 | [重置网覆盖问题的计算复杂度](./growth-rate-zh/重置网覆盖问题的计算复杂度.pdf) | [The Computational Complexity of Reset-Net Coverability](./growth-rate-en/1059%20The%20Computational%20Complexity%20of%20Reset-Net%20Coverability.pdf) |
| 1061 | [量化时序满足问题的计算复杂度](./growth-rate-zh/量化时序满足问题的计算复杂度.pdf) | [Computational Complexity of Quantified Temporal Satisfiability](./growth-rate-en/1061%20Computational%20Complexity%20of%20Quantified%20Temporal%20Satisfiability.pdf) |
| 1062 | [量化模态满足问题的计算复杂度](./growth-rate-zh/量化模态满足问题的计算复杂度.pdf) | [The Computational Complexity of Quantified Modal Satisfiability](./growth-rate-en/1062%20The%20Computational%20Complexity%20of%20Quantified%20Modal%20Satisfiability.pdf) |
| 1066 | [间隙紧树问题的计算复杂度](./growth-rate-zh/间隙紧树问题的计算复杂度.pdf) | [The Computational Complexity of the Gap-Tight Tree Problem](./growth-rate-en/1066%20The%20Computational%20Complexity%20of%20the%20Gap-Tight%20Tree%20Problem.pdf) |
| 1072 | [限缩查询推理问题的计算复杂度](./growth-rate-zh/限缩查询推理问题的计算复杂度.pdf) | [The Computational Complexity of Circumscribed Query Entailment](./growth-rate-en/1072%20The%20Computational%20Complexity%20of%20Circumscribed%20Query%20Entailment.pdf) |
| 1078 | [非交换推导问题的计算复杂度](./growth-rate-zh/非交换推导问题的计算复杂度.pdf) | [The Computational Complexity of Noncommutative Deducibility](./growth-rate-en/1078%20The%20Computational%20Complexity%20of%20Noncommutative%20Deducibility.pdf) |
| 1087 | [顶视双卵石问题的计算复杂度](./growth-rate-zh/顶视双卵石问题的计算复杂度.pdf) | [The Computational Complexity of the Top-View Two-Pebble Problem](./growth-rate-en/1087%20The%20Computational%20Complexity%20of%20the%20Top-View%20Two-Pebble%20Problem.pdf) |
| 1106 | [高阶布尔量化问题的计算复杂度](./growth-rate-zh/高阶布尔量化问题的计算复杂度.pdf) | [Computational Complexity of Higher-Order Boolean Quantification](./growth-rate-en/1106%201%20Problem%20parameters%20and%20main%20results.pdf) |
| 1143 | [Laver表迭代阈值与大基数阶数的对角下界](./growth-rate-zh/Laver表迭代阈值与大基数阶数的对角下界.pdf) | [Diagonal Lower Bounds for Iterated Laver Thresholds](./growth-rate-en/Diagonal_Lower_Bounds_for_Iterated_Laver_Thresholds.pdf) |

</details>

### 记号良序性

<details>
<summary>良序证明、良基展开与良序初段（39 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0017 | [BEAF的良定义扩展](./well-orderness-zh/BEAF的良定义扩展.pdf) | [BEAF beyond ε₀](./well-orderness-en/0017%20BEAF%20beyond.pdf) |
| 0024 | [BOCF序数记号](./well-orderness-zh/BOCF序数记号.pdf) | [Recursive Ordinal Notations for the Extended Buchholz Collapsing Function up to EBO](./well-orderness-en/0024%20Recursive%20Ordinal%20Notations%20for%20the%20Extended%20Buchholz%20Collapsing%20Function%20up%20to%20EBO.pdf) |
| 0048 | [Hyper-E记号的良序性](./well-orderness-zh/Hyper-E记号的良序性.pdf) | [Well-Foundedness and Separator Ordinals in Hyper-E Notation](./well-orderness-en/0048%20Well-Foundedness%20and%20Separator%20Ordinals%20in%20Hyper-E%20Notation.pdf) |
| 0068 | [MOCF序数记号](./well-orderness-zh/MOCF序数记号.pdf) | [A Recursive Ordinal Notation for Madore's Collapsing Function with Ordinal Indices](./well-orderness-en/0068%20A%20Recursive%20Ordinal%20Notation%20for%20Madore%20s%20Collapsing%20Function%20with%20Ordinal%20Indices.pdf) |
| 0093 | [Skolem指数函数的良序型](./well-orderness-zh/Skolem指数函数的良序型.pdf) | [The Well-Order Type of Skolem's Exponential Functions](./well-orderness-en/0093%20The%20Well-Order%20Type%20of%20Skolem%20s%20Exponential%20Functions.pdf) |
| 0123 | [ω次幂跳跃法序数超运算](./well-orderness-zh/ω次幂跳跃法序数超运算.pdf) | [Ordinal Hyperoperations by the Power-ω Method](./well-orderness-en/0123%20Ordinal%20Hyperoperations%20by%20the%20Power-%20omega%20Method%20Construction%20Limits%20and%20Well-Ordering.pdf) |
| 0126 | [一元序数串记号](./well-orderness-zh/一元序数串记号.pdf) | [Unary Ordinal Strings](./well-orderness-en/0126%20Unary%20Ordinal%20Strings.pdf) |
| 0175 | [乘ω法序数超运算](./well-orderness-zh/乘ω法序数超运算.pdf) | [The ×ω Method for Ordinal Hyperoperations](./well-orderness-en/0175%20The%20times%20omega%20Ordinal%20Hyperoperations%20Construction%20Limits%20and%20Well-Ordering.pdf) |
| 0176 | [乘二法序数超运算](./well-orderness-zh/乘二法序数超运算.pdf) | [The ×2 Method for Ordinal Hyperoperations](./well-orderness-en/0176%20The%202%20Method%20for%20Ordinal%20Hyperoperations%20Construction%20Limits%20and%20Well-Ordering.pdf) |
| 0180 | [二元最小折叠记号](./well-orderness-zh/二元最小折叠记号.pdf) | [A Minimal Binary Collapsing Notation](./well-orderness-en/0180%20A%20Minimal%20Binary%20Collapsing%20Notation.pdf) |
| 0191 | [二重四阶跳跃法序数超运算](./well-orderness-zh/二重四阶跳跃法序数超运算.pdf) | [Ordinal Hyperoperations by the x ↦ xˣ Method](./well-orderness-en/0191%20Ordinal%20Hyperoperations%20by%20the%202%20Method%20Construction%20Limits%20and%20Well-Ordering.pdf) |
| 0259 | [函子阿克曼项记号](./well-orderness-zh/函子阿克曼项记号.pdf) | [Functorial Ackermann Term Notation](./well-orderness-en/0259%20Functorial%20Ackermann%20Term%20Notation.pdf) |
| 0273 | [分层折叠不动点记号](./well-orderness-zh/分层折叠不动点记号.pdf) | [Layered Collapsing Fixed-Point Notation](./well-orderness-en/0273%20Layered%20Collapsing%20Fixed-Point%20Notation.pdf) |
| 0297 | [加ω法序数超运算](./well-orderness-zh/加ω法序数超运算.pdf) | [The +ω Method for Ordinal Hyperoperations](./well-orderness-en/0297%20The%20omega%20Method%20for%20Ordinal%20Hyperoperations%20Construction%20Limits%20and%20Well-Ordering.pdf) |
| 0298 | [加一法序数超运算](./well-orderness-zh/加一法序数超运算.pdf) | [The +1 Method for Ordinal Hyperoperations](./well-orderness-en/0298%201%20Ordinal%20Hyperoperations%20Construction%20Limits%20and%20Well-Ordering.pdf) |
| 0515 | [平方跳跃法序数超运算](./well-orderness-zh/平方跳跃法序数超运算.pdf) | [Ordinal Hyperoperations by the Squaring Method](./well-orderness-en/0515%20Ordinal%20Hyperoperations%20by%20the%20Squaring%20Method%20Construction%20Limits%20and%20Well-ordering.pdf) |
| 0594 | [换底反推良序问题](./well-orderness-zh/换底反推良序问题.pdf) | [The Converse Well-Ordering Problem for Base Change](./well-orderness-en/0594%20The%20Converse%20Well-Ordering%20Problem%20for%20Base%20Change.pdf) |
| 0626 | [斯科伦函数序型问题](./well-orderness-zh/斯科伦函数序型问题.pdf) | [The Order Type of Skolem Functions](./well-orderness-en/0626%20The%20Order%20Type%20of%20Skolem%20Functions.pdf) |
| 0783 | [正规函子导数记号](./well-orderness-zh/正规函子导数记号.pdf) | [Derivative Notation for Normal Functors](./well-orderness-en/0783%20Derivative%20Notation%20for%20Normal%20Functors.pdf) |
| 0829 | [用PoR方法证明1-Y序列良序](./well-orderness-zh/用PoR方法证明1-Y序列良序.pdf) | [A Proof of the Well-Ordering of 1-Y Sequences Using Patterns of Resemblance](./well-orderness-en/0829%20A%20Proof%20of%20the%20Well-Ordering%20of%201-Y%20Sequences%20Using%20Patterns%20of%20Resemblance.pdf) |
| 0830 | [用PoR方法证明BMS良序](./well-orderness-zh/用PoR方法证明BMS良序.pdf) | [A Proof of the Well-Orderedness of the Bashicu Matrix System via Multilevel Patterns of Resemblance](./well-orderness-en/0830%20A%20Proof%20of%20the%20Well-Orderedness%20of%20the%20Bashicu%20Matrix%20System%20via%20Multilevel%20Patterns%20of%20.pdf) |
| 0831 | [用PoR方法证明BTBMS良序](./well-orderness-zh/用PoR方法证明BTBMS良序.pdf) | [Proving Well-Ordering of BTBMS Using Generalized Patterns of Resemblance](./well-orderness-en/0831%20Proving%20Well-Ordering%20of%20BTBMS%20Using%20Generalized%20Patterns%20of%20Resemblance.pdf) |
| 0832 | [用PoR方法证明ω-Y序列良序](./well-orderness-zh/用PoR方法证明ω-Y序列良序.pdf) | [Proving Well-Ordering for Weak-Magma ω-Y Sequences via Generalized Patterns of Resemblance](./well-orderness-en/0832%20Proving%20Well-Ordering%20for%20Weak-Magma%20omega%20-Y%20Sequences%20via%20Generalized%20Patterns%20of%20Rese.pdf) |
| 0939 | [自治括号演算记号](./well-orderness-zh/自治括号演算记号.pdf) | [Notation in the Autonomous Bracket Calculus](./well-orderness-en/0939%20Notation%20in%20the%20Autonomous%20Bracket%20Calculus.pdf) |
| 1035 | [逆换底终点记号](./well-orderness-zh/逆换底终点记号.pdf) | [Notation for the Inverse Base-Change Endpoint](./well-orderness-en/1035%20Notation%20for%20the%20Inverse%20Base-Change%20Endpoint.pdf) |
| 1082 | [非递归BMS的定义](./well-orderness-zh/非递归BMS的定义.pdf) | [A Rigorous Definition of Nonrecursive BMS](./well-orderness-en/1082%201%20Problem%20and%20basic%20conventions.pdf) |
| 1144 | [omega-Y三种magma的极限相同](./well-orderness-zh/omega-Y三种magma的极限相同.pdf) | [Equality of the Limit Order Types of the Three Magma Variants of the ω-Y Sequence](./well-orderness-en/Equality%20of%20the%20Three%20Omega-Y%20Magma%20Limits.pdf) |
| 1185 | [Sω平方DBMS原码所有成功轨迹的良基性](./well-orderness-zh/Sω平方DBMS原码所有成功轨迹的良基性.pdf) | [Sω²DBMS - Well-Foundedness of All Successful Native Expansions](./well-orderness-en/Sω²DBMS%20-%20Well-Foundedness%20of%20All%20Successful%20Native%20Expansions.pdf) |
| 1189 | [1MN的良序性](./well-orderness-zh/1MN的良序性.pdf) | [The Well-Orderedness of 1MN](./well-orderness-en/The%20Well-Orderedness%20of%201MN.pdf) |
| 1190 | [S1DBMS的良序性](./well-orderness-zh/S1DBMS的良序性.pdf) | [The Well-Orderedness of S1DBMS](./well-orderness-en/The%20Well-Orderedness%20of%20S1DBMS.pdf) |
| 1191 | [Sε₀DBMS的良序性](./well-orderness-zh/Sε₀DBMS的良序性.pdf) | [The Well-Orderedness of Sε₀DBMS](./well-orderness-en/The%20Well-Orderedness%20of%20Sε₀DBMS.pdf) |
| 1192 | [Sω加一DBMS的良序性](./well-orderness-zh/Sω加一DBMS的良序性.pdf) | [The Well-Orderedness of Sω+1DBMS](./well-orderness-en/The%20Well-Orderedness%20of%20Sω+1DBMS.pdf) |
| 1193 | [SωDBMS v1的良序性](./well-orderness-zh/SωDBMS%20v1的良序性.pdf) | [The Well-Orderedness of SωDBMS v1](./well-orderness-en/The%20Well-Orderedness%20of%20SωDBMS%20v1.pdf) |
| 1194 | [SωDBMS v2的良序性](./well-orderness-zh/SωDBMS%20v2的良序性.pdf) | [The Well-Orderedness of SωDBMS v2](./well-orderness-en/The%20Well-Orderedness%20of%20SωDBMS%20v2.pdf) |
| 1195 | [SωDBMS v3的良序性](./well-orderness-zh/SωDBMS%20v3的良序性.pdf) | [The Well-Orderedness of SωDBMS v3](./well-orderness-en/The%20Well-Orderedness%20of%20SωDBMS%20v3.pdf) |
| 1196 | [TSωDBMS标准数学规则的良序性](./well-orderness-zh/TSωDBMS标准数学规则的良序性.pdf) | [The Well-Orderedness of TSωDBMS](./well-orderness-en/The%20Well-Orderedness%20of%20TSωDBMS.pdf) |
| 1197 | [弱岩浆ω-Y的良序性](./well-orderness-zh/弱岩浆ω-Y的良序性.pdf) | [The Well-Orderedness of Weak-Magma ω-Y](./well-orderness-en/The%20Well-Orderedness%20of%20Weak-Magma%20ω-Y.pdf) |
| 1199 | [BSM的最大良序初段及其BMS表示](./well-orderness-zh/BSM的最大良序初段及其BMS表示.pdf) | [The Maximal Well Ordered Initial Segment of BSM](./well-orderness-en/The_Maximal_Well_Ordered_Initial_Segment_of_BSM.pdf) |
| 1201 | [Sω乘二DBMS原生成功标准域的良序性](./well-orderness-zh/Sω乘二DBMS原生成功标准域的良序性.pdf) | [Well-Orderedness of the Native Successful Standard Domain of Sω·2DBMS](./well-orderness-en/Well-Orderedness%20of%20the%20Native%20Successful%20Standard%20Domain%20of%20Sω·2DBMS.pdf) |

</details>

<details>
<summary>无穷降链、不终止与不总性反例（27 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0097 | [SMON是非良序的](./well-orderness-zh/SMON是非良序的.pdf) | [An Infinite Descending Chain of Standard SMON v3 Expressions and a Contradiction in the Ordinal Assignment](./well-orderness-en/0097%20An%20Infinite%20Descending%20Chain%20of%20Standard%20SMON%20v3%20Expressions%20and%20a%20Contradiction%20in%20the%20.pdf) |
| 1113 | [Sω·2DBMS不完全性的标准反例](./well-orderness-zh/Sω·2DBMS不完全性的标准反例.pdf) | [A Genuine Standard-Term Counterexample to Totality in Sω·2DBMS](./well-orderness-en/A%20Genuine%20Standard-Term%20Counterexample%20to%20Totality%20in%20Sω·2DBMS.pdf) |
| 1114 | [Sω平方DBMS原码不总性的九列反例](./well-orderness-zh/Sω平方DBMS原码不总性的九列反例.pdf) | [A Nine-Column Counterexample to Totality in Sω²DBMS](./well-orderness-en/A%20Nine-Column%20Counterexample%20to%20Totality%20in%20Sω²DBMS.pdf) |
| 1115 | [ωMN的无穷降链](./well-orderness-zh/ωMN的无穷降链.pdf) | [A Short Descending Chain in ωMN](./well-orderness-en/A%20Short%20Descending%20Chain%20in%20ωMN.pdf) |
| 1117 | [Astral ω·2MN的无穷降链](./well-orderness-zh/Astral%20ω·2MN的无穷降链.pdf) | [An Infinite Descending Chain in Astral ω·2MN](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Astral%20ω·2MN.pdf) |
| 1118 | [Aω·2MN2的无穷降链](./well-orderness-zh/Aω·2MN2的无穷降链.pdf) | [An Infinite Descending Chain in Aω·2MN2](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Aω·2MN2.pdf) |
| 1119 | [Aω·2MN3的无穷降链](./well-orderness-zh/Aω·2MN3的无穷降链.pdf) | [An Infinite Descending Chain in Aω·2MN3](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Aω·2MN3.pdf) |
| 1120 | [Dω·2MN的无穷降链](./well-orderness-zh/Dω·2MN的无穷降链.pdf) | [An Infinite Descending Chain in Dω·2MN](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Dω·2MN.pdf) |
| 1121 | [Full ω·2MN的无穷降链](./well-orderness-zh/Full%20ω·2MN的无穷降链.pdf) | [An Infinite Descending Chain in Full ω·2MN](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Full%20ω·2MN.pdf) |
| 1122 | [SSS_Hydra的无穷降链](./well-orderness-zh/SSS_Hydra的无穷降链.pdf) | [An Infinite Descending Chain in SSS Hydra](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20SSS%20Hydra.pdf) |
| 1123 | [Transfinite Dω^ωMN的无穷降链](./well-orderness-zh/Transfinite%20Dω%5EωMN的无穷降链.pdf) | [An Infinite Descending Chain in Transfinite Dω^ωMN](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Transfinite%20Dω%5EωMN.pdf) |
| 1124 | [TωMN的无穷降链](./well-orderness-zh/TωMN的无穷降链.pdf) | [An Infinite Descending Chain in TωMN](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20TωMN.pdf) |
| 1125 | [UP1DBMS的无穷降链](./well-orderness-zh/UP1DBMS的无穷降链.pdf) | [An Infinite Descending Chain in UP1DBMS](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP1DBMS.pdf) |
| 1126 | [UP1MN的无穷降链](./well-orderness-zh/UP1MN的无穷降链.pdf) | [An Infinite Descending Chain in UP1MN](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP1MN.pdf) |
| 1127 | [UP2DBMS v1B+的无穷降链](./well-orderness-zh/UP2DBMS%20v1B+的无穷降链.pdf) | [An Infinite Descending Chain in UP2DBMS v1B+](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2DBMS%20v1B+.pdf) |
| 1128 | [UP2DBMS v1C的无穷降链](./well-orderness-zh/UP2DBMS%20v1C的无穷降链.pdf) | [An Infinite Descending Chain in UP2DBMS v1C](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2DBMS%20v1C.pdf) |
| 1129 | [UP2DBMS v2的无穷降链](./well-orderness-zh/UP2DBMS%20v2的无穷降链.pdf) | [An Infinite Descending Chain in UP2DBMS v2](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2DBMS%20v2.pdf) |
| 1130 | [UP2DBMS v2C的无穷降链](./well-orderness-zh/UP2DBMS%20v2C的无穷降链.pdf) | [An Infinite Descending Chain in UP2DBMS v2C](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2DBMS%20v2C.pdf) |
| 1131 | [UP2MN v1A的无穷降链](./well-orderness-zh/UP2MN%20v1A的无穷降链.pdf) | [An Infinite Descending Chain in UP2MN v1A](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2MN%20v1A.pdf) |
| 1132 | [UP2MN v1B+的无穷降链](./well-orderness-zh/UP2MN%20v1B+的无穷降链.pdf) | [An Infinite Descending Chain in UP2MN v1B+](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2MN%20v1B+.pdf) |
| 1133 | [UP2MN v1B的无穷降链](./well-orderness-zh/UP2MN%20v1B的无穷降链.pdf) | [An Infinite Descending Chain in UP2MN v1B](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20UP2MN%20v1B.pdf) |
| 1134 | [弱Aω·2MN2的无穷降链](./well-orderness-zh/弱Aω·2MN2的无穷降链.pdf) | [An Infinite Descending Chain in Weak Aω·2MN2](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Weak%20Aω·2MN2.pdf) |
| 1135 | [弱Aω·2MN3的无穷降链](./well-orderness-zh/弱Aω·2MN3的无穷降链.pdf) | [An Infinite Descending Chain in Weak Aω·2MN3](./well-orderness-en/An%20Infinite%20Descending%20Chain%20in%20Weak%20Aω·2MN3.pdf) |
| 1136 | [受限传递九头蛇的一条无穷演化](./well-orderness-zh/受限传递九头蛇的一条无穷演化.pdf) | [An Infinite Evolution of the Restricted-Transfer Hydra](./well-orderness-en/An%20Infinite%20Evolution%20of%20the%20Restricted-Transfer%20Hydra.pdf) |
| 1141 | [BωMN的无穷降链](./well-orderness-zh/BωMN的无穷降链.pdf) | [An Infinite Descending Chain in BωMN](./well-orderness-en/BomegaMN_Infinite_Descending_Chain.pdf) |
| 1186 | [X-Y序列的非良序性](./well-orderness-zh/X-Y序列的非良序性.pdf) | [The Non-Well-Orderedness of the X-Y Sequence](./well-orderness-en/The%20Non-Well-Orderedness%20of%20the%20X-Y%20Sequence.pdf) |
| 1200 | [UPMS三种记号标准式的无穷降链](./well-orderness-zh/UPMS三种记号标准式的无穷降链.pdf) | [UPMS Infinite Descending Chains](./well-orderness-en/UPMS_Infinite_Descending_Chains.pdf) |

</details>

### 大数相关研究

<details>
<summary>标准式、记号互译与序型比较（40 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0002 | [0-Y序列的标准化（未完成）](./googology-related-zh/0-Y序列的标准化（未完成）.pdf) | [Normalization of 0-Y Sequences](./googology-related-en/0002%20Normalization%20of%200-Y%20Sequences.pdf) |
| 0003 | [0-Y标准式的充要条件](./googology-related-zh/0-Y标准式的充要条件.pdf) | [A Finite Syntactic Characterization of Standard 0-Y Sequences](./googology-related-en/0003%20A%20Finite%20Syntactic%20Characterization%20of%20Standard%200-Y%20Sequences.pdf) |
| 0004 | [1-Y标准式的充要条件](./googology-related-zh/1-Y标准式的充要条件.pdf) | [A Syntactic Criterion for Standard 1-Y Expressions](./googology-related-en/0004%20A%20Syntactic%20Criterion%20for%20Standard%201-Y%20Expressions.pdf) |
| 0007 | [Actual FFFZ 在配对序列上的递归与互译](./googology-related-zh/Actual%20FFFZ%20在配对序列上的递归与互译.pdf) | [Actual FFFZ on Pair Sequences — Recursion and Translation in Both Directions](./googology-related-en/0007%20Actual%20FFFZ%20on%20Pair%20Sequences%20Recursion%20and%20Translation%20in%20Both%20Directions.pdf) |
| 0019 | [BHM标准式的充要条件](./googology-related-zh/BHM标准式的充要条件.pdf) | [Syntactic Rules and a Necessary and Sufficient Condition for BHM Standard Forms](./googology-related-en/0019%20Syntactic%20Rules%20and%20a%20Necessary%20and%20Sufficient%20Condition%20for%20BHM%20Standard%20Forms.pdf) |
| 0022 | [BMS标准式的充要条件](./googology-related-zh/BMS标准式的充要条件.pdf) | [A Syntactic Criterion for BMS Standard Forms](./googology-related-en/0022%20A%20Syntactic%20Criterion%20for%20BMS%20Standard%20Forms.pdf) |
| 0029 | [BTBMS标准式的充要条件](./googology-related-zh/BTBMS标准式的充要条件.pdf) | [A Syntactic Criterion for Standard BTBMS Expressions](./googology-related-en/0029%20A%20Syntactic%20Criterion%20for%20Standard%20BTBMS%20Expressions.pdf) |
| 0040 | [EBO以下十一种序数记号的互译](./googology-related-zh/EBO以下十一种序数记号的互译.pdf) | [Translating Eleven Ordinal Notation Systems below the Extended Buchholz Ordinal](./googology-related-en/0040%20Translating%20Eleven%20Ordinal%20Notation%20Systems%20below%20the%20Extended%20Buchholz%20Ordinal.pdf) |
| 0046 | [HPrSS标准式的充要条件](./googology-related-zh/HPrSS标准式的充要条件.pdf) | [The Syntax of HPrSS Standard Forms — Necessary and Sufficient Conditions](./googology-related-en/0046%20The%20Syntax%20of%20HPrSS%20Standard%20Forms%20Necessary%20and%20Sufficient%20Conditions.pdf) |
| 0047 | [HPrSS的标准化](./googology-related-zh/HPrSS的标准化.pdf) | [Primitive Recursive Normalization of Arbitrary Legal HPrSS Expressions](./googology-related-en/0047%20Primitive%20Recursive%20Normalization%20of%20Arbitrary%20Legal%20HPrSS%20Expressions.pdf) |
| 0049 | [iBLP标准式的充要条件](./googology-related-zh/iBLP标准式的充要条件.pdf) | [A Finite Syntactic Criterion for the Standard Forms of iBLP](./googology-related-en/0049%20A%20Finite%20Syntactic%20Criterion%20for%20the%20Standard%20Forms%20of%20iBLP.pdf) |
| 0056 | [Kleene's O的扩展](./googology-related-zh/Kleene%27s%20O的扩展.pdf) | [From Kleene's Notations to Nonrecursive Ordinals](./googology-related-en/0056%20From%20Kleene%20s%20Notations%20to%20Nonrecursive%20Ordinals.pdf) |
| 0060 | [LPrSS标准式的充要条件](./googology-related-zh/LPrSS标准式的充要条件.pdf) | [A Syntactic Characterization of the Standard Forms of LPrSS](./googology-related-en/0060%20A%20Syntactic%20Characterization%20of%20the%20Standard%20Forms%20of%20LPrSS.pdf) |
| 0061 | [LPrSS的标准化](./googology-related-zh/LPrSS的标准化.pdf) | [Normalization of LPrSS](./googology-related-en/0061%20Normalization%20of%20LPrSS.pdf) |
| 0072 | [omega-Y标准式的充要条件](./googology-related-zh/omega-Y标准式的充要条件.pdf) | [A Syntactic Criterion for Standard Forms in ω-Y](./googology-related-en/0072%20A%20Syntactic%20Criterion%20for%20Standard%20Forms%20in%20omega%20-Y.pdf) |
| 0081 | [PrSS标准式的充要条件](./googology-related-zh/PrSS标准式的充要条件.pdf) | [A Syntactic Characterization of PrSS Standard Forms — Necessary and Sufficient Conditions](./googology-related-en/0081%20A%20Syntactic%20Characterization%20of%20PrSS%20Standard%20Forms%20Necessary%20and%20Sufficient%20Conditions.pdf) |
| 0082 | [PrSS的标准化](./googology-related-zh/PrSS的标准化.pdf) | [Standardization of PrSS](./googology-related-en/0082%20Standardization%20of%20PrSS.pdf) |
| 0122 | [ωMN2标准式的充要条件](./googology-related-zh/ωMN2标准式的充要条件.pdf) | [A Syntactic Criterion for Standard Forms in the Repaired ωMN2](./googology-related-en/0122%20A%20Syntactic%20Criterion%20for%20Standard%20Forms%20in%20the%20Repaired%20omega%20MN2.pdf) |
| 0165 | [两行BMS标准式的充要条件](./googology-related-zh/两行BMS标准式的充要条件.pdf) | [A Syntactic Characterization of Standard Forms in Two-Row BMS](./googology-related-en/0165%20A%20Syntactic%20Characterization%20of%20Standard%20Forms%20in%20Two-Row%20BMS.pdf) |
| 0166 | [两行BMS的标准化](./googology-related-zh/两行BMS的标准化.pdf) | [Global Standardization for Two-Row BMS](./googology-related-en/0166%20Global%20Standardization%20for%20Two-Row%20BMS.pdf) |
| 0231 | [全体Σ1稳定序数的折叠记号](./googology-related-zh/全体Σ1稳定序数的折叠记号.pdf) | [Ordinal Collapsing Functions for All Σ₁-Stable Ordinals](./googology-related-en/0231%20Ordinal%20Collapsing%20Functions%20for%20All%20Sigma%201%20-Stable%20Ordinals.pdf) |
| 0232 | [全体Σ₂稳定序数的折叠记号](./googology-related-zh/全体Σ₂稳定序数的折叠记号.pdf) | [A Collapsing Notation for All Σ₂-Stable Ordinals](./googology-related-en/0232%20A%20Collapsing%20Notation%20for%20All%20Sigma%202%20-Stable%20Ordinals.pdf) |
| 0326 | [单行BHM标准式的充要条件](./googology-related-zh/单行BHM标准式的充要条件.pdf) | [A Syntactic Characterization of the Standard Forms of One-Row BHM (HSS)](./googology-related-en/0326%20A%20Syntactic%20Characterization%20of%20the%20Standard%20Forms%20of%20One-Row%20BHM%20HSS.pdf) |
| 0327 | [单行BSM标准式的充要条件](./googology-related-zh/单行BSM标准式的充要条件.pdf) | [Syntax and a Necessary and Sufficient Criterion for One-Row BSM Standard Forms](./googology-related-en/0327%20Syntax%20and%20a%20Necessary%20and%20Sufficient%20Criterion%20for%20One-Row%20BSM%20Standard%20Forms.pdf) |
| 0334 | [历史记号补充](./googology-related-zh/历史记号补充.pdf) | [Selected Historical Notations — 18 Proposed Additions](./googology-related-en/0334%20Selected%20Historical%20Notations%2018%20Proposed%20Additions%20historical-checklist.pdf) |
| 0428 | [多层树递归记号](./googology-related-zh/多层树递归记号.pdf) | [Multilevel Tree Recursion Notation](./googology-related-en/0428%20Multilevel%20Tree%20Recursion%20Notation.pdf) |
| 0436 | [多行BMS的标准化（未完成）](./googology-related-zh/多行BMS的标准化（未完成）.pdf) | [Finite Standardization for Multiline BMS](./googology-related-en/0436%20Finite%20Standardization%20for%20Multiline%20BMS.pdf) |
| 0449 | [大数记号与递归序数记号补充](./googology-related-zh/大数记号与递归序数记号补充.pdf) | [Large-number Notations and Recursive Ordinal Notations](./googology-related-en/0449%20Large-number%20Notations%20and%20Recursive%20Ordinal%20Notations.pdf) |
| 0576 | [折叠基本列问题](./googology-related-zh/折叠基本列问题.pdf) | [The Collapsing Fundamental Sequence Problem](./googology-related-en/0576%20The%20Collapsing%20Fundamental%20Sequence%20Problem.pdf) |
| 0666 | [最大系数折叠记号](./googology-related-zh/最大系数折叠记号.pdf) | [Maximum-Coefficient Collapsing Notation](./googology-related-en/0666%20Maximum-Coefficient%20Collapsing%20Notation.pdf) |
| 0744 | [构造性树序数记号](./googology-related-zh/构造性树序数记号.pdf) | [Constructive Tree Ordinal Notation](./googology-related-en/0744%20Constructive%20Tree%20Ordinal%20Notation.pdf) |
| 0944 | [至EBO的形式化递归序数](./googology-related-zh/至EBO的形式化递归序数.pdf) | [An Agda Formalization of the Extended Buchholz Ordinal](./googology-related-en/0944%201%20Main%20Theorem%20and%20the%20Original%20Problem.pdf) |
| 0968 | [证明论记号补充](./googology-related-zh/证明论记号补充.pdf) | [Proposed Additions to the Chapter on Proof-Theoretic Notations](./googology-related-en/0968%20Proposed%20Additions%20to%20the%20Chapter%20on%20Proof-Theoretic%20Notations.pdf) |
| 1083 | [非递归序数基本列的良序选择法](./googology-related-zh/非递归序数基本列的良序选择法.pdf) | [Well-Order Selection and Fundamental Sequences for Nonrecursive Ordinals](./googology-related-en/1083%20Well-Order%20Selection%20and%20Fundamental%20Sequences%20for%20Nonrecursive%20Ordinals.pdf) |
| 1084 | [非递归序数的Bachmann基本列](./googology-related-zh/非递归序数的Bachmann基本列.pdf) | [Norms and Bachmann Fundamental Sequences on Countable Nonrecursive Ordinals](./googology-related-en/1084%20Norms%20and%20Bachmann%20Fundamental%20Sequences%20on%20Countable%20Nonrecursive%20Ordinals.pdf) |
| 1148 | [IHSS与BM4完整供体初段的秩等式](./googology-related-zh/IHSS与BM4完整供体初段的秩等式.pdf) | [IHSS and BM4 — Rank Equality for Full Donor Initial Segments](./googology-related-en/IHSS_BM4_Donor_Rank_Equality.pdf) |
| 1149 | [IHSS与BM4完整初段的双向嵌入](./googology-related-zh/IHSS与BM4完整初段的双向嵌入.pdf) | [IHSS and BM4 — Mutual Embeddings of Full Initial Segments](./googology-related-en/IHSS_BM4_Mutual_Embeddings.pdf) |
| 1150 | [IHSS与BM4的单参数初段比较](./googology-related-zh/IHSS与BM4的单参数初段比较.pdf) | [IHSS and BM4 — A One-Parameter Comparison of Initial Segments](./googology-related-en/IHSS_BM4_One_Parameter_Comparison.pdf) |
| 1151 | [IHSS与BM4的特殊单参数初段同构](./googology-related-zh/IHSS与BM4的特殊单参数初段同构.pdf) | [IHSS and BM4 — Order Isomorphisms of Special One-Parameter Initial Segments](./googology-related-en/IHSS_BM4_One_Parameter_Order_Isomorphisms.pdf) |
| 1152 | [IHSS与三行BMS的序型等式](./googology-related-zh/IHSS与三行BMS的序型等式.pdf) | [Equality of Order Types for IHSS Hydra and Three-Row BMS](./googology-related-en/IHSS_Hydra_and_Three-Row_BMS.pdf) |

</details>

<details>
<summary>证明论、集合论与大基数（70 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0006 | [ACA₀的BMS序数表达式](./googology-related-zh/ACA₀的BMS序数表达式.pdf) | [A BMS Ordinal Expression for ACA₀](./googology-related-en/0006%20A%20BMS%20Ordinal%20Expression%20for%20mathsf%20ACA%200.pdf) |
| 0009 | [ATR₀的BMS序数表达式](./googology-related-zh/ATR₀的BMS序数表达式.pdf) | [A BMS Ordinal Expression for Arithmetical Transfinite Recursion](./googology-related-en/0009%20A%20BMS%20Ordinal%20Expression%20for%20Arithmetical%20Transfinite%20Recursion.pdf) |
| 0020 | [BMS=Z2的文字版证明](./googology-related-zh/BMS=Z2的文字版证明.pdf) | [Equality of the Proof-Theoretic Ordinals of the Bashicu Matrix System and Full Second-Order Arithmetic](./googology-related-en/0020%20Equality%20of%20the%20Proof-Theoretic%20Ordinals%20of%20the%20Bashicu%20Matrix%20System%20and%20Full%20Second-Or.pdf) |
| 0027 | [BO不能证明三价以下图子式定理](./googology-related-zh/BO不能证明三价以下图子式定理.pdf) | [Strict Separation of the Well-Ordering of BO from the Subcubic Graph Minor Theorem](./googology-related-en/0027%20Strict%20Separation%20of%20the%20Well-Ordering%20of%20BO%20from%20the%20Subcubic%20Graph%20Minor%20Theorem.pdf) |
| 0057 | [KP集合论的BMS证明论序数](./googology-related-zh/KP集合论的BMS证明论序数.pdf) | [The Proof-Theoretic Ordinal of KP Set Theory in BMS](./googology-related-en/0057%20The%20Proof-Theoretic%20Ordinal%20of%20KP%20Set%20Theory%20in%20BMS.pdf) |
| 0085 | [RCA₀的BMS序数表达式](./googology-related-zh/RCA₀的BMS序数表达式.pdf) | [The Proof-Theoretic Ordinal of RCA₀ — Its Exact Expression in BMS](./googology-related-en/0085%20The%20Proof-Theoretic%20Ordinal%20of%20RCA%20Its%20Exact%20Expression%20in%20BMS.pdf) |
| 0114 | [WKL₀的BMS证明论序数](./googology-related-zh/WKL₀的BMS证明论序数.pdf) | [The Proof-Theoretic Ordinal of WKL₀ in BMS Notation](./googology-related-en/0114%20The%20Proof-Theoretic%20Ordinal%20of%20mathrm%20WKL%200%20in%20BMS%20Notation.pdf) |
| 0117 | [ZFC的序数分析](./googology-related-zh/ZFC的序数分析.pdf) | [The Dots Bookmark Game and the Proof-Theoretic Ordinals of ZF and ZFC](./googology-related-en/0117%20The%20Dots%20Bookmark%20Game%20and%20the%20Proof-Theoretic%20Ordinals%20of%20ZF%20and%20ZFC.pdf) |
| 0118 | [Zω的序数分析](./googology-related-zh/Zω的序数分析.pdf) | [Graph Clocks for Finite-Order Arithmetic and a Recursive Ordinal Notation for Z_ω](./googology-related-en/0118%20Graph%20Clocks%20for%20Finite-Order%20Arithmetic%20and%20a%20Recursive%20Ordinal%20Notation%20for%20Z%20omega.pdf) |
| 0120 | [Π4反射序数折叠函数](./googology-related-zh/Π4反射序数折叠函数.pdf) | [An Ordinal Collapsing System Including Π₄-Reflecting Ordinals](./googology-related-en/0120%20An%20Ordinal%20Collapsing%20System%20Including%20Pi%204%20-Reflecting%20Ordinals.pdf) |
| 0121 | [Π¹₁-CA₀的BMS序数表达式](./googology-related-zh/Π¹₁-CA₀的BMS序数表达式.pdf) | [The BM4 Representation of the Proof-Theoretic Ordinal of Π¹₁-CA₀](./googology-related-en/0121%20The%20BM4%20Representation%20of%20the%20Proof-Theoretic%20Ordinal%20of%20Pi%201%201%20text%20-%20mathrm%20CA%200.pdf) |
| 0133 | [一阶间隙序数折叠函数](./googology-related-zh/一阶间隙序数折叠函数.pdf) | [Collapsing Notations for First-Order Gap Ordinals](./googology-related-en/0133%20Collapsing%20Notations%20for%20First-Order%20Gap%20Ordinals.pdf) |
| 0207 | [任意有限阶反射序数折叠函数](./googology-related-zh/任意有限阶反射序数折叠函数.pdf) | [Collapsing Functions for Reflection Ordinals of Arbitrary Finite Order](./googology-related-en/0207%20Collapsing%20Functions%20for%20Reflection%20Ordinals%20of%20Arbitrary%20Finite%20Order.pdf) |
| 0211 | [任意阶间隙序数折叠函数](./googology-related-zh/任意阶间隙序数折叠函数.pdf) | [A Unified Collapsing Function for Gap Ordinals of Arbitrary Order](./googology-related-en/0211%20A%20Unified%20Collapsing%20Function%20for%20Gap%20Ordinals%20of%20Arbitrary%20Order.pdf) |
| 0233 | [全有限阶Σ稳定序数折叠函数](./googology-related-zh/全有限阶Σ稳定序数折叠函数.pdf) | [Ordinal Collapsing Functions for Σₙ-Stable Ordinals at All Finite Levels](./googology-related-en/0233%20Ordinal%20Collapsing%20Functions%20for%20Sigma%20n%20-Stable%20Ordinals%20at%20All%20Finite%20Levels.pdf) |
| 0245 | [内模型补充](./googology-related-zh/内模型补充.pdf) | [Inner Models — A Supplementary Catalogue and Definitions](./googology-related-en/0245%20Inner%20Models%20A%20Supplementary%20Catalogue%20and%20Definitions.pdf) |
| 0315 | [单个Σ1稳定序数折叠函数](./googology-related-zh/单个Σ1稳定序数折叠函数.pdf) | [Ordinal Collapsing Functions with a Σ₁-Stable Ordinal](./googology-related-en/0315%20Ordinal%20Collapsing%20Functions%20with%20a%20Sigma%201%20-Stable%20Ordinal.pdf) |
| 0407 | [图子式定理证明论序数](./googology-related-zh/图子式定理证明论序数.pdf) | [Buchholz Lower and Upper Bounds on the Proof-Theoretic Ordinal of the Graph Minor Theorem](./googology-related-en/0407%20Buchholz%20Lower%20and%20Upper%20Bounds%20on%20the%20Proof-Theoretic%20Ordinal%20of%20the%20Graph%20Minor%20Theore.pdf) |
| 0442 | [大基数定义补充](./googology-related-zh/大基数定义补充.pdf) | [Supplemental Definitions for the Large-Cardinal Chapter](./googology-related-en/0442%20Supplemental%20Definitions%20for%20the%20Large-Cardinal%20Chapter.pdf) |
| 0530 | [度数不超过三的图子式定理](./googology-related-zh/度数不超过三的图子式定理.pdf) | [The Graph Minor Theorem for Maximum Degree at Most Three](./googology-related-en/0530%20The%20Graph%20Minor%20Theorem%20for%20Maximum%20Degree%20at%20Most%20Three.pdf) |
| 0549 | [强非递归序数补充](./googology-related-zh/强非递归序数补充.pdf) | [How Far Can Strong Nonrecursive Ordinals Be Increased?](./googology-related-en/0549%20How%20Far%20Can%20Strong%20Nonrecursive%20Ordinals%20Be%20Increased.pdf) |
| 0835 | [相对化序数分析与序数折叠函数](./googology-related-zh/相对化序数分析与序数折叠函数.pdf) | [Relativized Ordinal Analysis and Ordinal Collapsing Functions of Aguilera, Fernández, and Joosten](./googology-related-en/0835%20Relativized%20Ordinal%20Analysis%20and%20Ordinal%20Collapsing%20Functions%20of%20Aguilera%20Fern%20ndez%20and%20.pdf) |
| 0967 | [证明论公理体系补充](./googology-related-zh/证明论公理体系补充.pdf) | [Proof-Theoretic Ordinals](./googology-related-en/0967%20Proof-Theoretic%20Ordinals.pdf) |
| 1039 | [递归Mahlo序数折叠函数](./googology-related-zh/递归Mahlo序数折叠函数.pdf) | [Collapsing Functions and Recursive Notations for Recursively Mahlo Ordinals](./googology-related-en/1039%20Collapsing%20Functions%20and%20Recursive%20Notations%20for%20Recursively%20Mahlo%20Ordinals.pdf) |
| 1040 | [递归不可达序数折叠函数](./googology-related-zh/递归不可达序数折叠函数.pdf) | [Collapsing Functions for Recursively Inaccessible Ordinals](./googology-related-en/1040%20Collapsing%20Functions%20for%20Recursively%20Inaccessible%20Ordinals.pdf) |
| 1043 | [递归弱紧致序数折叠函数](./googology-related-zh/递归弱紧致序数折叠函数.pdf) | [Collapsing Functions for Recursively Weakly Compact Ordinals](./googology-related-en/1043%20Collapsing%20Functions%20for%20Recursively%20Weakly%20Compact%20Ordinals.pdf) |
| 1112 | [随机实数模型的插值反例](./googology-related-zh/随机实数模型的插值反例.pdf) | [A Counterexample to the Interpolation Classification in a Random-Real Model](./googology-related-en/A%20Counterexample%20to%20the%20Interpolation%20Classification%20in%20a%20Random-Real%20Model.pdf) |
| 1116 | [Almost-n-huge基数与Laver表首行周期的有限迭代](./googology-related-zh/Almost-n-huge基数与Laver表首行周期的有限迭代.pdf) | [Almost n-Huge Cardinals and Laver Table Periods](./googology-related-en/Almost_n_Huge_and_Laver_Table_Periods.pdf) |
| 1137 | [真算术模型的类型扩张障碍](./googology-related-zh/真算术模型的类型扩张障碍.pdf) | [An Obstruction to Type-Theoretic Expansions of Models of True Arithmetic](./googology-related-en/An%20Obstruction%20to%20Type-Theoretic%20Expansions%20of%20Models%20of%20True%20Arithmetic.pdf) |
| 1138 | [无替换时的算术保守性](./googology-related-zh/无替换时的算术保守性.pdf) | [Arithmetic Conservativity Without Replacement](./googology-related-en/Arithmetic%20Conservativity%20Without%20Replacement.pdf) |
| 1139 | [命题理论的算术表示-完整刻画](./googology-related-zh/命题理论的算术表示-完整刻画.pdf) | [Arithmetic Representations of Propositional Theories](./googology-related-en/Arithmetic%20Representations%20of%20Propositional%20Theories.pdf) |
| 1140 | [可容许片段的贝特可定义性完整否定解](./googology-related-zh/可容许片段的贝特可定义性完整否定解.pdf) | [Beth Definability for Admissible Fragments](./googology-related-en/Beth%20Definability%20for%20Admissible%20Fragments.pdf) |
| 1142 | [无序自由变量算术的可判定性](./googology-related-zh/无序自由变量算术的可判定性.pdf) | [Decidability of Order-Free Free-Variable Arithmetic](./googology-related-en/Decidability%20of%20Order-Free%20Free-Variable%20Arithmetic.pdf) |
| 1145 | [F1的全性与任意有限阶巨大基数的统一反射](./googology-related-zh/F1的全性与任意有限阶巨大基数的统一反射.pdf) | [Totality of F₁ and Uniform Reflection for Huge Cardinals of Every Finite Order](./googology-related-en/F1_Totality_and_Uniform_Reflection_for_Huge_Cardinals_of_Every_Finite_Order.pdf) |
| 1146 | [强序数度与图灵度的一阶理论分离](./googology-related-zh/强序数度与图灵度的一阶理论分离.pdf) | [First-Order Theoretical Separation of Strong Ordinal Degrees and Turing Degrees](./googology-related-en/First-Order%20Theoretical%20Separation%20of%20Strong%20Ordinal%20Degrees%20and%20Turing%20Degrees.pdf) |
| 1147 | [首个相对稳定序数的禁区](./googology-related-zh/首个相对稳定序数的禁区.pdf) | [Forbidden Intervals for the First Relatively Stable Ordinal](./googology-related-en/Forbidden%20Intervals%20for%20the%20First%20Relatively%20Stable%20Ordinal.pdf) |
| 1153 | [KPΠ₃的证明论序数在BMS中的表达](./googology-related-zh/KPΠ₃的证明论序数在BMS中的表达.pdf) | [KPΠ₃ in BMS](./googology-related-en/KP-Pi3_in_BMS.pdf) |
| 1154 | [KPΠω的证明论序数在BMS中的表达式](./googology-related-zh/KPΠω的证明论序数在BMS中的表达式.pdf) | [KPΠω in BMS](./googology-related-en/KP-PiOmega_in_BMS.pdf) |
| 1155 | [KPM的证明论序数在BMS中的表达](./googology-related-zh/KPM的证明论序数在BMS中的表达.pdf) | [KPM in BMS](./googology-related-en/KPM_in_BMS.pdf) |
| 1156 | [KP的有限阶稳定性与二阶算术Z2](./googology-related-zh/KP的有限阶稳定性与二阶算术Z2.pdf) | [Finite Levels of Stability in KP and Second-Order Arithmetic Z₂](./googology-related-en/KP_Stability_and_Second_Order_Arithmetic_Z2.pdf) |
| 1157 | [KPi的证明论序数在BMS中的表达式](./googology-related-zh/KPi的证明论序数在BMS中的表达式.pdf) | [KPi in BMS](./googology-related-en/KPi_in_BMS.pdf) |
| 1158 | [序数的整度](./googology-related-zh/序数的整度.pdf) | [Ordinal Roundness](./googology-related-en/Ordinal_Roundness.pdf) |
| 1159 | [Π¹₁-TR₀的精确上界与Rathjen折叠函数](./googology-related-zh/Π¹₁-TR₀的精确上界与Rathjen折叠函数.pdf) | [The Exact Upper Bound for Π¹₁-TR₀ and Rathjen’s Collapsing Functions](./googology-related-en/Pi11-TR0_Rathjen_Collapsing_Functions.pdf) |
| 1160 | [Π¹₁-TR₀的证明论序数在BMS中的表达式](./googology-related-zh/Π¹₁-TR₀的证明论序数在BMS中的表达式.pdf) | [Π¹₁-TR₀ in BMS](./googology-related-en/Pi11-TR0_in_BMS.pdf) |
| 1161 | [有限次投射跳跃的证明论序数与BMS对角矩阵](./googology-related-zh/有限次投射跳跃的证明论序数与BMS对角矩阵.pdf) | [Proof-Theoretic Ordinals of Finitely Many Projective Jumps and Bashicu Diagonal Matrices](./googology-related-en/Proof-Theoretic%20Ordinals%20of%20Finitely%20Many%20Projective%20Jumps%20and%20Bashicu%20Diagonal%20Matrices.pdf) |
| 1163 | [递归可扩张基数的定义与性质](./googology-related-zh/递归可扩张基数的定义与性质.pdf) | [Recursive Extendible Cardinals - Definition and Properties](./googology-related-en/Recursive%20Extendible%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1164 | [递归巨大基数的定义与性质](./googology-related-zh/递归巨大基数的定义与性质.pdf) | [Recursive Huge Cardinals - Definition and Properties](./googology-related-en/Recursive%20Huge%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1165 | [递归超马洛基数的定义与性质](./googology-related-zh/递归超马洛基数的定义与性质.pdf) | [Recursive Hyper-Mahlo Cardinals - Definition and Properties](./googology-related-en/Recursive%20Hyper-Mahlo%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1166 | [递归I0基数的定义与性质](./googology-related-zh/递归I0基数的定义与性质.pdf) | [Recursive I0 Cardinals - Definition and Properties](./googology-related-en/Recursive%20I0%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1167 | [递归I1基数的定义与性质](./googology-related-zh/递归I1基数的定义与性质.pdf) | [Recursive I1 Cardinals - Definition and Properties](./googology-related-en/Recursive%20I1%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1168 | [递归I3基数的定义与性质](./googology-related-zh/递归I3基数的定义与性质.pdf) | [Recursive I3 Cardinals - Definition and Properties](./googology-related-en/Recursive%20I3%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1169 | [递归不可达基数的定义与性质](./googology-related-zh/递归不可达基数的定义与性质.pdf) | [Recursive Inaccessible Cardinals - Definition and Properties](./googology-related-en/Recursive%20Inaccessible%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1170 | [递归不可描述基数的定义与性质](./googology-related-zh/递归不可描述基数的定义与性质.pdf) | [Recursive Indescribable Cardinals - Definition and Properties](./googology-related-en/Recursive%20Indescribable%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1171 | [递归马洛基数的定义与性质](./googology-related-zh/递归马洛基数的定义与性质.pdf) | [Recursive Mahlo Cardinals - Definition and Properties](./googology-related-en/Recursive%20Mahlo%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1172 | [递归可测基数的定义与性质](./googology-related-zh/递归可测基数的定义与性质.pdf) | [Recursive Measurable Cardinals - Definition and Properties](./googology-related-en/Recursive%20Measurable%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1173 | [递归正则基数的定义与性质](./googology-related-zh/递归正则基数的定义与性质.pdf) | [Recursive Regular Cardinals - Definition and Properties](./googology-related-en/Recursive%20Regular%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1174 | [递归精明基数的定义与性质](./googology-related-zh/递归精明基数的定义与性质.pdf) | [Recursive Shrewd Cardinals - Definition and Properties](./googology-related-en/Recursive%20Shrewd%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1175 | [递归强基数的定义与性质](./googology-related-zh/递归强基数的定义与性质.pdf) | [Recursive Strong Cardinals - Definition and Properties](./googology-related-en/Recursive%20Strong%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1176 | [递归强紧致基数的定义与性质](./googology-related-zh/递归强紧致基数的定义与性质.pdf) | [Recursive Strongly Compact Cardinals - Definition and Properties](./googology-related-en/Recursive%20Strongly%20Compact%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1177 | [递归微妙基数的定义与性质](./googology-related-zh/递归微妙基数的定义与性质.pdf) | [Recursive Subtle Cardinals - Definition and Properties](./googology-related-en/Recursive%20Subtle%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1178 | [递归超紧致基数的定义与性质](./googology-related-zh/递归超紧致基数的定义与性质.pdf) | [Recursive Supercompact Cardinals - Definition and Properties](./googology-related-en/Recursive%20Supercompact%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1179 | [递归n阶巨大基数的定义与性质](./googology-related-zh/递归n阶巨大基数的定义与性质.pdf) | [Recursive n-Huge Cardinals - Definition and Properties](./googology-related-en/Recursive%20n-Huge%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1180 | [递归全阶巨大基数的定义与性质](./googology-related-zh/递归全阶巨大基数的定义与性质.pdf) | [Recursively All-Order Huge Cardinals - Definition and Properties](./googology-related-en/Recursively%20All-Order%20Huge%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1181 | [递归弱紧致基数的定义与性质](./googology-related-zh/递归弱紧致基数的定义与性质.pdf) | [Recursively Weakly Compact Cardinals - Definition and Properties](./googology-related-en/Recursively%20Weakly%20Compact%20Cardinals%20-%20Definition%20and%20Properties.pdf) |
| 1182 | [保基数外模型的相对独立性](./googology-related-zh/保基数外模型的相对独立性.pdf) | [Relative Independence of Cardinal-Preserving Outer Models](./googology-related-en/Relative%20Independence%20of%20Cardinal-Preserving%20Outer%20Models.pdf) |
| 1183 | [投射决定性的相对独立性](./googology-related-zh/投射决定性的相对独立性.pdf) | [Relative Independence of Projective Determinacy](./googology-related-en/Relative%20Independence%20of%20Projective%20Determinacy.pdf) |
| 1198 | [无参数投射理解的证明论序数与BMS三列截点](./googology-related-zh/无参数投射理解的证明论序数与BMS三列截点.pdf) | [The proof-theoretic ordinal of parameter-free projective comprehension and the three-column cut in the Bashicu matrix system](./googology-related-en/The%20proof-theoretic%20ordinal%20of%20parameter-free%20projective%20comprehension%20and%20the%20three-column%20cut%20in%20the%20Bashicu%20matrix%20system.pdf) |
| 1202 | [二阶算术子系统证明论序数的BMS表达式-1](./googology-related-zh/二阶算术子系统证明论序数的BMS表达式-1.pdf) | [Subsystems of Z₂ in BMS — Part 1](./googology-related-en/Z2%20subsystem%20in%20BMS-1.pdf) |
| 1203 | [二阶算术子系统证明论序数的BMS表达式-2](./googology-related-zh/二阶算术子系统证明论序数的BMS表达式-2.pdf) | [Subsystems of Z₂ in BMS — Part 2](./googology-related-en/Z2%20subsystem%20in%20BMS-2.pdf) |
| 1204 | [二阶算术子系统证明论序数的BMS表达式-3](./googology-related-zh/二阶算术子系统证明论序数的BMS表达式-3.pdf) | [Subsystems of Z₂ in BMS — Part 3](./googology-related-en/Z2%20subsystem%20in%20BMS-3.pdf) |

</details>

<details>
<summary>序型、秩与无限游戏（57 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0074 | [On0上有限超越元的上下界](./googology-related-zh/On0上有限超越元的上下界.pdf) | [Transcendental Elements of the Characteristic-Zero Ordinal Field On₀](./googology-related-en/0074%20Transcendental%20Elements%20of%20the%20Characteristic-Zero%20Ordinal%20Field%20mathrm%20On%200.pdf) |
| 0075 | [On0第一个超越元的上下界](./googology-related-zh/On0第一个超越元的上下界.pdf) | [The First Transcendental Element of the Ordinal Field On₀ in Characteristic Zero](./googology-related-en/0075%20The%20First%20Transcendental%20Element%20of%20the%20Ordinal%20Field%20mathrm%20On%200%20in%20Characteristic%20Zero.pdf) |
| 0076 | [On_p上有限超越元的上下界](./googology-related-zh/On_p上有限超越元的上下界.pdf) | [Transcendental Elements of the Ordinal Fields Onₚ and Their Bounds](./googology-related-en/0076%20Transcendental%20Elements%20of%20the%20Ordinal%20Fields%20mathrm%20On%20p%20and%20Their%20Bounds.pdf) |
| 0169 | [串并偏序序型的序型](./googology-related-zh/串并偏序序型的序型.pdf) | [The Order Type of Finite Series–Parallel Posets](./googology-related-en/0169%20The%20Order%20Type%20of%20Finite%20Series%20Parallel%20Posets.pdf) |
| 0174 | [丹若积分四秩的序型](./googology-related-zh/丹若积分四秩的序型.pdf) | [Order Types of the Four Denjoy Ranks](./googology-related-en/0174%20Order%20Types%20of%20the%20Four%20Denjoy%20Ranks.pdf) |
| 0187 | [二维子移位导集秩的序型](./googology-related-zh/二维子移位导集秩的序型.pdf) | [The Order Type of Derivative Ranks of Two-Dimensional Subshifts](./googology-related-en/0187%20The%20Order%20Type%20of%20Derivative%20Ranks%20of%20Two-Dimensional%20Subshifts.pdf) |
| 0198 | [产生递归序数的数学问题](./googology-related-zh/产生递归序数的数学问题.pdf) | [Recursive Ordinals in Mathematical Problems](./googology-related-en/0198%20Recursive%20Ordinals%20in%20Mathematical%20Problems.pdf) |
| 0224 | [余图诱导序型的序型](./googology-related-zh/余图诱导序型的序型.pdf) | [The Order Type of Cographs under Induced Embedding](./googology-related-en/0224%20The%20Order%20Type%20of%20Cographs%20under%20Induced%20Embedding.pdf) |
| 0289 | [初等可和群等级的序型](./googology-related-zh/初等可和群等级的序型.pdf) | [The Order Type of Elementary Amenable Group Ranks](./googology-related-en/0289%20The%20Order%20Type%20of%20Elementary%20Amenable%20Group%20Ranks.pdf) |
| 0301 | [加法链缺陷问题](./googology-related-zh/加法链缺陷问题.pdf) | [The Addition-Chain Defect Problem](./googology-related-en/0301%20The%20Addition-Chain%20Defect%20Problem.pdf) |
| 0321 | [单栈排列序型的序型](./googology-related-zh/单栈排列序型的序型.pdf) | [The Order Type of Single-Stack Permutations](./googology-related-en/0321%20The%20Order%20Type%20of%20Single-Stack%20Permutations.pdf) |
| 0354 | [可分排列序型的序型](./googology-related-zh/可分排列序型的序型.pdf) | [The Order Type of Separable Permutations](./googology-related-en/0354%20The%20Order%20Type%20of%20Separable%20Permutations.pdf) |
| 0355 | [可微函数验证秩的序型](./googology-related-zh/可微函数验证秩的序型.pdf) | [The Order Type of the Differentiability Verification Rank](./googology-related-en/0355%20The%20Order%20Type%20of%20the%20Differentiability%20Verification%20Rank.pdf) |
| 0356 | [可数序数尺问题](./googology-related-zh/可数序数尺问题.pdf) | [The Countable Ordinal Ruler Problem](./googology-related-en/0356%20The%20Countable%20Ordinal%20Ruler%20Problem.pdf) |
| 0357 | [可数紧集导集的序型](./googology-related-zh/可数紧集导集的序型.pdf) | [The Order Types of Derivatives of Countable Compact Sets](./googology-related-en/0357%20The%20Order%20Types%20of%20Derivatives%20of%20Countable%20Compact%20Sets.pdf) |
| 0358 | [可数群的长度的序型](./googology-related-zh/可数群的长度的序型.pdf) | [The Order Type of the Length of Countable Groups](./googology-related-en/0358%20The%20Order%20Type%20of%20the%20Length%20of%20Countable%20Groups.pdf) |
| 0359 | [可数集的拉多反例问题](./googology-related-zh/可数集的拉多反例问题.pdf) | [The Rado Counterexample for Countable Sets](./googology-related-en/0359%20The%20Rado%20Counterexample%20for%20Countable%20Sets.pdf) |
| 0372 | [同阶函数极限比问题](./googology-related-zh/同阶函数极限比问题.pdf) | [Limiting Ratios of Functions of the Same Growth Order](./googology-related-en/0372%20Limiting%20Ratios%20of%20Functions%20of%20the%20Same%20Growth%20Order.pdf) |
| 0409 | [图的构造序的序型](./googology-related-zh/图的构造序的序型.pdf) | [The Order Types of Graph Construction Orders](./googology-related-en/0409%20The%20Order%20Types%20of%20Graph%20Construction%20Orders.pdf) |
| 0453 | [子移位正熵层级的序型](./googology-related-zh/子移位正熵层级的序型.pdf) | [The Order Type of the Positive-Entropy Hierarchy of Subshifts](./googology-related-en/0453%20The%20Order%20Type%20of%20the%20Positive-Entropy%20Hierarchy%20of%20Subshifts.pdf) |
| 0482 | [导函数可解秩的序型](./googology-related-zh/导函数可解秩的序型.pdf) | [Order Type of the Solvability Rank of Derivatives](./googology-related-en/0482%20Order%20Type%20of%20the%20Solvability%20Rank%20of%20Derivatives.pdf) |
| 0501 | [布尔原子消去的序型](./googology-related-zh/布尔原子消去的序型.pdf) | [The Order Type of Boolean Atom Elimination](./googology-related-en/0501%20The%20Order%20Type%20of%20Boolean%20Atom%20Elimination.pdf) |
| 0525 | [序数尺的定义](./googology-related-zh/序数尺的定义.pdf) | [A Continuous Ordinal Ruler from Fundamental Sequences](./googology-related-en/0525%20A%20Continuous%20Ordinal%20Ruler%20from%20Fundamental%20Sequences.pdf) |
| 0526 | [序数尺的导集问题](./googology-related-zh/序数尺的导集问题.pdf) | [The Derived-Set Problem for Ordinal Rulers](./googology-related-en/0526%20The%20Derived-Set%20Problem%20for%20Ordinal%20Rulers.pdf) |
| 0561 | [惰性改进长度的序型](./googology-related-zh/惰性改进长度的序型.pdf) | [Order Types of Lazy-Improvement Lengths](./googology-related-en/0561%20Order%20Types%20of%20Lazy-Improvement%20Lengths.pdf) |
| 0568 | [扩展精细层级高度的序型](./googology-related-zh/扩展精细层级高度的序型.pdf) | [Order Types of Heights in the Extended Fine Hierarchy](./googology-related-en/0568%20Order%20Types%20of%20Heights%20in%20the%20Extended%20Fine%20Hierarchy.pdf) |
| 0579 | [拟阈图诱导序型的序型](./googology-related-zh/拟阈图诱导序型的序型.pdf) | [The Exact Maximal Order Type of Quasi-Threshold Graphs under Induced Subgraph Embedding](./googology-related-en/0579%20The%20Exact%20Maximal%20Order%20Type%20of%20Quasi-Threshold%20Graphs%20under%20Induced%20Subgraph%20Embedding.pdf) |
| 0618 | [整数复杂度缺陷问题](./googology-related-zh/整数复杂度缺陷问题.pdf) | [The Integer Complexity Defect Problem](./googology-related-en/0618%20The%20Integer%20Complexity%20Defect%20Problem.pdf) |
| 0641 | [无歧树语言层级的序型](./googology-related-zh/无歧树语言层级的序型.pdf) | [The Order Type of the Unambiguous Tree Language Hierarchy](./googology-related-en/0641%20The%20Order%20Type%20of%20the%20Unambiguous%20Tree%20Language%20Hierarchy.pdf) |
| 0644 | [无限中国象棋](./googology-related-zh/无限中国象棋.pdf) | [Endgame Ordinals in Infinite Xiangqi](./googology-related-en/0644%20Endgame%20Ordinals%20in%20Infinite%20Xiangqi.pdf) |
| 0646 | [无限围棋](./googology-related-zh/无限围棋.pdf) | [The Ordinal Spectrum of Infinite Two-Dimensional First Capture Go](./googology-related-en/0646%20The%20Ordinal%20Spectrum%20of%20Infinite%20Two-Dimensional%20First%20Capture%20Go.pdf) |
| 0647 | [无限国际象棋](./googology-related-zh/无限国际象棋.pdf) | [The Supremum of Endgame Ordinals in Two-Dimensional Infinite Chess](./googology-related-en/0647%20The%20Supremum%20of%20Endgame%20Ordinals%20in%20Two-Dimensional%20Infinite%20Chess.pdf) |
| 0648 | [无限日本将棋](./googology-related-zh/无限日本将棋.pdf) | [Endgame Ordinals in Two-Dimensional Infinite Japanese Shogi](./googology-related-en/0648%20Endgame%20Ordinals%20in%20Two-Dimensional%20Infinite%20Japanese%20Shogi.pdf) |
| 0654 | [无限魔方复原问题](./googology-related-zh/无限魔方复原问题.pdf) | [The Infinite Rubik's Cube Solving Problem](./googology-related-en/0654%20The%20Infinite%20Rubik%20s%20Cube%20Solving%20Problem.pdf) |
| 0659 | [最佳回应轮数的序型](./googology-related-zh/最佳回应轮数的序型.pdf) | [The Order Type of Best-Response Rounds](./googology-related-en/0659%20The%20Order%20Type%20of%20Best-Response%20Rounds.pdf) |
| 0706 | [有限下标Niber超越数的上下界](./googology-related-zh/有限下标Niber超越数的上下界.pdf) | [Uniform Upper and Lower Bounds for Finitely Indexed Nimber Transcendence Ordinals](./googology-related-en/0706%20Uniform%20Upper%20and%20Lower%20Bounds%20for%20Finitely%20Indexed%20Nimber%20Transcendence%20Ordinals.pdf) |
| 0735 | [有限集的良拟序问题](./googology-related-zh/有限集的良拟序问题.pdf) | [Well-Quasi-Orders on Finite Sets](./googology-related-en/0735%20Well-Quasi-Orders%20on%20Finite%20Sets.pdf) |
| 0772 | [正则分划度序型的序型](./googology-related-zh/正则分划度序型的序型.pdf) | [Order Type of the Regular Partition Degrees](./googology-related-en/0772%20Order%20Type%20of%20the%20Regular%20Partition%20Degrees.pdf) |
| 0773 | [正则树连续层级的序型](./googology-related-zh/正则树连续层级的序型.pdf) | [Order Type of the Continuous Hierarchy of Regular Tree Languages](./googology-related-en/0773%20Order%20Type%20of%20the%20Continuous%20Hierarchy%20of%20Regular%20Tree%20Languages.pdf) |
| 0790 | [汤普森群嵌入的序型](./googology-related-zh/汤普森群嵌入的序型.pdf) | [Order Type of Embeddability in Thompson's Group](./googology-related-en/0790%20Order%20Type%20of%20Embeddability%20in%20Thompson%20s%20Group.pdf) |
| 0793 | [波兰群轨道秩的序型](./googology-related-zh/波兰群轨道秩的序型.pdf) | [The Order Type of Polish Group Orbit Ranks](./googology-related-en/0793%20The%20Order%20Type%20of%20Polish%20Group%20Orbit%20Ranks.pdf) |
| 0806 | [熵的累积阶的序型](./googology-related-zh/熵的累积阶的序型.pdf) | [The Order Type of Orders of Accumulation of Entropy](./googology-related-en/0806%20The%20Order%20Type%20of%20Orders%20of%20Accumulation%20of%20Entropy.pdf) |
| 0836 | [相对远距塔高度的序型](./googology-related-zh/相对远距塔高度的序型.pdf) | [The Order Type of Heights of Relative Distal Towers](./googology-related-en/0836%20The%20Order%20Type%20of%20Heights%20of%20Relative%20Distal%20Towers.pdf) |
| 0858 | [着色森林同态的序型](./googology-related-zh/着色森林同态的序型.pdf) | [The Order Type of Colored Forests under Homomorphism](./googology-related-en/0858%20The%20Order%20Type%20of%20Colored%20Forests%20under%20Homomorphism.pdf) |
| 0883 | [第二个Niber超越数的上下界](./googology-related-zh/第二个Niber超越数的上下界.pdf) | [The Second Transcendental Nimber Ordinal](./googology-related-en/0883%20The%20Second%20Transcendental%20Nimber%20Ordinal.pdf) |
| 0888 | [算术模型轨道秩的序型](./googology-related-zh/算术模型轨道秩的序型.pdf) | [The Order-Type Spectrum of Arithmetic-Model Orbit Ranks](./googology-related-en/0888%20The%20Order-Type%20Spectrum%20of%20Arithmetic-Model%20Orbit%20Ranks.pdf) |
| 0925 | [结构普适秩的序型](./googology-related-zh/结构普适秩的序型.pdf) | [Order Type of the Structural Universality Rank](./googology-related-en/0925%20Order%20Type%20of%20the%20Structural%20Universality%20Rank.pdf) |
| 0935 | [自动后继树导数的序型](./googology-related-zh/自动后继树导数的序型.pdf) | [Order Type of the Automatic Successor Tree Derivative](./googology-related-en/0935%20Order%20Type%20of%20the%20Automatic%20Successor%20Tree%20Derivative.pdf) |
| 0936 | [自动呈示的序数问题](./googology-related-zh/自动呈示的序数问题.pdf) | [Which Ordinals Have Automatic Presentations?](./googology-related-en/0936%20Which%20Ordinals%20Have%20Automatic%20Presentations.pdf) |
| 0937 | [自动良基关系高度的序型](./googology-related-zh/自动良基关系高度的序型.pdf) | [Order Type of the Height of Automatic Well-Founded Relations](./googology-related-en/0937%20Order%20Type%20of%20the%20Height%20of%20Automatic%20Well-Founded%20Relations.pdf) |
| 0943 | [自然算术集度的序型](./googology-related-zh/自然算术集度的序型.pdf) | [Order Type of the Natural Many-One Degrees of Arithmetical Sets](./googology-related-en/0943%20Order%20Type%20of%20the%20Natural%20Many-One%20Degrees%20of%20Arithmetical%20Sets.pdf) |
| 0960 | [警匪捕获序数问题](./googology-related-zh/警匪捕获序数问题.pdf) | [Cop-Robber Capture Ordinals](./googology-related-en/0960%20Cop-Robber%20Capture%20Ordinals.pdf) |
| 1005 | [超限渐近维数的序型](./googology-related-zh/超限渐近维数的序型.pdf) | [Order Types of Transfinite Asymptotic Dimension](./googology-related-en/1005%20Order%20Types%20of%20Transfinite%20Asymptotic%20Dimension.pdf) |
| 1006 | [超限计时空隙问题](./googology-related-zh/超限计时空隙问题.pdf) | [The Transfinite Clockability Gap Problem](./googology-related-en/1006%20The%20Transfinite%20Clockability%20Gap%20Problem.pdf) |
| 1008 | [路代数基座列的序型](./googology-related-zh/路代数基座列的序型.pdf) | [The Order Type of the Socle Series of a Path Algebra](./googology-related-en/1008%20The%20Order%20Type%20of%20the%20Socle%20Series%20of%20a%20Path%20Algebra.pdf) |
| 1020 | [连续函数空间指数的序型](./googology-related-zh/连续函数空间指数的序型.pdf) | [The Order Types of Indices for Spaces of Continuous Functions](./googology-related-en/1020%20The%20Order%20Types%20of%20Indices%20for%20Spaces%20of%20Continuous%20Functions.pdf) |
| 1031 | [迭代树同态序型的序型](./googology-related-zh/迭代树同态序型的序型.pdf) | [Exact Bounds for the Order Types of Iterated Tree Homomorphism Posets](./googology-related-en/1031%20Exact%20Bounds%20for%20the%20Order%20Types%20of%20Iterated%20Tree%20Homomorphism%20Posets.pdf) |

</details>

<details>
<summary>超运算、实现与其他专题（59 对）</summary>

| 编号 | 中文 PDF | English PDF |
| ---: | --- | --- |
| 0037 | [Davinci数的问题与修复](./googology-related-zh/Davinci数的问题与修复.pdf) | [DaVinci's Number — Well-Definedness, Failure Mechanisms, and Rigorous Repairs](./googology-related-en/0037%20DaVinci%20s%20Number%20Well-Definedness%20Failure%20Mechanisms%20and%20Rigorous%20Repairs.pdf) |
| 0045 | [Graham–Rothschild 参数集定理的证明](./googology-related-zh/Graham–Rothschild%20参数集定理的证明.pdf) | [The Graham–Rothschild Parameter Sets Theorem and a Complete Proof](./googology-related-en/0045%20The%20Graham%20Rothschild%20Parameter%20Sets%20Theorem%20and%20a%20Complete%20Proof.pdf) |
| 0084 | [Rayo的唯一性](./googology-related-zh/Rayo的唯一性.pdf) | [The Rayo Function in a Fixed Set-Theoretic Universe](./googology-related-en/0084%20The%20Rayo%20Function%20in%20a%20Fixed%20Set-Theoretic%20Universe.pdf) |
| 0092 | [skewes数的下界更新](./googology-related-zh/skewes数的下界更新.pdf) | [A Reproducible Computational Improvement to the Lower Bound for Skewes's Number](./googology-related-en/0092%20A%20Reproducible%20Computational%20Improvement%20to%20the%20Lower%20Bound%20for%20Skewes%20s%20Number.pdf) |
| 0111 | [wcg函数的修正](./googology-related-zh/wcg函数的修正.pdf) | [Two Repairs of Weighted Chain Graphs and the Step-by-Step Expansion of Standard BM4](./googology-related-en/0111%20Two%20Repairs%20of%20Weighted%20Chain%20Graphs%20and%20the%20Step-by-Step%20Expansion%20of%20Standard%20BM4.pdf) |
| 0112 | [wcg无限](./googology-related-zh/wcg无限.pdf) | [Non-finiteness of the Weighted Chain Graph Function `wcg(n)`](./googology-related-en/0112%20Non-finiteness%20of%20the%20Weighted%20Chain%20Graph%20Function%20wcg%20n.pdf) |
| 0148 | [三进避位幂问题](./googology-related-zh/三进避位幂问题.pdf) | [Powers of Two Avoiding the Ternary Digit 2](./googology-related-en/0148%20Powers%20of%20Two%20Avoiding%20the%20Ternary%20Digit%202.pdf) |
| 0168 | [中学代数恒等式问题](./googology-related-zh/中学代数恒等式问题.pdf) | [The High School Algebra Identity Problem](./googology-related-en/0168%20The%20High%20School%20Algebra%20Identity%20Problem.pdf) |
| 0186 | [二步天使游戏问题](./googology-related-zh/二步天使游戏问题.pdf) | [The Power-Two Angel Game](./googology-related-en/0186%20The%20Power-Two%20Angel%20Game.pdf) |
| 0193 | [五级超运算的解析延拓](./googology-related-zh/五级超运算的解析延拓.pdf) | [Analytic Continuation of Pentation](./googology-related-en/0193%20Analytic%20Continuation%20of%20Pentation.pdf) |
| 0209 | [任意有限阶超运算的解析延拓](./googology-related-zh/任意有限阶超运算的解析延拓.pdf) | [Complex-Height Continuation of Hyperoperations of Arbitrary Finite Rank](./googology-related-en/0209%20Complex-Height%20Continuation%20of%20Hyperoperations%20of%20Arbitrary%20Finite%20Rank.pdf) |
| 0360 | [可计算性理论补充](./googology-related-zh/可计算性理论补充.pdf) | [Computability Theory — Chapter Supplements and Editorial Review](./googology-related-en/0360%20Computability%20Theory%20Chapter%20Supplements%20and%20Editorial%20Review.pdf) |
| 0388 | [四级超运算的解析延拓](./googology-related-zh/四级超运算的解析延拓.pdf) | [Analytic Continuation of Tetration](./googology-related-en/0388%20Analytic%20Continuation%20of%20Tetration.pdf) |
| 0443 | [大数理论勘误总表](./googology-related-zh/大数理论勘误总表.pdf) | [Master Errata for Large Number Theory](./googology-related-en/0443%20Master%20Errata%20for%20Large%20Number%20Theory.pdf) |
| 0444 | [大数理论增补内容清单](./googology-related-zh/大数理论增补内容清单.pdf) | [Proposed Additions to The Theory of Large Numbers](./googology-related-en/0444%20Proposed%20Additions%20to%20The%20Theory%20of%20Large%20Numbers.pdf) |
| 0445 | [大数理论开放问题与研究选题](./googology-related-zh/大数理论开放问题与研究选题.pdf) | [Open Problems and Further Research Topics in Theory of Large Numbers](./googology-related-en/0445%20Open%20Problems%20and%20Further%20Research%20Topics%20in%20Theory%20of%20Large%20Numbers.pdf) |
| 0446 | [大数相关问题补充-1](./googology-related-zh/大数相关问题补充-1.pdf) | [Research Topics on Large Numbers for Theory of Large Numbers](./googology-related-en/0446%20Research%20Topics%20on%20Large%20Numbers%20for%20Theory%20of%20Large%20Numbers.pdf) |
| 0447 | [大数相关问题补充-2](./googology-related-zh/大数相关问题补充-2.pdf) | [Further Problems Related to Large Number Theory](./googology-related-en/0447%20Further%20Problems%20Related%20to%20Large%20Number%20Theory.pdf) |
| 0448 | [大数花园数的问题与修复](./googology-related-zh/大数花园数的问题与修复.pdf) | [Failure of the Large Number Garden Number Definition and a Canonical Repair](./googology-related-en/0448%20Failure%20of%20the%20Large%20Number%20Garden%20Number%20Definition%20and%20a%20Canonical%20Repair.pdf) |
| 0500 | [布劳威尔树判等问题](./googology-related-zh/布劳威尔树判等问题.pdf) | [The Equality Decision Problem for Brouwer Trees](./googology-related-en/0500%20The%20Equality%20Decision%20Problem%20for%20Brouwer%20Trees.pdf) |
| 0505 | [常微分方程读数问题](./googology-related-zh/常微分方程读数问题.pdf) | [Reading Integer Sequences from Ordinary Differential Equations](./googology-related-en/0505%20Reading%20Integer%20Sequences%20from%20Ordinary%20Differential%20Equations.pdf) |
| 0509 | [幂塔有理双极限问题](./googology-related-zh/幂塔有理双极限问题.pdf) | [Two Rational Limits of Power Tower Truncations](./googology-related-en/0509%20Two%20Rational%20Limits%20of%20Power%20Tower%20Truncations.pdf) |
| 0512 | [幂的首尾数位问题](./googology-related-zh/幂的首尾数位问题.pdf) | [Leading and Trailing Digits of Powers](./googology-related-en/0512%20Leading%20and%20Trailing%20Digits%20of%20Powers.pdf) |
| 0513 | [幂集序数图灵机](./googology-related-zh/幂集序数图灵机.pdf) | [The Computational Strength of Power Ordinal Turing Machines](./googology-related-en/0513%20The%20Computational%20Strength%20of%20Power%20Ordinal%20Turing%20Machines.pdf) |
| 0514 | [幂集序数图灵机的推广](./googology-related-zh/幂集序数图灵机的推广.pdf) | [The Truth-Oracle Hierarchy of Power Ordinal Turing Machines](./googology-related-en/0514%20The%20Truth-Oracle%20Hierarchy%20of%20Power%20Ordinal%20Turing%20Machines.pdf) |
| 0520 | [并交图类的禁图问题](./googology-related-zh/并交图类的禁图问题.pdf) | [Excluded Minors for Unions and Intersections of Graph Classes](./googology-related-en/0520%20Excluded%20Minors%20for%20Unions%20and%20Intersections%20of%20Graph%20Classes.pdf) |
| 0521 | [广义整数素元问题](./googology-related-zh/广义整数素元问题.pdf) | [A Prime Element among the Omnific Integers](./googology-related-en/0521%20A%20Prime%20Element%20among%20the%20Omnific%20Integers.pdf) |
| 0523 | [序数图灵机](./googology-related-zh/序数图灵机.pdf) | [The Computational Strength of Ordinal Turing Machines](./googology-related-en/0523%20The%20Computational%20Strength%20of%20Ordinal%20Turing%20Machines.pdf) |
| 0527 | [序数超迭代问题](./googology-related-zh/序数超迭代问题.pdf) | [Ordinal Hyperiteration](./googology-related-en/0527%20Ordinal%20Hyperiteration.pdf) |
| 0577 | [拉弗交叉计分问题](./googology-related-zh/拉弗交叉计分问题.pdf) | [The Laver Crossing Scoring Problem](./googology-related-en/0577%20The%20Laver%20Crossing%20Scoring%20Problem.pdf) |
| 0578 | [拉弗辫子着色问题](./googology-related-zh/拉弗辫子着色问题.pdf) | [The Laver Braid Coloring Problem](./googology-related-en/0578%20The%20Laver%20Braid%20Coloring%20Problem.pdf) |
| 0616 | [整函数平移普适问题](./googology-related-zh/整函数平移普适问题.pdf) | [The Universal Translation Problem for Entire Functions](./googology-related-en/0616%20The%20Universal%20Translation%20Problem%20for%20Entire%20Functions.pdf) |
| 0703 | [有理底数超越性问题](./googology-related-zh/有理底数超越性问题.pdf) | [The Rational-Base Transcendence Problem](./googology-related-en/0703%20The%20Rational-Base%20Transcendence%20Problem.pdf) |
| 0761 | [梅森素数振荡器](./googology-related-zh/梅森素数振荡器.pdf) | [Constructing a Period-2^136279841-1 Oscillator in Conway's Game of Life](./googology-related-en/0761%20Constructing%20a%20Period-%202%20136279841%20-1%20Oscillator%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0777 | [正实数变量的线性数阵](./googology-related-zh/正实数变量的线性数阵.pdf) | [A Jointly Continuous Real Extension of Linear Arrays](./googology-related-en/0777%20A%20Jointly%20Continuous%20Real%20Extension%20of%20Linear%20Arrays.pdf) |
| 0778 | [正实数阶超运算的解析延拓](./googology-related-zh/正实数阶超运算的解析延拓.pdf) | [Construction and Regularity of Hyperoperations of Positive Real Order](./googology-related-en/0778%20Construction%20and%20Regularity%20of%20Hyperoperations%20of%20Positive%20Real%20Order.pdf) |
| 0820 | [生命游戏计算BMS](./googology-related-zh/生命游戏计算BMS.pdf) | [Computing the Bashicu Matrix System in Conway's Game of Life](./googology-related-en/0820%20Computing%20the%20Bashicu%20Matrix%20System%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0821 | [生命游戏计算BTBMS](./googology-related-zh/生命游戏计算BTBMS.pdf) | [Computing BTBMS in Conway's Game of Life](./googology-related-en/0821%20Computing%20BTBMS%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0822 | [生命游戏计算iblp](./googology-related-zh/生命游戏计算iblp.pdf) | [Computing iBLP in Conway's Game of Life](./googology-related-en/0822%20Computing%20iBLP%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0823 | [生命游戏计算Laver Table Yarn](./googology-related-zh/生命游戏计算Laver%20Table%20Yarn.pdf) | [Implementing a Laver Table Yarn Fast-Growing Function in Conway's Game of Life](./googology-related-en/0823%20Implementing%20a%20Laver%20Table%20Yarn%20Fast-Growing%20Function%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0824 | [生命游戏计算Laver Table](./googology-related-zh/生命游戏计算Laver%20Table.pdf) | [Computing the Pseudoinverse q(n) of the Laver Table Period Function](./googology-related-en/0824%20Computing%20the%20Pseudoinverse%20q%20n%20of%20the%20Laver%20Table%20Period%20Function.pdf) |
| 0825 | [生命游戏计算PrSS](./googology-related-zh/生命游戏计算PrSS.pdf) | [Primitive Sequence Computation in Conway's Game of Life](./googology-related-en/0825%20Primitive%20Sequence%20Computation%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0826 | [生命游戏计算Y序列](./googology-related-zh/生命游戏计算Y序列.pdf) | [Computing 1-Y Sequences in Conway's Game of Life](./googology-related-en/0826%20Computing%201-Y%20Sequences%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0827 | [生命游戏计算ω-Y序列](./googology-related-zh/生命游戏计算ω-Y序列.pdf) | [Computing the ω-Y Sequence in Conway's Game of Life](./googology-related-en/0827%20Computing%20the%20omega%20-Y%20Sequence%20in%20Conway%20s%20Game%20of%20Life.pdf) |
| 0864 | [砖集周期性问题](./googology-related-zh/砖集周期性问题.pdf) | [The Periodicity Problem for Tile Sets](./googology-related-en/0864%20The%20Periodicity%20Problem%20for%20Tile%20Sets.pdf) |
| 0904 | [素数数位奇偶问题](./googology-related-zh/素数数位奇偶问题.pdf) | [Parity of Prime Digit Sums](./googology-related-en/0904%20Parity%20of%20Prime%20Digit%20Sums.pdf) |
| 0940 | [自然乘方障碍问题](./googology-related-zh/自然乘方障碍问题.pdf) | [The Obstruction to Natural Exponentiation](./googology-related-en/0940%20The%20Obstruction%20to%20Natural%20Exponentiation.pdf) |
| 0995 | [超现实数出生截断问题](./googology-related-zh/超现实数出生截断问题.pdf) | [The Birthday Cutoff Problem for Surreal Numbers](./googology-related-en/0995%20The%20Birthday%20Cutoff%20Problem%20for%20Surreal%20Numbers.pdf) |
| 0996 | [超现实数求导问题](./googology-related-zh/超现实数求导问题.pdf) | [Differentiation of Surreal Numbers](./googology-related-en/0996%20Differentiation%20of%20Surreal%20Numbers.pdf) |
| 0998 | [超现实级数复合问题](./googology-related-zh/超现实级数复合问题.pdf) | [The Composition Problem for Surreal Series](./googology-related-en/0998%20The%20Composition%20Problem%20for%20Surreal%20Series.pdf) |
| 1004 | [超限格子硬币问题](./googology-related-zh/超限格子硬币问题.pdf) | [The Transfinite Coin-Sliding Game](./googology-related-en/1004%20The%20Transfinite%20Coin-Sliding%20Game.pdf) |
| 1038 | [逐点可定义模型问题](./googology-related-zh/逐点可定义模型问题.pdf) | [The Problem of Pointwise Definable Models](./googology-related-en/1038%20The%20Problem%20of%20Pointwise%20Definable%20Models.pdf) |
| 1048 | [通用有限集合问题](./googology-related-zh/通用有限集合问题.pdf) | [The Universal Finite Set Problem](./googology-related-en/1048%20The%20Universal%20Finite%20Set%20Problem.pdf) |
| 1053 | [遗失旋律定理问题](./googology-related-zh/遗失旋律定理问题.pdf) | [The Lost Melody Theorem Problem](./googology-related-en/1053%20The%20Lost%20Melody%20Theorem%20Problem.pdf) |
| 1067 | [阿贝尔函数唯一性问题](./googology-related-zh/阿贝尔函数唯一性问题.pdf) | [The Uniqueness Problem for Abel Functions](./googology-related-en/1067%20The%20Uniqueness%20Problem%20for%20Abel%20Functions.pdf) |
| 1076 | [随机幂塔收敛问题](./googology-related-zh/随机幂塔收敛问题.pdf) | [Convergence of Random Power Towers](./googology-related-en/1076%201%20The%20order%20of%20assembly%20of%20the%20random%20power%20tower.pdf) |
| 1184 | [相邻光滑阶分离](./googology-related-zh/相邻光滑阶分离.pdf) | [Separation of Adjacent Smoothness Orders for Self-Maps of the Real Line](./googology-related-en/Separation%20of%20Adjacent%20Smoothness%20Orders%20for%20Self-Maps%20of%20the%20Real%20Line.pdf) |
| 1187 | [ESCG函数的良定义性](./googology-related-zh/ESCG函数的良定义性.pdf) | [The Well-Definedness of the ESCG Function](./googology-related-en/The%20Well-Definedness%20of%20the%20ESCG%20Function.pdf) |
| 1188 | [VSCG函数的良定义性](./googology-related-zh/VSCG函数的良定义性.pdf) | [The Well-Definedness of the VSCG Function](./googology-related-en/The%20Well-Definedness%20of%20the%20VSCG%20Function.pdf) |

</details>
