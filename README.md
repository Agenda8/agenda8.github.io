# Renda Jian (简韧达) — Academic Homepage

Personal academic homepage for [Agenda8](https://github.com/Agenda8), based on
[AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io).

Intended website: https://agenda8.github.io/

## 发布到 GitHub Pages

本仓库使用原模板的 Jekyll 构建方式，无需购买服务器。

1. 将个性化文件上传到 `Agenda8/agenda8.github.io` 的 `main` 分支，保持文件夹结构。
2. 打开仓库 **Settings → Pages**。
3. **Source** 选择 **Deploy from a branch**。
4. **Branch** 选择 **main**，目录选择 **/(root)**，点击 **Save**。
5. 在 **Actions** 查看 `pages build and deployment`。构建成功后访问上述网址。

只需修改上述 Pages 设置；无需添加 `.nojekyll`，无需自行创建 `index.html`。
入口由 `_pages/about.md` 中的 `permalink: /` 生成。

## 日常更新

| 位置 | 用途 |
| --- | --- |
| `_config.yml` | 姓名、学校、邮箱、GitHub 和学术主页链接 |
| `_pages/about.md` | 介绍、论文、项目、教育和获奖 |
| `_data/navigation.yml` | 导航菜单与页面锚点 |
| `images/avatar.jpg` | 头像，已使用本人提供的照片 |

正文参照学长主页的组织和表达方式，根据本地简历整理为英文；SpRDA 的题目、作者和 DOI 已与论文首页核对。
2026 年国家奖学金已按本人最新要求加入；研究兴趣中按本人要求概述 VLA 与 WAM 两个在投方向，并分别标注 ICLR 2027 和 AAAI 2027 under review；未上传在投论文全文。
未添加未经确认的 Google Scholar、ORCID 或论文代码链接。
Google Scholar 自动任务已改为手动触发，待填写学术主页后再配置。

本机尚未安装 Ruby/Jekyll；已检查导航、文件引用和模板示例内容，实际 Jekyll 构建需在 GitHub Pages 上验证。

## Attribution

Based on AcadHomepage by RayeRen, with upstream acknowledgments to
[Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) and
[Academic Pages](https://github.com/academicpages/academicpages.github.io).
The original MIT license is preserved in `LICENSE`.

## 本地查看

双击源码文件夹旁的 `本地预览.html`，用浏览器打开。该文件使用当前 Markdown 正文和原模板样式生成，便于离线审阅；最终页面仍由 GitHub Pages 的 Jekyll 构建生成。

最新更新：完整论文列表包含 SpRDA 和 PipeGS（均为 DAC 2026）；精选区仅展示本人一作 SpRDA，配有 `images/sprda.png`（原图为本人提供的 `SpRDA_arch.png` 架构图）。教育栏添加 `images/sjtu.png` 校徽。介绍中链接贺光辉、张宸和吴子涵老师主页，并使用 “I also work closely with ...” 表达合作关系。Skills 栏已删除。
