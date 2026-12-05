# SO-101 夹爪：D405 相机支架 + Seeed 式舵机仓

[English](README.md) | 简体中文

这是 SO-101 从动臂固定爪（`Wrist_Roll_Follower`）的替换件。

- 带 Intel RealSense D405 腕部相机支架。支架取自 TheRobotStudio，相机位置与原版相同。
- 除舵机仓和支架外，其余部分就是 SO-101 官方件。
- 舵机仓参照 Seeed Studio 调整版 SO-101，把舵机接触的面放大 0.20 mm。STS3215 舵机可以直接推进去，不用硬塞。

![总装渲染](preview/renders/hero.png)

> **状态：** 目前只在 CAD 中验证过，包括几何对比、舵机插入扫描、动爪扫描和切片，还没有实际打印和装配。请先打印试装环，也欢迎在 Issues 里反馈装配结果。

## 为什么做这个

- TheRobotStudio 的 `Wrist_Roll_D405_Holder` 是在 SO-100 固定爪（`Wrist_Roll_08c`）上加的支架，本体不是 SO-101。SO-100 本体在舵机接插件一侧有一块拧螺丝的台阶。插入扫描显示，舵机推到离到底 3.1 mm 时，会在高度方向和这块台阶干涉 1.4 mm，所以舵机很难装进去。
- SO-101 官方固定爪在舵机宽度方向有 0.05 mm 过盈。Seeed Studio 调整版把仓面放大了 0.2 mm，装起来顺畅，但没有 D405 支架。

## 改了什么

下面没有列出的部分，都与官方 `Wrist_Roll_Follower_SO101` 完全一致。

1. **舵机仓**（预览中的橙色）：5 个面各外移 0.200 mm。另有 1 条 45° 倒角边同步外移，否则角上会留下一条 0.2 mm 的棱。

   | 面（舵机坐标系） | 面积 mm² | 原间隙 → 新间隙 mm |
   |---|---|---|
   | 宽度 −Y（靠线夹一侧） | 1005 | −0.001 → 0.199 |
   | 宽度 +Y | 280 | −0.049 → 0.151 |
   | 顶面 +Z（舵盘侧） | 272 | 0.101 → 0.301 |
   | 底面 −Z 两级台阶 | 178 / 176 | 0.199 → 0.399 / 0.299 → 0.499 |

   面只在舵机碰得到的范围内移动。线夹侧面与 −Y 侧壁共面，Seeed 的文件把它也削掉了 0.2 mm；这里没有照做，线夹保持 SO-101 原样。

2. **D405 支架**（浅灰）：把 TheRobotStudio 原件减去 SO-100 本体，剩下的支架按舵机坐标放到 SO-101 上。相对 SO-100，SO-101 把舵机仓连同这面侧壁整体挪了 0.95 mm，支架也跟着挪。因此相机相对舵机和动爪的位置与 TheRobotStudio 原版相同。

3. **支架根部适配**（青色）：
   - SO-101 的墙顶比 SO-100 低，还带斜面，所以支架根部向下补了 3.9 mm，坐实在墙顶上。
   - 根部在 SO-101 线夹上方开了一个朝 +x 的缺口（r 2.5 圆角），线夹和钥匙孔保持原样。舵机线从侧面按进去即可，不用穿线。
   - 缺口旁边的根部内侧加了一条 1.5 mm 的筋，离 M2 沉孔 0.65 mm。根部的抗弯截面模量约为原支架板的 111%。

## 验证（CAD）

| 项目 | 结果 |
|---|---|
| 舵机插入扫描（整个插入行程） | 宽度方向间隙 0（官方 −0.05，Seeed 0）；高度方向 0.40 mm（官方 0.20，Seeed 0.40）；全程无卡点 |
| 同样扫描 TheRobotStudio 的 D405 夹爪 | 离到底 3.1 mm 处干涉 1.4 mm |
| 舵机模型与零件重叠 | 无（官方件有 0.02–0.05 mm 过盈） |
| 与 SO-101 官方件对比 | 只有上述 5 个面不同（0.2 mm，倒角处 0.3 mm）；线夹偏差 ≤ 0.0013 mm |
| 与 Seeed Studio 版对比 | 仓面一致，插入曲线重合。Seeed 削线夹的改动，以及舵盘一侧几块小填充块（约 140 mm³），都没有采用 |
| 孔和边 | 原有孔全部保留。舵机的 2 个 M2 底孔短了 0.2 mm，与 Seeed 版相同。墙顶外侧一段 r3 圆角被支架根部盖住，TheRobotStudio 原版也是这样 |
| 仓壁最薄处 | 1.1 mm（官方 1.3 mm） |
| 动爪全行程 −10°…100° | 离支架 ≥ 6 mm，离 D405 外形 ≥ 26 mm |
| STL 导出 | 封闭、单实体，与 STEP 偏差 ≤ 0.013 mm |

曲线图见[插入扫描](preview/insertion_check.png)和[线夹截面对比](preview/clip_compare_official_seeed_ours.png)，原始数据在 [`checks/`](checks/)。

## 打印

1. **先打试装环** [`print/FitTest_Ring_0p20_print.stl`](print/FitTest_Ring_0p20_print.stl)：约 21 分钟、4 g，不需要支撑。材料和参数与主件相同。
   - 舵机能用手推进去且不晃：打 0.20 版主件。
   - 太紧：再打 `FitTest_Ring_0p30_print.stl`，合适就用 0.30 版主件。
   - 0.30 版在同样 5 个面上再放 0.1 mm，高度方向间隙变为 0.50 mm。宽度方向最紧的地方在仓底一小块侧面上，Seeed 也没动它，所以宽度太紧时 0.30 帮助有限。这种情况应先校准流量，或在切片软件里加 0.05 mm 的 X-Y 孔洞补偿。
2. **主件** [`print/SO101_Gripper_D405_SeeedFit_0p20_print.stl`](print/SO101_Gripper_D405_SeeedFit_0p20_print.stl)：方向已经摆好，+X 朝上、舵机仓开口朝上，与 TheRobotStudio 和 Seeed 的摆法一致。占地 112.5 × 110 mm，高 65.2 mm。
   - 材料：PETG-CF。
   - 支撑：要开，用树状支撑，阈值 30°。需要支撑的位置有两处：D405 支架朝下的侧边；线夹右块下方一小块（约 9 mm²，在钥匙孔的缝里，打完用镊子沿缝推出来）。舵机仓内是竖直墙，不需要支撑。
   - Bambu Studio 估算：
     - 支撑也用 PETG-CF：约 2.3 h、39 g。推荐这种，因为支撑面都不是配合面。
     - 支撑接触面用 Support for PLA/PETG：约 3.8 h、60 g，其中换料塔 17 g。

## 装配

1. 舵机：从仓口推入，方向与 SO-101 相同，用原来的舵机螺丝固定。孔位和孔径都没改。
2. 舵机线：从支架缺口的 +x 侧塞进去，向下按进线夹的钥匙孔。走线与 SO-101 相同。
3. D405：用 2 颗 M3 螺丝固定，孔位和沉孔与 TheRobotStudio 原版支架相同。
4. 动爪和手腕接口：用 SO-101 官方件，没有改动。

## 文件

| 路径 | 内容 |
|---|---|
| `print/SO101_Gripper_D405_SeeedFit_0p20_print.stl` | **主件（推荐）**，已摆好打印方向 |
| `print/SO101_Gripper_D405_SeeedFit_0p30_print.stl` | 备用件，仓面 +0.30 mm |
| `print/FitTest_Ring_0p20_print.stl`、`print/FitTest_Ring_0p30_print.stl` | 试装环：舵机仓的 7 mm 切片，包含全部配合面 |
| `cad/*.step`、`cad/*.stl` | SO-101 装配坐标系下的零件，STEP 可在 CAD 软件里继续修改。`*_no_bracket` 是不带 D405 支架的 SO-101 + Seeed 式仓位 |
| `preview/SO101_D405_SeeedFit_3D.html` | 3D 总装预览：可拖动动爪滑块，可切换对比 SO-101 官方件和 TheRobotStudio 的 D405 夹爪。GitHub 不渲染 HTML，请下载后用浏览器打开，离线可用 |
| `preview/print_plate_3D.html` | 打印板摆放预览 |
| `preview/contact_sheet.png`、`preview/renders/` | 渲染图 |
| `checks/` | 插入扫描、Seeed 对比、切片、STL 导出检查的原始数据 |

![渲染图](preview/contact_sheet.png)

## 致谢与许可

- 基于 [TheRobotStudio SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100)（Apache-2.0）中的 `Wrist_Roll_Follower_SO101` 和 `Wrist_Roll_D405_Holder` 修改。上游文件和改动见 [NOTICE](NOTICE)。
- 舵机仓放大的方法参照 Seeed Studio 调整版 SO-101，数据是根据 Seeed Studio wiki 上的 STL 逐面测出的。仓库中不包含 Seeed Studio 的文件。
- HTML 预览内嵌 [three.js](https://threejs.org) r149，MIT 许可（[LICENSES/three.js-MIT.txt](LICENSES/three.js-MIT.txt)）。
- 本项目以 [Apache License 2.0](LICENSE) 发布。
- Intel 和 RealSense 是 Intel Corporation 的商标。本项目与 TheRobotStudio、Seeed Studio、Hugging Face、Intel 没有关联，也未获其认可。
