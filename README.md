# 现代质谱蛋白组学方法学：大规模蛋白鉴定、定量与靶向分析（Yates–Aebersold–Mann）

- 日期 / date: 2026-12-09 07:09 (Asia/Shanghai)
- 学科 / field: Chemistry（化学，分析化学 / 质谱蛋白组学）
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

本课题以基于质谱（mass spectrometry, MS）的现代蛋白组学为主线：在基因组序列框架下，把复杂生物样本中的蛋白酶切为肽段，经色谱分离、串联质谱碎裂、数据库搜库完成大规模蛋白鉴定，并通过稳定同位素标记或靶向（SRM/PRM）策略实现相对与绝对定量。该方向把蛋白从「单个基因产物的逐一表征」推进为「细胞、组织或体液中全套蛋白及其修饰的系统性、可定量测量」，是当代生物医学、药物靶点发现与精准医学的核心分析方法之一。

需要区分：蛋白电离源本身（电喷雾电离 ESI、基质辅助激光解吸 MALDI 软电离）已在 2002 年化学奖中授予 Fenn 与 Tanaka；本课题聚焦其后发展的下游方法学——肽段分离、数据库搜库、稳定同位素定量、靶向测定与计算流程。

**核心人物（截至本轮调研均尚未获诺贝尔化学奖）：**

- **John R. Yates III**：斯克里普斯研究所（Scripps Research）整合结构与计算生物学系教授、John Lytton Young 讲席；1987 年于弗吉尼亚大学获化学博士。SEQUEST 数据库搜库算法的主发明人，开创 shotgun（鸟枪法）蛋白组学与多维蛋白鉴定技术（MudPIT），使复杂混合物无需预分离即可大规模、无偏地鉴定蛋白；2019 年获 ASMS John B. Fenn 质谱创新奖。
- **Ruedi Aebersold**：苏黎世联邦理工学院（ETH Zürich）分子系统生物学研究所（IMSB）荣休教授，2000 年西雅图系统生物学研究所（ISB）联合创始人。提出同位素亲和标签（ICAT）定量策略，后开拓靶向蛋白组学（selected reaction monitoring, SRM / parallel reaction monitoring, PRM）与功能状态蛋白组学；曾任 HUPO Distinguished Achievement in Proteomic Science Award（2005）、Thomson Medal Award（IMSC, 2012），2020 年获瑞士 Marcel Benoist 科学奖，2024 年与 Mann 共获 Dr H.P. Heineken 生物化学与生物物理奖；2006 年当选 EMBO 成员，2014 年当选德国国家科学院（Leopoldina）院士。
- **Matthias Mann**：马克斯·普朗克生物化学研究所（MPI Biochemistry, Martinsried）蛋白组与信号转导系主任（2005 年起），2007–2025 年兼任哥本哈根大学诺和诺德基金会蛋白研究中心（CPR）蛋白组项目主任；哥廷根大学物理与数学硕士，耶鲁大学化工博士（导师为 2002 年化学奖得主 John Fenn）。开发 SILAC 稳定同位素代谢标记与 MaxQuant 计算平台，推动磷酸化等翻译后修饰、血浆蛋白组与空间蛋白组测量；获 Louis-Jeantet 医学奖（2012）、Otto Warburg 奖章、德国莱布尼茨奖，当选美国国家科学院院士，2024 年与 Aebersold 共获 Heineken 奖。

代表性里程碑论文：

- **Eng, J. K., McCormack, A. L., & Yates, J. R. III** (1994). *An approach to correlate tandem mass spectral data of peptides with amino acid sequences in a protein database.* 《美国质谱学会期刊》（Journal of the American Society for Mass Spectrometry）5: 976–989，DOI 10.1016/1044-0305(94)80016-2。提出 SEQUEST：将肽段串联质谱碎裂谱与蛋白数据库中的氨基酸序列匹配打分，是大规模蛋白数据库搜库的基础算法。
- **Gygi, S. P., Rist, B., Gerber, S. A., Turecek, F., Gelb, M. H., & Aebersold, R.** (1999). *Quantitative analysis of complex protein mixtures using isotope-coded affinity tags.* 《自然·生物技术》（Nature Biotechnology）17: 994–999，DOI 10.1038/13690。提出 ICAT 试剂：以稳定同位素轻重标记半胱氨酸肽段，结合亲和富集与串联质谱，在复杂混合物中同时完成蛋白鉴定与相对定量。
- **Ong, S.-E., Blagoev, B., Kratchmarova, I., Kristensen, D. B., Steen, H., Pandey, A., & Mann, M.** (2002). *Stable isotope labeling by amino acids in cell culture, SILAC, as a simple and accurate approach to expression proteomics.* 《分子与细胞蛋白组学》（Molecular & Cellular Proteomics）1: 376–386。提出 SILAC：在细胞培养中以稳定同位素标记精氨酸/赖氨酸，轻重肽段成对进入质谱，成为蛋白表达定量的高准确度金标准方法之一。
- **Cox, J., & Mann, M.** (2008). *MaxQuant enables high peptide identification rates, individualized p.p.b.-range mass accuracies and proteome-wide protein quantification.* 《自然·生物技术》26: 1367–1372，DOI 10.1038/nbt.1511。发布 MaxQuant 一体化计算流程：峰识别、同位素簇与 SILAC 配对在 m/z–保留时间–强度三维空间关联，实现 ppb 级质量精度与蛋白组范围定量，是应用最广的蛋白组学计算平台之一。
- **Aebersold, R., & Mann, M.** (2016). *Mass-spectrometric exploration of proteome structure and function.* 《Nature》537: 347–355，DOI 10.1038/nature19949。系统综述现代蛋白组学在蛋白鉴定、定量、修饰与功能状态刻画上的方法框架与边界。

研究脉络上，该主线从二维凝胶电泳与早期肽质量指纹发展到鸟枪法数据库搜库、稳定同位素定量（ICAT/SILAC/TMT）、靶向 SRM/PRM 与数据非依赖采集（DIA），并延伸至蛋白复合体与细胞器图谱、翻译后修饰图谱、临床血浆蛋白组与空间蛋白组。2026 年 Canada Gairdner International Award 由 Yates、Aebersold、Mann 三人共享，表彰其共同奠定现代系统蛋白组学的基础。

## 待解命题

本仓库记录的开放目标不是复述既有实验结论，而是把现代蛋白组学方法学中的鉴定可靠性、定量一致性与可重复性条件形式化为待核验命题：

1. **鉴定可靠性与假发现率**：在给定数据库、酶切规则与碎裂模式下，搜库得分、肽段—蛋白推断与假发现率（FDR）估计之间的条件关系是什么；在何种样本复杂度与谱图质量区间内，蛋白鉴定的错误可控。可形式化的开放问题是：在给定 decoy 策略与打分模型下，蛋白层级 FDR 与肽段层级 FDR 的对应关系如何界定。
2. **定量一致性与可重复性**：稳定同位素标记或靶向测定中，样本制备、色谱—质谱漂移与数据处理如何影响相对/绝对定量的方差与组间可比性；在何种流程与质控条件下，蛋白丰度差异可被稳健重复检出。
3. 仓库内 Topic.lean 仅以 stub 形式记录上述命题，证明目标以 sorry 标记，未完成证明。

## 预期贡献

- 理论层面：为蛋白鉴定搜库、定量标记与靶向测定提供可分析的方法学框架，支撑对不同蛋白组学流程在覆盖度、准确度与可重复性上的比较判断。
- 应用层面：蛋白组学被用于临床血浆/组织蛋白标志物与疾病分型、磷酸化等信号转导修饰图谱、蛋白复合体与细胞器组成解析、药物靶点与耐药机制研究、免疫与感染以及精准医学；靶向 SRM/PRM 与 DIA 流程是向临床可重复测量转化的关键环节。
- 形式化层面：若后续在 Lean 4 / Mathlib 中对搜库—推断—FDR 的条件关系、或定量误差传播与可重复性边界给出严格陈述与证明，可作为分析化学方法学命题形式化的示范案例。

## 局限与风险

- 选题性质：「有望获奖」是基于公开研究热度、引文影响力与既有里程碑（长期高被引、多个学术荣誉与学会当选、2026 Gairdner 奖、方法被广泛采用等）的判断，不构成获奖预测，也不代表本仓库拥有原创科研成果。
- 证据边界：鉴定覆盖度、定量准确度与可重复性依赖样本类型、前处理、色谱—质谱仪器、数据库版本与数据处理流程；小样本或单一平台结果向临床队列与多中心场景外推存在边界。本课题记录的是研究主线与待核验命题，不等同于对任一具体流程或临床应用性能作出实证判断。
- 方法争议：搜库算法、蛋白序列推断、修饰定位、DIA 光谱库构建与定量标准化在文献中仍在演进；不同标记策略（代谢标记/体外标记/无标记）与采集模式（DDA/DIA/靶向）各有适用边界，本仓库不把任一方案表述为已被证明的最优流程。
- 重叠与避让：2002 年化学奖授予 Fenn（电喷雾电离）与 Tanaka（MALDI 软电离），电离源已获奖，本课题不将其列为候选；2017 年化学奖为冷冻电镜（结构生物学成像，方法学不同）；2024 年蛋白设计、2018 年酶定向进化、2020 年 CRISPR 基因编辑等亦为已获奖方向，本课题避让。本课题聚焦质谱蛋白组学的鉴定、定量与靶向方法学，与已覆盖的 DNA 纳米技术、m6A RNA 甲基化、聚糖合成、分子伴侣折叠等仓库在问题设定上相区别。
- 工具链边界：云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. Eng, J. K., McCormack, A. L., & Yates, J. R. III (1994). *An approach to correlate tandem mass spectral data of peptides with amino acid sequences in a protein database.* JASMS 5: 976–989（DOI 10.1016/1044-0305(94)80016-2）；PMC 著录。 — https://pmc.ncbi.nlm.nih.gov/articles/PMC1182394/
2. Gygi, S. P., Rist, B., Gerber, S. A., Turecek, F., Gelb, M. H., & Aebersold, R. (1999). *Quantitative analysis of complex protein mixtures using isotope-coded affinity tags.* Nature Biotechnology 17: 994–999（DOI 10.1038/13690）。 — https://www.nature.com/articles/nbt1099_994
3. Ong, S.-E., Blagoev, B., Kratchmarova, I., Kristensen, D. B., Steen, H., Pandey, A., & Mann, M. (2002). *Stable isotope labeling by amino acids in cell culture, SILAC...* Molecular & Cellular Proteomics 1: 376–386；PMC 著录。 — https://pmc.ncbi.nlm.nih.gov/articles/PMC3123941/
4. Cox, J., & Mann, M. (2008). *MaxQuant enables high peptide identification rates, individualized p.p.b.-range mass accuracies and proteome-wide protein quantification.* Nature Biotechnology 26: 1367–1372（DOI 10.1038/nbt.1511）。 — https://www.nature.com/articles/nbt.1511
5. Aebersold, R., & Mann, M. (2016). *Mass-spectrometric exploration of proteome structure and function.* Nature 537: 347–355（DOI 10.1038/nature19949）。 — https://www.nature.com/articles/nature19949
6. Gairdner Foundation: Matthias Mann 2026 Canada Gairdner International Award（Yates / Aebersold / Mann 共享，获奖理由与贡献说明）。 — https://www.gairdner.org/winner/matthias-mann
7. Max Planck Institute of Biochemistry: Matthias Mann 学术简历（教育、任职与荣誉）。 — https://www.biochem.mpg.de/mann/cv
8. Scripps Research: John Yates 教职主页（SEQUEST 主发明人、2019 ASMS Fenn Award）。 — https://www.scripps.edu/faculty/yates/
9. Heineken Prizes: Interview with Ruedi Aebersold & Matthias Mann（2024 Dr H.P. Heineken Prize for Biochemistry and Biophysics）。 — https://www.heinekenprizes.org/portfolio-items/interview-with-ruedi-aebersold-matthias-mann/

## 仓库结构

- README.md：中文摘要（本文件）。
- README.en.md：英文摘要，与中文章节逐条对齐。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement 与 theorem candidate，sorry 为开放目标）。
- lakefile.toml：Lake 项目配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略 .lake 构建目录、olean/ilean 中间文件与 lake-manifest.json。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档采用 Apache-2.0 许可；References 节所列著作与论文版权归原作者与出版方所有。
