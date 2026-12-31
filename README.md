# H FDE
原创三栏 FDE 知识助手前端。GitHub Pages 静态托管，独立 Cloudflare Worker 代理新版 Dify Agent API。

## 本地预览
```sh
python3 -m http.server 8080
```
访问 http://localhost:8080 。未配置代理时会明确显示待连接 API，并提供已发布 Dify Agent 的直接入口；不会伪造回答或检索。

## GitHub Pages
创建公开仓库 h-fde，将本项目文件提交至 main 分支。设置 Settings → Pages → Deploy from a branch → main → /(root)。预期地址 https://h777000.github.io/h-fde/ ，实际地址以 GitHub 部署结果为准。无需构建依赖。

## 连接 Dify
GitHub Pages 本身无法安全保管 API 密钥。需要部署 Worker。请在自己的 Cloudflare 账号中完成：
```sh
cd worker
npx wrangler login
npx wrangler secret put DIFY_API_KEY
npx wrangler deploy
```
按提示输入 Dify 应用 API Key，不要写进仓库。确认 wrangler.toml 中 ALLOWED_ORIGINS 是 GitHub Pages 网页的实际 origin（不包含 /h-fde/）。将部署输出的 HTTPS Worker URL 填入 config.js 的 apiBase，然后提交。

新版 Agent 使用 /v1/chat-messages streaming 模式；Worker 只转发必要回答、明确的知识检索活动以及可识别的引用，不发送内部推理文本。新版 Agent 通常没有传统的 retriever_resources 字段，若实际工具结果没有可靠的来源字段，右侧明确显示未返回引用。需要实测实际 Dify Agent 的返回形状后再扩展来源解析。

## 公开测试注意事项
- 对所有访客开放前，确认知识库内容可以公开。已发布 Agent 的直接入口仍可能独立消耗额度。
- Worker 包含每 IP 速率限制和来源校验；Origin 不是身份验证，IP 限流不等于全局预算保护。长期公开服务建议增加验证码、全局配额和身份校验，设置模型账单限额。
- 当前历史仅保存在本机浏览器，清空本地历史不会删除服务端对话。停止按钮只停止浏览器接收，不保证取消远端执行。
- 本项目不含真实 API Key，不保证 Dify Cloud 的套餐额度或账号权限。
