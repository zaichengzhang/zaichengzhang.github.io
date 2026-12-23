# Flow at Soft Interfaces

Zaicheng Zhang’s English-only research homepage at Beihang University, built with HTML and CSS. No JavaScript, dependencies, external fonts, language switch, or interactive menus.

网站地址：[zaichengzhang.github.io](https://zaichengzhang.github.io/)。发布仓库：[zaichengzhang/zaichengzhang.github.io](https://github.com/zaichengzhang/zaichengzhang.github.io)，使用 `main` 分支根目录。

## 页面内容

页面仅保留研究简介、Research、Preprints 和 Publications。邮箱、Google Scholar 链接及单位信息位于个人介绍下方，顶部 Contact 导航直接定位到这里。沿用暖白、墨蓝和少量陶土色，首页保留一张科研示意图，Research 的四个方向各配一张原创 SVG 概念图，并列出该方向的所有相关文章链接；手机导航直接显示，不需要展开菜单。

```text
academic-homepage/
├── index.html               # 全部英文内容
├── assets/
│   ├── css/style.css        # 页面样式和移动端布局
│   └── images/
│       ├── favicon.svg
│       ├── soft-interface-v4.png # 上下流线不对称、较柔和的科研概念图
│       ├── research-*.svg     # 四个研究方向的配图及保留的历史图稿
│       └── IMAGE_NOTES.md     # 图像生成说明和完整提示词
├── CONTENT_SOURCES.md       # 论文与个人资料的核对来源
├── .nojekyll
├── .gitignore
└── README.md
```

## 修改内容

姓名、单位、邮箱和 Google Scholar 链接已填写。主页现收录已核实的 24 篇独立文章：22 篇正式文章（含一篇法文综述性文章）和 2 篇预印本。预印本单列在 Preprints，按首次公开日期倒序；正式文章列在 Publications，按最终期刊出版年份分组倒序，同年按已知出版日期排序。两部分独立倒序编号，标题链接到 DOI 或 arXiv。已合并同一工作的预印本与期刊版本。2026 年 12 月 21 日已读取 Google Scholar 公开列表，部分近期论文仍需结合期刊官网核实；当前文章清单的覆盖范围、来源和核对限制见 `CONTENT_SOURCES.md`。

全部内容都在 `index.html` 中，可直接编辑，无需维护翻译或运行脚本。更新姓名或研究范围时，也请同步修改文件开头的标题和网页描述。

### 更新论文

每个 `section class="publication-year"` 是一个年份分组，其中 `ol class="publication-list"` 的每个 `li` 对应一篇文章，依次包含标题链接、作者和期刊信息。可复制一个已有条目，再替换为经核对的真实记录。作者顺序保持原文顺序，自己的姓名以 `<strong>Zaicheng Zhang</strong>` 显示为墨蓝色粗体。两部分分别从最新文章倒数编号，编号互不混用；新增或移动文章后，更新相应年份列表的 `start` 值。预印本只出现在 Preprints，期刊信息行明确标为 `Preprint`。每次更新都逐篇检查 Preprints 中的全部文章，不能只检查本月新加入的条目。核实正式期刊版本后，将文章移入 Publications，替换标题、作者、日期、期刊、卷页或文章号和 DOI，移除原预印本条目，并调整年份和编号；已上线的正式 Early Access / Online First 文章可按正式发表处理，尚无卷页时仅显示已确认信息。仅被接收、投稿状态变化或 arXiv 版本更新，不等于正式发表。访问受阻或匹配不明确时保留预印本并记录待核查原因；Preprints 为空时可隐藏该区域和导航链接。

2026-11-01 历史更新：两篇预印本已核实被 Physical Review Letters 和 Physical Review E 接收，页面在原条目中补充了接收日期及期刊官网链接。尚未核实正式 Version of Record，因此继续保留在 Preprints，按首次 arXiv 日期排序；篇数仍为 20 篇正式文章、3 篇预印本。

2026-11-03 更新：粒子列切换前沿论文已于 11 月 2 日正式发表于 Physical Review E 114, 055403，现已移入 Publications，删除原独立预印本条目并重新编号。当前为 21 篇正式文章、2 篇预印本；PRL 电黏升力论文继续标为已接收的预印本。

2026-12-10 更新：电黏性升力论文已正式发表于 Physical Review Letters 137, 244001，移入 Publications 并标注 Editors’ Suggestion 和 Featured in Physics。凝胶折痕论文继续列在 Preprints。当前为 22 篇正式文章、1 篇预印本。

### 首页图片

当前图片为 `assets/images/soft-interface-v4.png`，已用内置图像生成工具重新修整为较细、平滑、两端渐隐的流线，去掉箭头，保留上下不对称形态，以及柔和的灰青、墨蓝和铜色。它是大体表达近界面流动约束的概念图，不是实验图像、数值流场或定量变形解。生成说明与完整修改提示词见 `assets/images/IMAGE_NOTES.md`。

### Research 配图

原有四张 SVG 图分别说明软润滑、非接触流变、受限布朗运动和凝胶溶胀，已于 2026-10-15 对照代表性论文原图重绘。采用 640 × 380 画布、统一的低饱和蓝绿/铜色和立体剖面，桌面两列、手机单列，无额外交互或脚本。前两张图用局部放大明确流体间隙，并分别表示基底横向驱动和悬臂基座激励；液滴图保留流体材质与壁面间隙；凝胶图对照不同溶剂条件下的短暂折痕与平整表面。它们是原创概念示意，不是论文原图或定量数据。每个方向附有相关文章链接，预印本明确标注 Preprint。修改物理示意时请同时核对 `assets/images/IMAGE_NOTES.md` 中的当前科学约束与来源。

### Research 方向与文章链接（2026-12-14）

Soft lubrication 与 Contactless rheology 已合并为 **Elastohydrodynamic interactions**，涵盖软润滑、界面变形和非接触流变；新增 **Electric double layers**，另外保留 **Confined dynamics** 和 **Gel swelling & instabilities**。当前各方向分别链接 14、2、3、3 篇文章；2024 年 PNAS 软胶体布朗运动论文同时归入前后两个相关方向。Research 的链接只显示“期刊缩写 · 年份”，直接打开 DOI 或 arXiv；屏幕阅读器标签保留文章名以区分链接。完整题目、作者和期刊信息仍在下方完整文献列表中。

电脑端每个方向使用图文介绍与紧凑论文链接并列的版式，手机端自然上下排列。双电层配图为新增原创 `research-double-layers.svg`。原非接触流变图仍保留在 assets 中，避免删除历史图稿。科学依据、分组范围和图示限制见 `CONTENT_SOURCES.md` 与 `assets/images/IMAGE_NOTES.md`。

Research 在桌面端保持两列，首排的论文链接对齐。Elastohydrodynamic interactions 默认展示最新两篇，其余文章按时间倒序放入同一方向的 `details.earlier-papers` 中。维护时同步核对 `summary` 的 “12 more” 数量与折叠列表实际篇数。

后续增补论文或预印本转正式发表时，请同时维护相应 `.research-topic` 中的 `.research-papers` 链接：从完整文献列表使用相同 DOI/arXiv 链接和年份，按时间倒序，保留所有直接相关的文章，允许同一工作跨课题列出。Research 仅列期刊缩写与年份，不展开文章题目；预印本仍标注 Preprint。同一期刊同一年有多篇时保留多个独立链接。两篇早期细胞图像分割论文及视觉纳米压痕方法论文保留在完整列表中，不按仅材料或方法相似而强行归类。

## 本地预览

双击 `index.html`，直接用浏览器打开即可。如果已打开旧版，请刷新页面。所有页面内容均为英文，本说明保留中文以便维护。

## GitHub Pages 部署

以下步骤根据 GitHub 官方文档核对于 **2026-09-14**。不需要 Jekyll、Node.js 或包管理器。

### 方法 A：通过 GitHub 网页上传

1. 登录 GitHub，新建仓库，名称为 **`username.github.io`**，其中 `username` 换成你的 GitHub 用户名；用户名含大写字母时仓库名使用小写。使用 GitHub Free 时选择 **Public**。
2. 打开仓库，通过 **Add file → Upload files** 上传解压后 `academic-homepage` **文件夹内的内容**。`index.html` 必须直接位于仓库根目录，不要多套一层文件夹，也不要只上传 ZIP。
3. 确认 `.nojekyll` 一并上传。它是空的隐藏文件；macOS Finder 可用 `Command + Shift + .` 显示隐藏文件。如果网页上传没有带上它，可在 GitHub 中通过 **Add file → Create new file** 新建名为 `.nojekyll` 的空文件并提交。`.gitignore` 可同样上传。
4. 进入 **Settings → Pages → Build and deployment**：Source 选择 **Deploy from a branch**；Branch 选择 **main**；目录选择 **/ (root)**；点击 **Save**。
5. 等待 GitHub 完成部署，在 Pages 设置中打开显示的网站地址：`https://username.github.io/`。首次发布和后续更新可能需要约 10 分钟。
6. 以后修改文件并提交至 `main`，网站会自动更新。可在仓库 **Actions** 中查看部署状态。

如将文件放入其他名称的项目仓库，页面也兼容 `https://username.github.io/repository/` 形式的子路径，因为资源使用相对路径。

更新旧版时覆盖本项目中的同名文件，并保留当前页面引用的四个 `research-*.svg` 配图。清理旧文件前先确认页面不再引用；不要删除自行添加的论文、照片或其他资料。

官方参考：[创建 GitHub Pages 站点](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)、[配置发布来源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。
