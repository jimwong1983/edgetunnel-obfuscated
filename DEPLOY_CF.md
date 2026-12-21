# 部署到 Cloudflare Pages（项目 cfoo-e8q）

本 fork 每天北京时间 6 点自动从 cmliu/edgetunnel 拉最新原版、混淆，并生成 `cfoo-e8q-pages.zip`（根目录只有 `_worker.js`）。

更新步骤：
1. 在本仓库首页点 `cfoo-e8q-pages.zip` → Download raw file。
2. Cloudflare 后台 → Workers & Pages → cfoo-e8q → Create deployment → Production → 上传这个 zip → Save and Deploy。
3. KV 绑定（变量名 `KV`）和 UUID 等环境变量沿用项目设置，不用改；订阅链接不变。

`wrangler.toml` 里的 KV id 是原作者的，网页上传不用它，忽略即可。
