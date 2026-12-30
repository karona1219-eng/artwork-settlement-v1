[README.md](https://github.com/user-attachments/files/37001719/README.md)
# 美工合作结算系统 V1.0

## 部署
这是一个单页网页项目。将 `index.html` 上传到一个新的 GitHub 仓库，再在 Netlify 中导入该仓库即可部署。

## 已配置
- Supabase 项目 URL 与 Publishable Key
- Supabase Auth 邮箱/密码登录
- 管理员 UID 限制
- 美工、作品、月度销售额管理
- 50% 自动结算
- 历史查询与 Excel 导出

## 注意
- 不要把 Supabase Secret Key 放进网页。
- 数据保存在 Supabase，不保存在网页文件中。
- 数据库访问依赖 Supabase RLS 策略及表权限。
