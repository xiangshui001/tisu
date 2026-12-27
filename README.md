# TISU · 体素场景组件

## 新作：栖山书院 · 山水藏书园

一座以江南书院和园林为灵感的体素图书馆：双层藏书楼、松风书斋、知鱼书屋、湖心读书亭、听雨水榭，以连廊、石拱桥和临水折廊相连。园内有叠山清泉、月洞门、松竹银杏、荷花、锦鲤、飞鸟和正在读书的人。

![栖山书院全景](docs/images/shanshui-overview.jpg)

- **打开新模型**：启动下方 HTTP 服务后访问 `http://localhost:8000/examples/shanshui/index.html`。
- **浏览**：拖动环绕、滚轮缩放、Shift 拖动平移；底部五个景点可近看建筑、人物和山水。
- **细节**：日光 / 暮色、揭瓦观书、动态暂停、留影、下载 GLB 模型。
- **离线单文件**：`npm ci` 后运行 `npm run build:garden`，直接双击 `dist/shanshui-library.html`；无需联网。
- **三维模型**：`npm run export:garden` 生成 `dist/shanshui-library.glb`。
- 源码与嵌入方式：[栖山书院说明](docs/shanshui.md)。

原有星穹图书馆组件、入口和示例继续保留。下文是星穹图书馆的使用说明。

可嵌入辞书工作台的 **星穹图书馆**：蓝金尖顶、哥特彩窗、三层书厅与开放回廊。当前版本用指定的摄像头轨迹参观建筑，支持暂停、拖动看四周、拖动进度、建筑剖视和昼夜切换。

## 选择场景

| 场景 | 从哪里看 | 如何接入 |
| --- | --- | --- |
| 星穹图书馆 | [全屏示例](examples/full-page/) 或 [嵌入示例](examples/library.html) | 默认分支包含 [组件源码](components/astral-library/) 和 [接入文档](docs/integration.md) |
| 栖山书院 | [园林全景](https://github.com/xiangshui001/tisu/blob/a40a276652e9c4fd96f140e08a39c72dc1d49142/docs/images/shanshui-overview.jpg) 与 [交互示例源码](https://github.com/xiangshui001/tisu/blob/a40a276652e9c4fd96f140e08a39c72dc1d49142/examples/shanshui/index.html) | 使用 [PR #2](https://github.com/xiangshui001/tisu/pull/2) 的[独立版本](https://github.com/xiangshui001/tisu/tree/a40a276652e9c4fd96f140e08a39c72dc1d49142)，启动本地服务后打开 `/examples/shanshui/` |

## 运行示例

```bash
git clone https://github.com/xiangshui001/tisu.git
cd tisu
python3 -m http.server 8000
```

- 嵌入示例：http://localhost:8000/examples/library.html
- 全屏示例：http://localhost:8000/examples/full-page/index.html
- 在线图书馆：[星穹图书馆](https://komorebi-voxel-library.xiangshuershu.chatgpt.site)（沿用原访问权限）。

无需 npm 安装或构建；Three.js 随组件保存，运行时无需 CDN、外部模型或图片。请通过 HTTP 服务打开，避免 file:// 的模块加载限制。

## 最短接入

保留 components/astral-library/ 完整目录，放进项目静态资源目录：

```html
<tisu-library id="library" style="height:560px" view="outside"></tisu-library>
<button id="visit">参观图书馆</button>
<script type="module">
  import {defineLibraryElement} from '/assets/astral-library/index.js';
  defineLibraryElement();
  document.querySelector('#visit').onclick = () => document.querySelector('#library').playPath('tour');
</script>
```

组件样式和控件位于 Shadow DOM 中；键盘仅处理获焦画布上的空格和 Esc。移除组件会停止动画、解除监听并释放资源；离开视口自动暂停。

## 指定镜头轨迹

镜头路线集中在 [camera-paths.js](components/astral-library/camera-paths.js)，每个节点只需指定位置、注视点、秒数与楼层。没有玩家控制或逐帧碰撞寻路。

```js
const panel = document.querySelector('tisu-library');
panel.setCameraPath('my-reading-tour', [
  {position:[0,3.15,6.8], target:[-4.2,2.6,5], floor:0, label:'阅览桌'},
  {position:[-1.65,3.15,3.2], target:[-4.2,2.6,5], duration:4, floor:0, label:'书页与铜灯'}
]);
panel.playPath('my-reading-tour');
panel.pausePath();
panel.resumePath();
panel.seekPath(.5);
```

内置路线：entrance、reading、gallery、upper、tour。整馆巡游沿右侧楼梯登上二层，再从中央书厅抬升镜头至三层；短路线用于看阅览桌、回廊或顶层展柜。每段在指定端点之间平滑移动，不会产生曲线过冲。自定义路线需要作者自行检查建筑遮挡。

内饰增加了星图纸张、铜质放大镜、尺子、蜡封、座钟、书架铭牌、目录卡标签、古卷展柜、流苏地毯和后窗彩色玻璃；与原模型一起按材质实例化绘制。

## 目录

```text
components/astral-library/   建筑、内饰、镜头路线、场景 API、Web Component、本地 Three.js
examples/library.html       工作台面板嵌入示例
examples/full-page/         全屏示例
models/catalog.json         场景目录
docs/integration.md         HTML / React / Vue 接入与路线 API
docs/verification.md        验证范围
tests/                      镜头轨迹、几何、输入范围、生命周期检查
```

## 版本与验证

2.0 将自由行走改为镜头路线；setMove() 已移除，原调用应改为 playPath() / pausePath() / resumePath()。enter()、setView()、剖视、昼夜与资源释放接口保留。

```bash
node --test tests/*.test.mjs
```

自动检查使用真实 Three.js 几何和模拟渲染器，包含整条镜头轨迹与实体建筑的相交检查。尚未完成浏览器 / GPU 实机渲染验收。详细范围见 [验证说明](docs/verification.md)，许可见 [第三方说明](docs/third-party.md)。
