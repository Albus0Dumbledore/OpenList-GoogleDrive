# Google OAuth 个人验证页面

本仓库用于存放个人 OAuth 应用的公开主页和隐私政策页面，主要服务于 **OpenList** 挂载 Google Drive 的授权需求。

## 📌 背景说明

在 Google Cloud Console 创建 OAuth 客户端时，若要发布应用（避免 Refresh Token 每 7 天过期），Google 强制要求提供公开的应用主页和隐私政策链接。

本仓库利用 **GitHub Pages** 免费托管这两个极简页面，专门用于满足 Google 的验证要求。

## 📂 文件结构

- `index.html`：应用主页。简单说明该应用仅供个人使用，用于连接自己的 Google Drive。
- `privacy-policy.html`：隐私政策页面。明确声明不收集、不存储、不分享任何用户数据。

## 🚀 如何使用

1. **开启 GitHub Pages**
   - 进入本仓库的 `Settings` -> `Pages`。
   - Source 选择 `Deploy from a branch`，Branch 选择 `main`，目录选 `/ (root)`，点击 `Save`。
2. **获取链接**
   - 等待 1-3 分钟，页面顶部会生成你的专属网址（格式通常为 `https://<你的用户名>.github.io/<仓库名>/`）。
   - 你的两个链接分别是：
     - 应用主页：`https://albus0dumbledore.github.io/OpenList-GoogleDrive/`
     - 隐私政策：`https://albus0dumbledore.github.io/OpenList-GoogleDrive/privacy-policy.html`
3. **填写到 Google Cloud Console**
   - 将上述两个链接填入 **Branding（品牌信息）** 页面。
   - **已授权域名** 填入：`albus0dumbledore.github.io`

## ⚠️ 注意事项

- **无需登录访问**：在填入 Google Cloud Console 前，请务必使用浏览器的**无痕模式**打开这两个链接，确认在未登录状态下可以正常访问。
- **仅供个人使用**：本页面内容仅用于个人工具验证，不涉及任何商业用途或实际数据交互。

## 📄 许可证

MIT License
