
# Artemo OpenAI Backend with /diag

- 健康检查：/ 返回 {ok: true}
- 自检接口：/diag 返回 {has_openai_key: true/false}

## 部署步骤
1. 上传到 GitHub 仓库根目录（包含 app.py / requirements.txt / Procfile / railway.json）
2. Railway → New Project → Deploy from GitHub Repo
3. Variables → 新增 OPENAI_API_KEY=sk-...
4. Settings → Domains 复制域名
5. 验证：
   - https://your-domain/ → 健康检查
   - https://your-domain/diag → 显示是否读到 Key
