<div align="center">

# 施工员助手

**现场随手能算的网页小工具集 —— 不装软件、不注册、手机也能开。**

<p>
  <img src="https://img.shields.io/badge/形态-网页小程序-1F6FEB?style=flat-square" alt="形态">
  <img src="https://img.shields.io/badge/跨端-电脑%20%2F%20手机%20%2F%20平板-2EA043?style=flat-square" alt="跨端">
  <img src="https://img.shields.io/badge/依据-GB%2050009%20%C2%B7%20TB%2010110%20%C2%B7%20GB%2055023-8250DF?style=flat-square" alt="依据">
</p>

<a href="https://tumuzhushou.github.io/"><b>👉 打开主页 tumuzhushou.github.io</b></a>

</div>

---

## 算什么

现场做模板支架、浇筑方案时那些"手边没有软件、又必须马上给个数"的小活，做成网页，点开即用：

| 工具 | 干什么 | 主要依据 |
|---|---|---|
| [模板支架施工荷载组合计算](https://tumuzhushou.github.io/zuhetable_page.html) | 10 类施工荷载按分项系数／组合系数组合，同时给强度与刚度两套组合结果 | GB 50009-2012、TB 10110-2011 |
| [支架立柱下混凝土构件局部受压承载力](https://tumuzhushou.github.io/jubushouya_page.html) | 立柱压在下部混凝土构件上，算局部受压是否够、底面积要多大 | GB 50010-2010 局部受压 |
| [新浇筑混凝土侧压力](https://tumuzhushou.github.io/hntceyali_page.html) | 侧压力标准值、有效压头高度，给模板与对拉螺栓定荷载 | JGJ 162-2008 |
| [满堂式模板支架风荷载计算](https://tumuzhushou.github.io/mantang_wind.html) | 四步计算 wₖ：基本风压、μz、βz、μs；密目网与敞开桁架分工况 | GB 50009-2012、JGJ 130-2011 |
| ~~[模板支架风荷载（旧实现、已弃用）](https://tumuzhushou.github.io/fenghezai_page.html)~~ | 已由上面的新页取代，仅作历史参考 | GB 50009-2012 |
| ~~[风振系数计算（旧实现、已弃用）](https://tumuzhushou.github.io/fengzhenxishu_sigalwin.html)~~ | 旧版风荷载页弹窗组件，新页已内置 βz 计算 | GB 50009-2012 8.4 |

> 旧的“模板支架风荷载”和“风振系数计算”页面已标记为**旧实现、已弃用**，不再出现在站点导航中。

<div align="center">
  <img src="https://raw.githubusercontent.com/tumuzhushou/tumuzhushou/main/shots/home.png" alt="施工员助手主页" width="88%">
</div>

## 特点

- **开箱即用**：纯静态网页，双击就能开，也可加到手机主屏当 App 用；断网时已打开的页面照常算。
- **算给现场看**：每页都把依据条文写在表单上方，结果带上分项系数与组合项，能直接抄进交底或方案。
- **参数有提示**：容易错的量（有效压头高度、体型系数取值、修正系数）配示意图，不用翻册子。

<div align="center">
  <img src="https://raw.githubusercontent.com/tumuzhushou/tumuzhushou/main/shots/zuhe.png" alt="荷载组合计算页" width="88%">
  <br><sub>荷载组合页：10 类荷载逐行输标准值，系数可改，右侧实时出组合值</sub>
</div>

## 另见

**ManualCTK** — 桥梁施工结构验算桌面工具箱（满堂模板支架、双排落地作业架、型钢悬挑架、受弯构件，出 Word 计算书）：[github.com/gyl3dwork/gyl3dwork](https://github.com/gyl3dwork/gyl3dwork) · [手册站](https://gyl3dwork.github.io/)

---

## 免责声明

本工具的计算结果供施工现场快速估算与方案编制参考，**正式施工方案须由具备相应资格的注册人员复核签认**；规范版本以工程所在地现行有效版本为准，条文号与限值请以纸质规范核对。