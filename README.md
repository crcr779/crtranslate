# Voice Translate (Netlify + OpenAI, safe)

前端使用浏览器 Web Speech API 语音输入，后端使用 Netlify Functions + OpenAI API 进行英/日 -> 中文翻译。

## 部署步骤
1. 创建 GitHub 仓库并上传 ZIP 解压后的文件。
2. 在 Netlify 导入仓库并部署。
3. 在 Netlify 网站设置 → Environment Variables 添加 `OPENAI_API_KEY`。
4. 点击 Deploy 即可访问网站。
