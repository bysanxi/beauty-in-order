# 行星花环 · Planetary Rosettes

[中文](#中文) · [English](#english)

![首页的七颗行星和中央轨迹合成图 / Seven planet views and the combined orbit map](docs/screenshots/overview.png)

## 中文

行星花环是一个浏览器里的轨道动画。地球与各颗行星绕太阳运行，两者之间的连线逐步累积成花环。首页将七颗行星排在外圈，中央在同一 AU 比例下叠加它们的轨迹。

### 开始使用

下载或克隆本仓库后，直接用浏览器打开 [`planetary-rosettes.html`](planetary-rosettes.html)。

- 首页的七个圆盘各播放一轮，地球在每个圆盘里转一圈的时间相同。用左下角的「合成图」切换倍率，选择「全景 1×」可看到完整的外行星轨道。
- 点击外圈圆盘进入行星详情。点击画布或按空格可暂停和继续，按 `Esc` 返回首页。底部可调整播放速度和结束后是否显示星球。
- 「下载 PNG」生成 3200 × 3200 的图片。「录制为 MP4」可录制首页或当前详情，再点一次可提前结束。首页视频保留当前合成图倍率。这项功能在仅支持 WebM 的浏览器里会保存为 WebM。

轨道半径取 [NASA JPL 的行星轨道半长轴](https://ssd.jpl.nasa.gov/planets/approx_pos.html)，地球轨道取 1 AU。为绘制循环可闭合的花环，动画使用圆轨道近似，并将每段动画的周期调整到整数圈。

## English

Planetary Rosettes is a browser-based orbit animation. As Earth and another planet orbit the Sun, a series of lines between them builds up into a rosette. The overview arranges seven planet views around a combined map that uses a common astronomical-unit scale.

### Getting started

Download or clone this repository and open [`planetary-rosettes.html`](planetary-rosettes.html) directly in your browser.

- Each planet view runs through one cycle, with Earth taking the same time per orbit in every view. Use the bottom-left zoom selector to inspect the combined map. Select **全景 1×** to fit the outer orbits on screen.
- Click an outer disc to watch its rosette form. Click the canvas or press `Space` to pause or resume, and press `Esc` to return to the overview. The bottom controls adjust playback speed and whether planets stay visible at the end.
- The PNG button saves a 3200 × 3200 image. The MP4 button records the overview at its current zoom or the open planet detail. Click it again to finish early. Browsers that only support WebM recording save a WebM file.

Orbit radii use [NASA JPL’s planetary semi-major axes](https://ssd.jpl.nasa.gov/planets/approx_pos.html), with Earth set to 1 AU. The animation uses circular orbits and adjusts the periods so that each rosette closes after a whole number of revolutions.

## 截图 · Screenshots

**岁星详情的绘制过程 · Jupiter detail in motion**

![木星与地球在绘制过程中形成的连线 / Lines between Earth and Jupiter midway through the animation](docs/screenshots/jupiter-detail.png)

## 许可证 · License

[Apache License 2.0](LICENSE)
