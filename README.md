# 诗行天下 · 诗人足迹地图

> 输入一位诗人，看他一生走过哪些地方，以及那些地方留下的诗词。

一个纯前端的单文件网页：在地图上标出诗人一生的重要行足迹，每个地点显示代表诗词的名称，点击诗词名即可阅读全文。

## 效果预览

![主界面](assets/preview.png)

点击地图上的诗词名，弹出全文卡片：

![诗词全文弹窗](assets/preview-poem.png)

## 功能特性

- **诗人检索**：输入姓名即时联想，或用快捷按钮切换常用诗人
- **足迹地图**：自动缩放到该诗人的全部行迹，每个地点带定位标记、地名和代表诗词名称
- **诗词全文**：点击地图上的诗词名或右侧列表，弹出全文卡片（含创作地点与背景说明）
- **地点聚焦**：点击右侧地点条目，地图平移聚焦到该处
- **柔性降级**：地图不可用时，右侧的行迹与诗词仍可正常浏览

## 数据规模

| 项目 | 数量 |
|---|---|
| 诗人 | 88 位（唐 48、宋 40） |
| 地点 | 246 处 |
| 诗词 | 269 首 |

收录范围从初唐四杰、李白杜甫，到苏轼、李清照、辛弃疾、文天祥等历代名家。

## 文件结构

```
.
├── index.html              # 成品网页（单文件，数据与样式全部内嵌，115 KB）
├── page-template.html      # 页面模板（含 /*__POETRY_DATA__*/ 等占位符）
├── poetry-data.js          # 诗人数据：基础 12 位
├── poetry-data-extra.js    # 诗人数据：扩充 76 位
└── assets/                 # 预览截图
```

## 快速开始

**在 WorkBuddy 中打开 `index.html`**：地图、足迹、诗词全文全部可用。

**直接用浏览器打开 `index.html`**：诗人检索、行迹列表、诗词全文均可正常使用；地图底图需要密钥代理（见下节），在无代理环境下会自动降级，仅隐藏底图瓦片。

无需构建、无需安装依赖、无需联网取数据——诗词正文已内置在网页中。

## 关于地图密钥（部署到 GitHub 前必读）

本项目遵循**前端零密钥**设计：网页源码里不包含任何地图密钥，地图请求通过一个服务端签名代理转发。在 WorkBuddy 预览环境中，这个代理由平台自动提供。

`index.html` 中的如下配置是 WorkBuddy 预览环境的占位符：

```js
window._TMapSecurityConfig = {
  serviceHost: 'http://127.0.0.1:__WB_HTTP_PORT__/_TMapService/_wbt/__WB_TMAP_SECRET__'
};
```

这些占位符**只有在 WorkBuddy 预览时才会被替换**。因此：

- 把 `index.html` 直接上传到 GitHub Pages 后，地图底图不会加载；诗词列表和全文弹窗仍然可用。
- 若要在公开站点上让地图正常工作，需要：
  1. 到[腾讯位置服务控制台](https://lbs.qq.com/dev/console/application/mine)申请 Key，并配置域名白名单；
  2. 搭建自己的服务端签名代理（**不要把密钥写进前端代码**，否则会被盗用）；
  3. 将 `index.html` 里的 `serviceHost` 改为你的代理地址。

地图 SDK 通过 `https://map.qq.com/api/gljs?v=1.exp` 引入，坐标使用 GCJ-02（火星坐标）。

## 数据来源与说明

- **诗词正文**：整理自 [chinese-poetry-api](https://github.com/palemoky/chinese-poetry-api) 的同源数据集 [palemoky/chinese-poetry](https://github.com/palemoky/chinese-poetry)（`fix-typo` 分支），作为静态数据内置，不依赖在线 API 运行时可用性。
- **诗人行踪**：API 不提供行踪数据，这部分依据史料与作品编年单独整理，选取代表性节点，同一地点可能多次到访。
- **坐标**：GCJ-02，仅用于示意，不作精确地理定位。
- 诗词正文版权归原作者所有；本项目仅供学习与交流使用。

## 维护指南

增删诗人或诗词时，修改 `poetry-data.js` 或 `poetry-data-extra.js`，然后重新注入模板生成 `index.html`：

```python
data  = open('poetry-data.js', encoding='utf-8').read()
extra = open('poetry-data-extra.js', encoding='utf-8').read()
tpl   = open('page-template.html', encoding='utf-8').read()
out   = tpl.replace('/*__POETRY_DATA__*/', data).replace('/*__POETRY_DATA_EXTRA__*/', extra)
open('index.html', 'w', encoding='utf-8').write(out)
```

数据对象格式：

```js
{
  id: "libai", name: "李白", dynasty: "唐", years: "701—762",
  title: "诗仙", color: "#c0392b", intro: "……",
  places: [
    {
      n: "匡山", c: "四川·江油", lat: 31.78, lng: 104.75,
      y: "约 720 年", note: "少年隐居读书……",
      poems: [
        { t: "访戴天山道士不遇", l: ["犬吠水声中，桃花带雨浓。", "……"] }
      ]
    }
  ]
}
```

字段说明：`n` 地名、`c` 省市、`lat`/`lng` 坐标、`y` 年代、`note` 背景说明；诗词中 `t` 为标题、`l` 为正文句子数组。

## 技术栈

原生 HTML / CSS / JavaScript，无框架、无构建步骤；地图使用腾讯地图 GL JS，自绘标签层（带墨卡托投影兜底）。
