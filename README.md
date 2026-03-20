# 个人主页

一个简洁的个人主页展示网站。

## 内容修改

所有内容都在 `src/data/` 目录下修改：

- `profile.json` - 基本信息（姓名、邮箱、头像等）
- `education.json` - 教育背景
- `experience.json` - 工作经历
- `projects.json` - 项目经历
- `portfolio.json` - 作品集
- `publications.json` - 出版物
- `skills.json` - 技能

修改后刷新页面即可看到更新。

## 开发

```bash
npm install
npm run dev
```

访问 http://localhost:5173

## 部署到 Vercel（免费）

1. 将代码推送到 GitHub
2. 访问 https://vercel.com
3. 使用 GitHub 登录
4. 点击 "New Project" 导入你的仓库
5. 点击 "Deploy"

## 添加图片

将图片放到 `public/images/` 目录下，然后在对应的 JSON 文件中引用，例如：

```json
"avatar": "/images/avatar.jpg"
```
