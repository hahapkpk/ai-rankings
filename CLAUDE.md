project: ai-rankings - 统一中文 AI 模型排行榜，汇合 OpenRouter、Vals AI、Arena AI 与 TERMS-Bench
stack: Node.js + Puppeteer ^24.0.0 + GitHub Actions（Node 22）+ GitHub Pages
directory:
  fetch-data.js: Puppeteer 抓取四源，写入 data/latest-snapshot.json 与 data/meta.json
  build-page.js: 读取快照与 index.html，回写时间戳、OpenRouter 表体与 data-updated
  index.html: 静态中文仪表盘（六主题、四数据源），GitHub Pages 入口
  README.md: 在线地址、四源说明、每日三次刷新时刻与本地 npm 命令
  data/: 抓取产物（0 个子目录；2 个文件：latest-snapshot.json、meta.json；L2 为 data/CLAUDE.md）
  .github/workflows/: 抓取、回写并部署 Pages（0 个子目录；1 个工作流：update-ai-rankings.yml；L2 为 .github/workflows/CLAUDE.md）
config:
  package.json: 私有包 ai-rankings@1.0.0；scripts 为 fetch、build、update；依赖 puppeteer ^24.0.0
  package-lock.json: npm 依赖锁
  .gitignore: 忽略 node_modules、png、jpeg、terms-*.json、verify-*.png
