# Proofeed

带证据的 AI 资讯与应用平台原型（纯静态，无后端）。

## 部署到 GitHub Pages
1. 新建仓库，把本目录所有文件（含 `.nojekyll`）上传到仓库根目录。
2. Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main`，目录 `/ (root)`，保存。
3. 约 1 分钟后访问 `https://<用户名>.github.io/<仓库名>/`。

## 说明
- 画像、收藏、观点等只存在访问者自己浏览器的 localStorage。
- “让 Claude 回答”“Claude 扮演同行”等功能只在 claude.ai 内可用，公开站点会自动退回规则版。
- 繁体切换从 jsDelivr 加载 opencc-js。
- 钱包价格、投资项目板、示例企业、同行身份均为演示数据。
