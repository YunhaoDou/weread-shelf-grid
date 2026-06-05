# weread-shelf-grid

> 微信读书书架瀑布流可视化。零依赖单页应用,自动生成式封面 + SVG 阅读进度环。

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## 它做什么

把你微信读书的书架变成一面**视觉化的瀑布流书墙**:

- 每本书根据书名 hash 生成独特的渐变色封面(从 10 种配色中挑)
- 封面右上角 SVG 进度环显示阅读进度
- 支持按分类、状态、阅读进度/时间/书名筛选与排序
- 4 项汇总:藏书、已读完、在读、平均进度
- 响应式布局:4 列 → 3 列 → 2 列 → 1 列

## 快速开始

```bash
git clone https://github.com/YunhaoDou/weread-shelf-grid.git
cd weread-shelf-grid
open index.html
```

默认载入 `sample-data.json`(40 本模拟书)。

## 数据格式

JSON 数组,每本书:

```json
{
  "title": "百年孤独",
  "author": "加西亚·马尔克斯",
  "category": "文学小说",
  "total_pages": 480,
  "progress": 0.85,
  "reading_time": 720
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `title` | string | 书名(必须)|
| `author` | string | 作者 |
| `category` | string | 分类(用于筛选)|
| `progress` | float | 0~1 阅读进度 |
| `total_pages` | int | 总页数 |
| `reading_time` | int | 累计阅读分钟数 |

## 接入官方 WeRead Skill

通过任一 [WeRead Skill](https://github.com/YunhaoDou/awesome-weread#skill-安装包) 拉书架,转成上面格式即可。

## 为什么不用真实封面

- 微信读书封面有版权和 CDN 鉴权问题,直接引用容易失效
- 生成式封面**保证视觉一致性**且零外部依赖
- 想用真实封面,加 `cover_url` 字段后修改 `index.html` 中的 `bookCard()` 即可

## 隐私

- 全本地处理,无网络上传
- 单文件可离线使用

## 许可

[MIT](LICENSE)
