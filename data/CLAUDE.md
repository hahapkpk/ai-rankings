module: data/
level: L2
parent: /CLAUDE.md
members:
  latest-snapshot.json: fetch-data.js 写出的四源快照。键为 version（3.0）、fetchedAt、sources。openrouter 含 leaderboard（today、week、month、trending，每档至多 50 条，字段 rank、model、slug、provider、contextLength、isFree、supportsReasoning、模态与每百万 token 价格）与 topModels（week 前 20）。valsai 含 swebench（表行 {headers,cells} 或百分比文本）与 method。arena 含 textLeaderboard（{headers,cells}）。terms 含 main.overall、main.overlap、main.urgency、main.nodeal，值为单元格数组。单源失败时该 source 带 error。build-page.js 读取本文件回写页面。
  meta.json: 同一次抓取写出的摘要。lastUpdated 取快照 fetchedAt。sources 四键 openrouter、valsai、arena、terms，各有 status（ok 或 error）与 itemCount（openrouter 为各 period 长度之和，valsai 为 swebench 长度，arena 为 textLeaderboard 长度，terms 为 main.overall 长度）。index.html 以 cache no-store 每 30 分钟拉取本文件，刷新 #updateTime 与新鲜度。
protocol: 变更时更新此头部，然后检查 CLAUDE.md
[PROTOCOL]: 变更时更新此头部，然后检查 CLAUDE.md
