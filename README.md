# JSPSF 专利实施例算例 / Instances used in the patent embodiments

本仓库公开一件发明专利申请实施例 2、实施例 3 所用的 **15 个顺序柔性作业车间调度（JSPSF）算例**：

- 1 个工程实例：3 件减速器箱体，每件 12 道工序，4 台设备（`housing3x12`）；
- 4 个文献算例（lit59 集合，后缀 `_SF`，即专利中的 JSP01、JSP27、JSP39、JSP42）；
- 10 个困难算例（c129 集合，后缀 `_SF2C`）。

## 选用算例一览

| 算例 | 所属集合 | 工件数×机器数 | 工序数 | 最好已知解 BKS | 文件 |
|---|---|---|---:|---:|---|
| `housing3x12` | engineering case (reducer housings) | 3x4 | 36 | 95 | [housing3x12.txt](instances/housing3x12.txt) |
| `01_la10_SF` | literature (lit59) | 10x10 | 100 | 1030 | [01_la10_SF.txt](instances/01_la10_SF.txt) |
| `27_la16_SF` | literature (lit59) | 15x10 | 225 | 1456 | [27_la16_SF.txt](instances/27_la16_SF.txt) |
| `39_se19_SF` | literature (lit59) | 15x10 | 225 | 1328 | [39_se19_SF.txt](instances/39_se19_SF.txt) |
| `42_182_SF` | literature (lit59) | 20x10 | 387 | 2856 | [42_182_SF.txt](instances/42_182_SF.txt) |
| `abz5_SF2C` | hard set (SF2C) | 10x10 | 100 | 912 | [abz5_SF2C.txt](instances/abz5_SF2C.txt) |
| `orb5_SF2C` | hard set (SF2C) | 10x10 | 100 | 716 | [orb5_SF2C.txt](instances/orb5_SF2C.txt) |
| `la21_SF2C` | hard set (SF2C) | 15x10 | 150 | 958 | [la21_SF2C.txt](instances/la21_SF2C.txt) |
| `swv4_SF2C` | hard set (SF2C) | 20x10 | 200 | 1192 | [swv4_SF2C.txt](instances/swv4_SF2C.txt) |
| `ta1_SF2C` | hard set (SF2C) | 15x15 | 225 | 977 | [ta1_SF2C.txt](instances/ta1_SF2C.txt) |
| `swv6_SF2C` | hard set (SF2C) | 20x15 | 300 | 1304 | [swv6_SF2C.txt](instances/swv6_SF2C.txt) |
| `ta23_SF2C` | hard set (SF2C) | 20x20 | 400 | 1185 | [ta23_SF2C.txt](instances/ta23_SF2C.txt) |
| `swv15_SF2C` | hard set (SF2C) | 50x10 | 500 | 2808 | [swv15_SF2C.txt](instances/swv15_SF2C.txt) |
| `ta41_SF2C` | hard set (SF2C) | 30x20 | 600 | 1830 | [ta41_SF2C.txt](instances/ta41_SF2C.txt) |
| `ta71_SF2C` | hard set (SF2C) | 100x20 | 2000 | 5464 | [ta71_SF2C.txt](instances/ta71_SF2C.txt) |

完整清单（含文件路径）见 [`selected_instances.csv`](selected_instances.csv)。

## 文件格式（TXT，全部编号从 1 开始）

```
第 1 行：  工序总数 工件数 机器数 固定工艺弧数
随后各行：工件号 工件内工序号 机器号 加工时间        （共“工序总数”行，工序全局编号按出现顺序 1,2,…）
最后各行：前序工序全局编号 后序工序全局编号        （共“固定工艺弧数”行）
```

固定工艺弧给出各工件内部的工艺优先关系（有向无环图），没有路径相连的同工件工序对可由调度自由定序；同一工件任一时刻只能加工一道工序，每台机器任一时刻只能加工一道工序，工序不可中断。

## 来源说明

- 文献算例来自 Zhou 等（2026，Computers & Operations Research 191, 107439）的 JSPSF 算例集，亦收录于 <https://github.com/zy111-max/JSPSF-benchmarks>；
- 困难算例保留 JSPLIB（<https://github.com/tamy0612/JSPLIB>）中对应经典算例的加工机器与加工时间，并重新生成工件内部的工艺优先关系；
- 第三方原始数据的权利归其原持有者所有。
