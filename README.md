# ★ GitHub Star 排行榜

全球 Star 最高的 GitHub 公开仓库排行榜。

打开 `index.html` 即可查看完整榜单（Top 100），Star 数超过 10 万的仓库目前共 147 个。

## 功能

- **实时数据**：打开页面优先拉取 GitHub API 实时榜单；一键刷新；可开启每 5 分钟自动刷新；API 限流（未登录每小时 60 次）时自动回落到本地快照。

- **分类**：按类别筛选（🤖 AI、📚 教程学习、⭐ Awesome 合集、🎨 前端、🛠 开发工具、🖥 系统 infra、📦 其他），按仓库 topics 自动归类。

- **语言筛选**：按主要语言筛选，并附语言分布统计条形图。

- **Star 区间**：50万+、30–50万、10–30万。

- **多种排序**：Star 数、Fork 数、最近更新、最新创建、排名上升。

- **排名变化**：实时榜单与本地快照对比，显示 ▲ 上升 / ▼ 下降 / NEW 新上榜。

- **我的收藏**：点 ☆ 收藏仓库（存在浏览器本地），可只看收藏。

- **搜索**：按仓库名、描述、作者、标签搜索。

- **导出 CSV**：把当前筛选结果导出为表格。

- **统计面板**：上榜仓库数、合计 Stars、平均 Stars、语言种类。

## Top 10（2026-12-11 快照）

| 排名 | 仓库 | 语言 | ⭐ Stars | Forks |
| --- | --- | --- | ---: | ---: |
| 1 | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | Markdown | 568,601 | 53,085 |
| 2 | [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | Unknown | 550,822 | 38,997 |
| 3 | [public-apis/public-apis](https://github.com/public-apis/public-apis) | Python | 504,220 | 57,150 |
| 4 | [morluto/rea](https://github.com/morluto/rea) | TypeScript | 496,063 | 119,349 |
| 5 | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | TypeScript | 460,168 | 47,411 |
| 6 | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | Python | 403,614 | 67,343 |
| 7 | [openclaw/openclaw](https://github.com/openclaw/openclaw) | TypeScript | 396,004 | 83,148 |
| 8 | [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | Python | 380,003 | 59,506 |
| 9 | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | TypeScript | 373,658 | 45,504 |
| 10 | [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) | Unknown | 365,628 | 85,237 |

完整 Top 100 见 [`data/top100.json`](data/top100.json)。

## 数据更新

- 每天 UTC 00:00 由 GitHub Actions 自动拉取 GitHub Search API（`stars:>100000`，按 Star 倒序）并更新 `data/top100.json`，见 `.github/workflows/update.yml`。

- 网页打开时优先拉取实时数据；API 限流时自动回落到本地快照。

## 本地查看

```bash
# 直接用浏览器打开 index.html 即可
# 或起一个本地服务：
python3 -m http.server
```
