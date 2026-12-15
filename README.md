# QCD 轴子与强 CP 问题：Peccei–Quinn 对称性、Sikivie 谐振腔法与 ADMX 暗物质搜索

> **日期（Asia/Shanghai）**：2026-12-15 09:08
> **学科（Field）**：物理学（Physics）
> **状态（Status）**：Open — formal statement, NOT proved
> **课题仓库（Repository）**：`doubao-nobel-axion-strong-cp-skill`

## 一、研究背景（Background）

量子色动力学（QCD）的拉氏量允许一项依赖真空角 θ 的 CP（电荷共轭—宇称）破坏项，形式为 θ·(g_s²/8π)G\tilde{G}。实验上，中子电偶极矩（nEDM）的精密测量把有效角 \bar{θ}_QCD 压到约 10⁻¹⁰ 量级以下，而这一数值由两个来源完全独立的相位（纯 QCD 裸角 θ 与夸克质量矩阵的相位）精密抵消而成，理论上却没有任何对称性要求它为零——这就是著名的「强 CP 问题」（strong CP problem）：为什么强相互作用几乎不破坏 CP？

1977 年，Roberto Peccei 与 Helen Quinn 提出引入一个新的全局手征 U(1) 对称性（后称 Peccei–Quinn 对称性，PQ 对称性），把 θ 提升为一个动力学场；1978 年 Steven Weinberg 与 Frank Wilczek 各自独立指出，该对称性自发破缺会产生一个很轻的赝标 Goldstone 玻色子，Wilczek 将其命名为「轴子（axion）」，并由 QCD 瞬子效应为其生成势能，把场的真空值自动推向使 \bar{θ}=0 的位置，从而动态解决强 CP 问题。轴子同时因失谐机制（misalignment mechanism）可构成冷暗物质候选体，把粒子物理的强 CP 谜题与宇宙学暗物质问题联系起来。该方向长期被物理学奖观察名单讨论；提出 PQ 机制的 Peccei 与 Quinn、发明探测方法的 Sikivie 迄今未获诺贝尔物理学奖。

- **理论提出者**：Roberto Peccei（理论物理学家，1989 年起任教于加州大学洛杉矶分校 UCLA，曾任研究副校长，2016 年当选美国艺术与科学院院士）；Helen Quinn（1943 年生于澳大利亚墨尔本，1967 年获斯坦福大学物理学博士，长期任职于 SLAC，2003 年当选美国国家科学院院士，2000 年获 ICTP Dirac Medal，2013 年与 Peccei 共享 J. J. Sakurai 奖）。
- **探测方法提出者**：Pierre Sikivie（1949-10-29 生于比利时圣特赖登，耶鲁大学 1975 年博士，导师 Feza Gürsey，1981 年起任教于佛罗里达大学，2012 年获 Distinguished Professor，2020 年 J. J. Sakurai 奖、2025 年 Galileo Galilei Medal、2026 年当选美国国家科学院院士）。
- **命名与独立预言者（均已另获诺奖，诚实划界）**：Steven Weinberg 为 1979 年诺贝尔物理学奖得主（电弱统一，2021-07-23 逝世）；Frank Wilczek 为 2004 年诺贝尔物理学奖得主（渐近自由）。两人对轴子的独立预言属背景贡献，不在本仓作为获奖主体记录。

## 二、待解命题（Open Question，粒子物理理论档案，非可证明定理）

本档案关注一个理论与实验层面的开放问题（非数学定理、非可证明命题）：一个在高能标自发破缺、携带色反常的全局手征 PQ 对称性，能否动态地把 QCD 真空角 \bar{θ} 松弛到中子电偶极矩所要求的零值附近，同时使产生的轻赝标粒子（轴子）的质量与光子耦合落在 KSVZ/DFSZ 基准模型窗口内、并构成可被谐振腔（haloscope）或太阳望远镜（helioscope）探测的冷暗物质成分？`Topic.lean` 中的 `candidateStatement` 为占位 `True`，`sorry` 标记开放目标，不构成任何已完成证明。

## 三、里程碑事件（Milestones，据论文原文与 ADMX/UF/SLAC 公开档案）

1. **1977 年**：Peccei 与 Quinn 在《物理评论快报》38:1440（及 38:1581）发表论文，提出 Peccei–Quinn 全局手征 U(1) 对称性，把 θ 角转化为动力学场，作为强 CP 问题的动态解。
2. **1978 年**：Steven Weinberg 在 PRL 40:223（《A New Light Boson》）与 Frank Wilczek 在 PRL 40:279 各自独立指出 PQ 对称性破缺产生新的轻赝标玻色子；Wilczek 将其命名为 axion（名称取自一种清洁用品，寓意「清除」QCD 的 CP 污渍）。
3. **1979–1981 年**：形成两类基准模型——KSVZ（Jihn Eui Kim 1979，PRL 43:1；Shifman–Vainshtein–Zakharov 1980，Nucl. Phys. B 166:493，引入新的重色荷费米子）与 DFSZ（Zhitnitsky 1980；Dine–Fischler–Srednicki 1981，Phys. Lett. B 104:199，轴子直接耦合轻子）。早期电弱能标「标准轴子」被加速器实验排除，迫使轴子衰变常数 f_a 提高、质量变轻，成为「不可见轴子」。
4. **1983 年**：Pierre Sikivie 在 PRL 51:1415（《Experimental Tests of the Invisible Axion》）提出两种可行探测法——置于强磁场中的高 Q 微波谐振腔（haloscope，把银河系晕中的暗物质轴子经逆 Primakoff 过程共振转化为微波光子）与指向太阳的轴子太阳望远镜（helioscope，把太阳产生的轴子转化为 X 射线）；同年 Sikivie 与 Preskill、Wise、Wilczek、Abbott、Dine、Fischler 各自指出失谐机制产生的宇宙学轴子可占暗物质的相当部分。
5. **2018 年起**：ADMX（Axion Dark Matter eXperiment，华盛顿大学）在稀释制冷与约瑟夫森参量放大器（JPA）帮助下首次达到 DFSZ 灵敏度：Run 1A 覆盖约 2.68–2.7 µeV，Run 1B（2018 年 1–10 月，680–790 MHz，2.81–3.31 µeV）在假定轴子占 100% 暗物质密度下排除该频段 DFSZ 轴子；同期 HAYSTAC（耶鲁—伯克利—科罗拉多）在约 6 GHz（约 24 µeV）频段用 JPA 完成首次扫描；CERN 太阳轴子望远镜 CAST 持续给出太阳轴子耦合上限。

## 四、认可与荣誉（非诺贝尔奖，诚实划界）

- Helen Quinn：2000 年 ICTP Dirac Medal（与 Georgi、Pati 共享），2003 年当选美国国家科学院院士，2013 年 J. J. Sakurai 奖（与 Peccei 共享），2008 年 Oskar Klein Medal，2018 年富兰克林研究所物理学奖章，曾任美国物理学会主席（2004）。
- Roberto Peccei：2013 年与 Quinn 共享 J. J. Sakurai 奖，2016 年当选美国艺术与科学院院士，美国物理学会会士。
- Pierre Sikivie：2020 年 J. J. Sakurai 奖，2025 年 Galileo Galilei Medal，2024 年 AAAS Lifetime Fellow，2026 年当选美国国家科学院院士。
- **划界说明**：上述均为学术荣誉，**不等于诺贝尔奖**；Peccei、Quinn、Sikivie 迄今未获诺贝尔物理学奖。命名者 Weinberg（1979 诺奖，电弱统一）与 Wilczek（2004 诺奖，渐近自由）已另获诺奖，属他人获奖，不在本仓作为获奖主体。本仓不重复记录已获奖的 2022 纠缠光子、2012 腔 QED、2004 渐近自由等主体。

## 五、预期贡献（Expected Contribution）

- 建立一份可追溯到 PRL 原文（Peccei–Quinn 1977、Weinberg 1978、Wilczek 1978、Sikivie 1983）与 ADMX Run 1B 分析论文、UF/SLAC/UCLA 公开传记的强 CP 问题与轴子档案，供粒子物理、宇宙学与精密探测教学研究参照；
- 记录「强 CP 精细调节—PQ 对称性—轴子赝标量—KSVZ/DFSZ 模型—失谐暗物质—haloscope/helioscope 探测—ADMX 灵敏度推进」这一理论与实验链条；
- 为后续物理轨道候选课题的去重与对照提供公开基线，并与已登记的 WIMP 液氙直接探测、CDM/NFW 宇宙学条目形成不同暗物质路线的对照。

## 六、局限与风险（Limitations and Risks）

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；诺贝尔物理学奖由瑞典皇家科学院保密评选，无可公开核实的正式提名记录。
- 轴子至今未被直接探测到；ADMX 等实验只在特定质量—耦合窗口给出排除限，扫描速率慢、覆盖质量区间有限，DFSZ/KSVZ 只是基准模型，真实耦合与质量可能落在窗口之外；太阳轴子、类轴子粒子（ALPs）与天体物理异常解释仍存争议。
- 强 CP 问题存在其他解法（如 m_u=0 方案、人择解释等），PQ/轴子只是主流候选之一；本档案只做选题记录，不判定哪条路线最终成立。
- 本课题属物理轨道，`candidateStatement` 占位 `True`、`sorry` 未证，**云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明**。

## 七、关键资料 References（可追溯来源）

1. Peccei & Quinn (1977)，《CP Conservation in the Presence of Instantons》，PRL 38:1440（PQ 对称性与 θ 动力学化）：https://arxiv.org/abs/hep-ph/0502093
2. Weinberg (1978)，《A New Light Boson》，PRL 40:223（独立预言轻赝标玻色子）：https://doi.org/10.1103/PhysRevLett.40.223
3. Wilczek (1978)，《Problem of Strong P and T Violation in the Presence of Instantons》，PRL 40:279（命名 axion）：https://doi.org/10.1103/PhysRevLett.40.279
4. Sikivie (1983)，《Experimental Tests of the Invisible Axion》，PRL 51:1415（haloscope/helioscope 探测法）：https://doi.org/10.1103/PhysRevLett.51.1415
5. ADMX Run 1B 分析论文（2018 年 1–10 月，2.81–3.31 µeV / 680–790 MHz 排除 DFSZ，JPA+稀释制冷），arXiv:2010.06183：https://arxiv.org/pdf/2010.06183
6. ADMX 扩展搜索（680–790 MHz，DFSZ 排除与合成信号注入检验），arXiv:1910.08638：https://arxiv.org/html/1910.08638v3
7. Helen Quinn 官方传记（SLAC Faculty；2000 Dirac Medal、2003 NAS、2013 Sakurai Prize、2018 Franklin Medal）：https://faculty.slac.stanford.edu/person/helen-quinn
8. UCLA 物理系 Peccei 纪念页（PQ 对称性、2016 美国艺术与科学院、Sakurai Prize）：https://www.pa.ucla.edu/peccei-memorial.php
9. 佛罗里达大学 Sikivie 传记与 2026 NAS 当选公告（haloscope/helioscope 发明者、2020 Sakurai、2025 Galileo Galilei Medal）：https://news.ufl.edu/2026/05/nas-sikivie/
10. 诺贝尔基金会物理学奖名录（核查已获奖名单，避免与 Weinberg 1979、Wilczek 2004 等重复）：https://www.nobelprize.org/prizes/physics/

## 八、仓库结构（Repository Structure）

```
doubao-nobel-axion-strong-cp-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md       # 英文摘要，与中文章节逐条对齐
├── Topic.lean        # Lean 4 开放命题占位 stub（sorry 未证）
├── lakefile.toml     # Lake 构建配置（lean_lib 名 NobelDaily）
├── lean-toolchain    # 工具链固定 leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 九、许可（License）

本仓库以 Apache-2.0 许可发布，仅作选题档案与形式化占位用途，不代表原创科研成果，不构成任何获奖预测。
