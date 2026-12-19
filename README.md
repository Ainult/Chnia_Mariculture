# 中国沿海养殖设施分布图 · 2018、2020、2022

[下载三期数据 / Download](https://pan.baidu.com/s/1YTYQPh7D741Jb-m_a0M6ig?pwd=a4er) · 百度网盘 / Baidu Netdisk · 提取码 / Code **`a4er`**

[论文 / Paper](https://doi.org/10.3390/rs17071227) · [BibTeX](citation.bib) · [OMAD-6 标注样本 / Training data](https://github.com/Ainult/OMAD-6)

这套数据记录了 **2018、2020、2022 年**中国沿海六类养殖设施的位置与范围，可用于统计养殖面积、比较不同海域的养殖布局、分析设施分布随时间的变化。三期制图总体精度均超过 **94%**。

These maps show the location and extent of six types of mariculture facilities along China's coast in 2018, 2020 and 2022. Use them to compare facility footprints across regions and years.

## 影像时间与精度 / Image dates and validation

| 制图年份 / Map year | 原始影像时间范围 / Image window | 核验样本点 / Validation points | 总体精度 / Overall accuracy |
| --- | --- | ---: | ---: |
| 2018 | 2017-07-01 – 2019-06-30 | 10,000 | 94.53% |
| 2020 | 2019-07-01 – 2021-06-30 | 10,000 | 94.79% |
| 2022 | 2021-07-01 – 2023-06-30 | 10,000 | 94.55% |

各地从对应时间窗口内选取接近目标年份、清晰少云的影像。每期核验 10,000 个样本点，总体精度包含背景类别，详见[论文表 4–6](https://www.mdpi.com/2072-4292/17/7/1227)。

Acquisition dates vary by location within each window. Overall accuracy includes the background class and is based on 10,000 validation samples per map year.

## 养殖设施分布 / Coastal distribution

[![中国沿海六类养殖设施分布图，左上为2018年，右上为2020年，左下为2022年，右下为图例](figures/distribution.png)](figures/distribution.png)

点击图片可放大。左上、右上、左下依次为 2018、2020、2022 年。右下图例对应传统网箱（TCC）、深水网箱（DWCC）、浮筏（FRC）、延绳式（LC）、筏架（RC）及立柱式（BC）养殖。

Panels (a), (b) and (c) show 2018, 2020 and 2022. See [OMAD-6](https://github.com/Ainult/OMAD-6) for examples of the six facility types.

## 使用说明 / Using the maps

- **空间范围**　研究区包括中国大陆海岸线向海延伸 50 公里的海域，以及部分离岸岛屿周围 10 公里的海域。论文中的区划匹配分析仅覆盖沿海七省。
- **空间参考**　论文记录的制图成果为 WGS 1984 坐标系下的矢量数据。计算面积时，建议采用适合研究区的等积投影或测地面积算法。
- **解读限制**　光学影像主要反映海面可见的设施，底播养殖等方式可能漏检。图中没有设施记录的海域仍可能有养殖活动。

The study mapped waters within 50 km of the mainland coast and 10 km of selected offshore islands. The seven-province zoning analysis covers a subset of that area. The published maps use WGS 84 vector polygons. Use an appropriate equal-area projection or a geodesic method for area calculations. Optical imagery may miss farming without visible surface structures, such as bottom culture.

## 引用 / Citation

Mo, Z., Chen, Y., Zhang, X., Wang, Z., & Zhang, Q. (2025). [Spatiotemporal Trends and Zoning Geospatial Assessment in China’s Offshore Mariculture (2018–2022)](https://doi.org/10.3390/rs17071227). *Remote Sensing*, 17(7), 1227.

[BibTeX](citation.bib) · The map reproduces Figure 5 from Mo et al. (2025). The figure panel was extracted from the published article under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Consult the applicable data terms before redistributing the map files.
