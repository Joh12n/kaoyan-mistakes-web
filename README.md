# 考研错题集 · 静态只读快照

本仓库是「考研错题集」应用导出的**只读浏览版**，托管在 GitHub Pages：
不用后端即可浏览全部错题（题目图片、题干文字、408 答案、题解、笔记、练习统计）。

## 使用

- 打开 GitHub Pages 地址（仓库 Settings → Pages → main 分支根目录启用）；
- 顶部切换科目（高数 / 408 计组 / 408 数据结构 / 408 操作系统 / 408 计网）；
- 搜索框可按编号或题目文字过滤；
- **每页 20 道题**，底部/顶部翻页（可跳页）；点击任意题目打开详情弹层：
  题目原图、题干文字、笔记直接可见；**正确答案、题解、答案默认隐藏**，点对应按钮才显示；
- 本页**只能看不能写**：作答记录、AI 咨询、导入新题请使用完整版应用。

## 数据来源与更新

由本地脚本 `export_static_site.py` 从 MySQL 导出并压缩（WebP）：

- `data.js`：题目文本/章节/答案/题解/笔记（自动生成，勿手工编辑）；
- `images/`：压缩后的题目图与题解图。

**每周更新步骤**（在本地电脑执行，双击即可）：

1. 双击 `App\更新错题库到Github.bat`
   （或手动：`conda activate mcp` → `python scripts/export_static_site.py` →
   `git add -A && git commit -m "weekly snapshot" && git push`）
2. 首次使用前需设置一次远程仓库：
   ```bat
   cd App\kaoyan-mistakes-web
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   ```

## 隐私提醒

- 本仓库内容**公开可见**：题目图片与文字会随 Pages 公开，请确认不介意分享这些错题内容；
- 仓库内**不含**任何 API key、验证码、数据库密码（均在本地后端）；
- 如果只想给固定朋友看，可把仓库设为 Private（GitHub 免费版私有仓库不支持 Pages），
  或改用 Cloudflare Pages 等支持私有部署的平台。
