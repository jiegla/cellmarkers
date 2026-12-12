# GABA 与 TLS 相关基因集

Hernández-Verdin I et al. [GABA promotes resistance to immunotherapy in patients with TLS-positive tumors](https://doi.org/10.1016/j.ccell.2026.06.006). *Cancer Cell*. 2026, 44(8), 1685–1703.e14. [PMID 42425076](https://pubmed.ncbi.nlm.nih.gov/42425076/).

本目录按人类基因符号收录用户提供的 `mmc17.xls`。工作表标题为 **Table S16. Signatures used in the study, related to STAR Methods.** 研究涉及透明细胞肾细胞癌和软组织肉瘤。基因集覆盖通路、细胞群及功能状态，可用于表达特征评分。单独的得分不能确定细胞身份或 GABA 的细胞来源。

## 文件

| 文件 | 用途 |
| --- | --- |
| [gene_sets.gmt](gene_sets.gmt) | 32 个非空基因集，每行依次为集合 ID、论文链接和基因，制表符分隔 |
| [gene_sets.csv](gene_sets.csv) | 33 个原始列名与集合 ID 的对照表，含基因数、原始引文、来源列和分号分隔的基因列表 |
| [gene_sets_long.csv](gene_sets_long.csv) | 1,053 条集合与基因的对应记录，每条标明 Excel 单元格 |
| [source_tables/table_s16.csv](source_tables/table_s16.csv) | 工作表单元格值，保留原顺序及空白位置 |
| [QC_REPORT.md](QC_REPORT.md) | 空列、原始拼写、合并引文与核验范围 |

## 常用集合

| 集合 ID | 原表名称 | 基因数 |
| --- | --- | ---: |
| `HV2026_GABA_SYNTHESIS` | GABA synthesis | 18 |
| `HV2026_GABA_RECEPTOR` | GABA receptor | 60 |
| `HV2026_GABA_TRANSPORT` | GABA transport | 13 |
| `HV2026_GABA_SECRETION` | GABA secretion | 6 |
| `HV2026_TLS_IMPRINT` | TLS imprint | 28 |
| `HV2026_MACROPHAGES_M1` | Macrophages M1 | 4 |
| `HV2026_MACROPHAGES_M2` | Macrophages M2 | 43 |
| `HV2026_SENSORY_NEURONS` | Sensory Neurons | 7 |
| `HV2026_SCHWANN_CELLS` | Schwan cells | 15 |

原表的 GABA secretion 6 个基因全部出现在 GABA transport 中。比较两类得分时需考虑这种重叠。GABA receptor 集合也包含下游信号分子，不能将 60 个成员全部解释成受体亚基。

## 用 R 读取

在仓库根目录运行以下代码。结果是命名列表，每个元素为一个基因向量。

```r
path <- "data/human/reference/gene_sets/Hernandez_Verdin_CancerCell_2026/gene_sets.gmt"
lines <- strsplit(readLines(path, encoding = "UTF-8"), "\t", fixed = TRUE)
ids <- vapply(lines, `[[`, character(1), 1L)
gene_sets <- setNames(lapply(lines, function(x) x[-c(1L, 2L)]), ids)
stopifnot(length(gene_sets) == 32L, !anyDuplicated(ids))
gaba_tls <- gene_sets[grepl("^HV2026_(GABA_|TLS_)", ids)]
lengths(gaba_tls)
```

评分前请检查表达矩阵行名与原始符号的匹配率，记录未匹配基因及所用的别名映射。原表未提供权重、方向或评分参数。小鼠数据需另行进行同源基因映射。
