# 谷世广 · 学术简历

贵州财经大学经济学院，政治经济学博士研究生。研究方向包括制造业企业竞争、供应链韧性与农村金融。

[浏览学术主页](https://guhuozai001.github.io/academic-cv/) · [ORCID](https://orcid.org/0009-0007-1041-2032) · [发布记录](https://github.com/guhuozai001/academic-cv/actions/workflows/pages.yml)

## 文件说明

| 文件 | 用途 |
| --- | --- |
| [index.qmd](index.qmd) | 个人简介、论文、经历、项目和荣誉。更新履历主要编辑这一份文件 |
| [cv.css](cv.css) | 桌面、手机与 A4 打印样式 |
| [portrait.svg](portrait.svg) | 主页个人照片，替换时可直接换用本地 PNG 或 JPG 并同步修改引用 |
| [.github/workflows/pages.yml](.github/workflows/pages.yml) | 在 GitHub 上用 Quarto 渲染并将单页 HTML 发布到 Pages |
| [.gitignore](.gitignore) | 忽略本地生成文件、编辑器配置与常见研究资料 |

## 更新简历

首次在电脑上选好项目存放目录，运行以下命令。已经克隆过的仓库不用再克隆。

```shell
git clone https://github.com/guhuozai001/academic-cv.git
cd academic-cv
```

每次编辑前，在项目目录检查当前分支与工作区。有未提交的改动时先处理这些改动。

```shell
git status
git switch main
git pull --ff-only
git switch -c update/publications
```

新建分支时为本次更新起一个未用过的名字。复制相应条目，保留条目之间的空行和两端的三个冒号。筛选数量由页面自动统计。

- 论文条目用 `.paper`，第一作者加 `.first`，通讯作者加 `.corresponding`，保留期刊正式署名。
- 项目条目用 `.project`，主持项目另加 `.lead`。只列本人角色、项目名称、类别和已确认的编号等信息。
- 在本机安装 [Quarto](https://quarto.org/docs/get-started/) 后可运行 `quarto preview index.qmd`。查看页面和打印预览，按 Ctrl+C 结束。运行 `quarto render index.qmd` 可生成单文件网页。

核对改动后，只暂存本次需要公开的文件。以下示例适用于只改了简历正文的情况。

```shell
git diff
git add index.qmd
git diff --cached
git commit -m "更新学术论文"
git push -u origin HEAD
```

在 GitHub 的 **Pull requests** 中新建合并请求，选择合入 `main`。在 **Files changed** 查看差异，确认后合并。回到电脑同步结果。

```shell
git switch main
git pull --ff-only
```

## 发布与检查

- 修改正文、样式、照片或发布工作流并合入 `main` 后，GitHub Actions 会自动生成主页。只修改此说明文件不会重新部署。
- 在 **Actions → Quarto CV** 中查看构建和部署结果。也可以用 **Run workflow** 手动重发。发布源为 **Settings → Pages → GitHub Actions**。
- 需要撤销已经合并的普通修改时，可在原合并请求中使用 **Revert** 并检查反向修改，保留完整历史。

## 公开范围

本仓库及其提交历史公开。网页发布步骤只上传渲染后的单页，源文件、历史版本和分支仍可被访问。不要提交私人联系方式、证件原件、未公开论文、数据、访问密钥或无权公开的材料。忽略规则和发布检查不能代替提交前核对。

个人照片仅用于本页身份展示。论文版权以各出版方及作者的授权为准。
