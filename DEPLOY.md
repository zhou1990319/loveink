# InkAI 部署指南

## 项目信息
- GitHub 用户名: zhou1990319
- 域名: inkai.life
- 项目名: inkai-tattoo

## 部署步骤

### 第1步：下载并上传代码到 GitHub

```bash
# 在项目文件夹中执行
git init
git add .
git commit -m "Initial commit - Cyberpunk Tattoo AI Platform"
git branch -M main
git remote add origin https://github.com/zhou1990319/inkai-tattoo.git
git push -u origin main
```

### 第2步：部署到 Vercel

1. 访问 https://vercel.com/new
2. 点击 **Import Git Repository**
3. 选择 `zhou1990319/inkai-tattoo` 仓库
4. 点击 **Import**
5. 在配置页面：
   - Framework Preset: 选择 **Other**
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. 点击 **Deploy**

### 第3步：配置环境变量

在 Vercel 项目 Dashboard → Settings → Environment Variables 中添加：

```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
```

### 第4步：绑定域名 inkai.life

1. 进入 Vercel 项目 Dashboard → Settings → Domains
2. 输入 `inkai.life`，点击 **Add**
3. 根据提示配置 DNS：
   - 类型: A 记录
   - 名称: @
   - 值: 76.76.21.21
   
   或 CNAME 记录：
   - 类型: CNAME
   - 名称: www
   - 值: cname.vercel-dns.com

### 第5步：完成

等待 DNS 生效（通常几分钟到几小时），访问 https://inkai.life 即可。

## 技术栈
- React 18 + TypeScript
- Tailwind CSS + Framer Motion
- Webpack 5
- Meoo Cloud (Supabase)
