---
issue_date: 2026-12-09
report_type: every-other-day-brief
status: published
timezone: Asia/Shanghai
coverage_start: 2026-12-07
coverage_end: 2026-12-09
research_cutoff: "2026-12-09T17:24:50+08:00"
---

**量子算法工程师隔日简报｜第024期**

刊期 2026 年 12 月 9 日｜报道窗口 北京时间 12 月 7 日 17:24:00 至 12 月 9 日 17:24:50｜阅读约 6—8 分钟

**本期优先关注：以局域 Pauli 传播优化二维动力学线路**

ETH 的二维动力学线路压缩研究把经典 Pauli 传播、变分编译与真机测量组成一条验证链。本期还关注量子算法证明的形式化核对、中性原子阵列的路径规划、QuEra 纠错数字孪生和 ORNL 量子—经典混合计算工具；人物栏跟踪 Harvard 教授 Marko Lončar 的新增顾问职责。

**1．ETH：同深度线路的二维动力学变分压缩**

*学界 × 科学、工程。* ETH Zürich 于 12 月 8 日报道 D'Anna 等人的《Circuit compression for 2D quantum dynamics》；论文 12 月 4 日发表于 Science Advances。本期新增的是机构披露，技术数据来自论文可访问预印本。作者把细步长时间演化作为目标，用具有固定浅层结构的参数化酉线路近似它。将每个格点的 X、Y、Z 算符展开成 Pauli 字符串，分别在目标线路和候选线路下传播，再比较传播后的算符；截断控制字符串数量，经典优化器调节候选门参数以减少局域误差。[ETH 新闻](https://ethz.ch/en/news-and-events/eth-news/news/2026/december/making-quantum-calculations-more-precise-without-additional-steps.html)、[期刊记录](https://pubmed.ncbi.nlm.nih.gov/43138298/)、[论文 v2](https://arxiv.org/html/2507.01883v2)

作者的经典编译测试覆盖最大 30×30 格点，部分测试中同线路深度下的误差相对标准 Trotter 改善超过三个数量级。在 20 比特 Quantinuum H1 实验中，二维硬核玻色子模型映射到 XY 自旋模型。取各向异性 J_y/J_x=0.2、演化时间 T=0.4（论文单位），压缩线路真机测得的各格点占据数的平均绝对误差（MAE）为 **0.0046**，同门资源的 Trotter 线路在 H1 噪声模拟器中的误差为 0.057；以细步长 Trotter 的经典态矢结果为参考，共分配 1500 次采样，并后选择粒子数守恒的字符串，两者有效率分别为 82.2% 和 76.9%。延长到 T=1.2，压缩真机的有效率降至 48.3%。制备误差、采样成本与压缩收益因此可以放在同一实验记录中比较。

**最小复现路线：从四比特精确基线到浅线路**

1. **本地已执行**：对 2×2 正方形四比特模型，取 H=Σ_(i,j) Jᵢⱼ(XᵢXⱼ+YᵢYⱼ)/2，水平耦合 1、竖直 0.2，初态 |1001⟩，t=0.4。用 NumPy 厄米本征分解计算精确演化，再把各键的指数演化按先水平后竖直的固定顺序相乘，比较一阶 Trotter 的 1 步和 8 步。各格点占据数的 MAE 分别为 1.277×10⁻³ 和 1.989×10⁻⁵；态失保真度分别为 5.150×10⁻⁴ 和 5.116×10⁻⁶。两条路线的总占据数均为 2，误差小于 10⁻¹²。这是后续压缩实验的独立小规模基线。
2. **待复现**：以同样的初态与精确目标，固定一层水平和一层竖直的参数化相互作用门，优化各键角度。比较 12 个单比特 Pauli 生成元传播后的归一化 Hilbert–Schmidt 重叠、态失保真度与占据误差。四比特可直接用矩阵梯度或有限差分；扩至 2×3 后再实现稀疏 Pauli 字典及截断误差检查。作者仓库已有 Julia 的 TFIM 示例，可先运行该示例并对照目标，再移植到 XY 模型。[实验代码](https://github.com/MatteDAnna/cc2d_example)
3. **真机路线**：把 XY 相互作用分解成平台原生两比特门；按目标连接图统计门数、路由与两比特门深度，固定预算比较压缩线路与 Trotter。计算基测量同时输出所有格点占据数，一组 2000 shots 的单格点占据率理想独立采样标准误差至多 0.0112；粒子数后选择后应使用实际保留样本量估计误差及有效率。压缩优化在经典端完成，真机主要承担目标时刻的采样。

**2．中国科大：跨论文的量子算法证明形式化核对**

*学界 × 科学、工程。* Tan、Guo、Chen 于北京时间 12 月 8 日晚提交 arXiv 预印本，进入 12 月 9 日 quant-ph 新公告。研究采用 Lean 4 与共享数学库 Qatlib 表示算法定义、证明及其依赖关系。作者对受影响研究的 3014 条分类引用追踪后，识别出 495 条实际依赖受影响结论的引用，其中 438 条（88.5%）由后续工作重新建立证明，20 条（4.0%）传播了未修正的偏差。统计单位是实质依赖的引用，具有明确的样本范围。[预印本](https://arxiv.org/html/2612.13173v1)、[Qatlib](https://github.com/quantum-atlas-ai/qatlib)

工程启发是把 QSVT、HHL 等算法的定义域、归一化、精度范数、查询成本分别写成可追溯的接口条件，再以小矩阵测试检查具体实现。形式证明检验数学结论及其依赖；数值测试检验线路实现与浮点误差，两者可共同支撑算法模块复用。

**3．北大：大尺度中性原子阵列重排的经典路径规划**

*学界 × 工程。* 北京大学 Zhou 等人的 12 月 9 日新公告预印本，用卷积神经网络提取随机原子布局的局部特征，结合动态规划与指派方法生成移动路径。数值评估选 150×150 初始阵列、90% 装载率，目标为 100×100 满阵列。在相同的一整行或一整列集体移动约束下，AOD（声光偏转器）规划平均需要 302 次行列操作和 20.4 ms；Hungarian 方法为 1101 次和 177.3 ms，Tetris 方法为 1091 次和 101.9 ms。这些时间衡量经典路径求解；实际搬运耗时、原子损失和目标阵列保真度仍需实验数据。[预印本](https://arxiv.org/html/2612.13563v1)

可从 5×5 初始阵列、18 个原子、中心 3×3 目标开始，用广度优先搜索得到小实例的最优行列操作数，再比较启发式方法。对原子阵列算法，重排是初始化和擦除恢复的工程成本，需要与随后量子门调度分开计量。

**4．QuEra：面向中性原子纠错的数字孪生 PPVM**

*业界 × 科学、工程。* QuEra 12 月 8 日正式介绍与 NVIDIA 合作的开源 PPVM 框架。它将稳定子型 tableau 的前向轨迹采样与 Pauli 算符传播组合起来，表达中性原子损失、补装、测量及经典条件控制。关联论文 10 月已发布；12 月新闻是框架与合作的新增披露。[公司公告](https://www.quera.com/press-releases/quera-computing-publishes-open-source-quantum-digital-twin-framework-an-early-result-of-multi-year-research-collaboration-with-nvidia)、[论文 v2](https://arxiv.org/html/2610.18225v2)、[源码](https://github.com/QuEraComputing/ppvm)

论文用 5-to-1 魔态蒸馏评估三角颜色码，从 35 到 1435 个物理比特。在门后退极化与损失参数均设为 10⁻⁴ 的模型中，1435 比特实例在 Apple M4 单线程约 0.1 秒/shot。GPU 性能另在自旋模型 Trotter 基准中比较。工程上适合先以两比特 Bell 态的 ZZ 相关及计算基联合分布确认后端，再验证小型蒸馏的后选成功率和输出保真度；记录噪声、损失、条件反馈以及每个有效样本的成本。

**5．ORNL：将编译、模拟及量子—经典任务调度纳入共同工具集**

*研究机构 × 工程。* ORNL 12 月 8 日宣布 Quantum Science Center 部署 QSC QHPC Ecosystem，集成模拟、容错线路资源估计、混合运行时、OpenQASM 转换与编译工具。QIRIS 用于量子—经典运行时衔接，StabSIM 面向 GPU 纠错模拟，FTCircuitBench 汇集容错资源基准。当前公告提供工具集合和部署信息，各模块的性能比较需要独立测试。[ORNL 公告](https://www.ornl.gov/news/quantum-science-center-launches-hybrid-computing-ecosystem/)、[开源工具集](https://github.com/QSCSoftwareEcosystem)

**人物与团队动向**

- NVision 于 12 月 8 日宣布 Harvard 电气工程教授 **Marko Lončar** 加入其科学顾问委员会，参与量子器件和光子集成方向的咨询。他仍列于 Harvard 教师主页；公告未另列任职生效日。本期通过 LinkedIn 按姓名及 Harvard 教授职务检索匹配，再用公司任命新闻和大学档案确认岗位。[公司公告](https://www.nvision-quantum.com/blog/nvision-appoints-harvard-professor-marko-loncar-to-scientific-advisory-board)、[Harvard 档案](https://seas.harvard.edu/person/marko-loncar)
- 同日 QuEra 宣布 RhymeQ 加入其合作联盟，方向为容错量子软件开发者培训。RhymeQ 联合创始人兼 CEO Daniel Volz 曾任 BASF 量子计算负责人及 Kipu Quantum 联合创始人；RhymeQ 已于 10 月 22 日公开亮相。此次新增的是团队合作，LinkedIn 身份匹配结合公司介绍确认了职业背景。[QuEra 公告](https://www.quera.com/press-releases/rhymeq-joins-the-quera-quantum-alliance-to-get-software-developers-ready-for-fault-tolerant-quantum-computing)、[RhymeQ 官网](https://www.rhymeq.com/)

**下一个学习动作**

先完成第 1 条四比特固定门预算的参数优化：以同一精确酉为目标，记录经典优化时间和迭代数、局域 Pauli 重叠、态保真度与占据误差。优化成功后才扩大到六比特并比较精确传播与截断传播。这一练习把 Hamiltonian simulation、变分编译和测量误差贯通。

**来源与验证状态**

已巡检 arXiv quant-ph、Quantum、国内外院校/实验室及固定企业名单，并按具名线索执行 LinkedIn 人员搜索；Quantum 可见论文更新截至 11 月 27 日。澳门大学官网直接访问受限，已做域名检索；Caltech 主新闻入口使用院系及论文检索补充；Google 的研究列表未完整读取，补查官方博客和站域搜索。固定企业名单未发现其他具有日期证据的资深人员新任免。第 1 条的四比特精确演化和 Trotter 基线已在本地计算，优化、作者完整代码运行、PPVM 运行和真机执行属于后续计划。
