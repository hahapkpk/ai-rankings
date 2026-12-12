module: .github/workflows/
level: L2
parent: /CLAUDE.md
members:
  update-ai-rankings.yml: 工作流 Update AI Rankings。触发 cron `0 0 * * *`、`0 6 * * *`、`0 12 * * *`（北京时间 08:00、14:00、20:00）、workflow_dispatch，以及 main 上 index.html 与 data/** 的 push。job update-and-deploy 跑在 ubuntu-latest，timeout-minutes 15，Node 22。顺序为 checkout、npm install、node fetch-data.js（NODE_ENV=production）、node build-page.js、比较 index.html 与 data/。有 diff 时由 github-actions[bot] 提交并 push。随后 configure-pages、upload-pages-artifact（排除 node_modules、.github、.git）、deploy-pages。environment 为 github-pages。权限 contents、pages、id-token 均为 write。concurrency 组 pages，cancel-in-progress 为 false。
protocol: 变更时更新此头部，然后检查 CLAUDE.md
[PROTOCOL]: 变更时更新此头部，然后检查 CLAUDE.md
