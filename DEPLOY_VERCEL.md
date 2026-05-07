# InkAI Vercel 部署指南（一键版）

## 你的域名是什么？

请告诉我你的域名，我会帮你配置好所有设置。

## 部署步骤（按顺序执行）

### 第1步：准备代码

我已经为你准备好了部署文件，你只需要：

1. 下载项目代码（点击界面上的下载按钮）
2. 解压到本地文件夹

### 第2步：上传到 GitHub

1. 打开 https://github.com/new
2. Repository name 填：`inkai-tattoo`
3. 选择 **Public**（公开）
4. 点击 **Create repository**
5. 在页面下方找到 "…or push an existing repository from the command line"
6. 复制那两行命令，在本地项目文件夹中执行：

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/你的用户名/inkai-tattoo.git
git push -u origin main
```

### 第3步：部署到 Vercel

1. 打开 https://vercel.com/new
2. 点击 **Import Git Repository**
3. 选择你的 `inkai-tattoo` 仓库
4. 点击 **Import**

### 第4步：配置环境变量

在 Vercel 配置页面，找到 **Environment Variables**，添加：

| Name | Value |
|------|-------|
| `VITE_SUPABASE_URL` | `https://inkai.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | `eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...` |

> 注意：上面的值是示例，你需要从 Supabase 控制台获取真实的值。

### 第5步：绑定域名

1. 部署完成后，进入 Vercel 项目 Dashboard
2. 点击 **Settings** → **Domains**
3. 输入你的域名，点击 **Add**
4. 按照提示配置 DNS 记录

### 第6步：完成！

等待几分钟，访问你的域名即可看到网站。

---

## 常见问题

**Q: 部署失败怎么办？**
A: 检查环境变量是否正确填写。

**Q: 域名绑定失败？**
A: 确保域名 DNS 已正确指向 Vercel。

**Q: 需要我帮忙？**
A: 告诉我你的 GitHub 用户名和域名，我可以提供更具体的指导。
