<p align="center">
  <img src="https://raw.githubusercontent.com/Nota-MD/Nota/main/src-tauri/icons/nota.svg" width="82" alt="Nota">
</p>

<h1 align="center">Nota Themes</h1>

<p align="center">Nota 官方界面主题与文档主题仓库。</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="https://github.com/Nota-MD/Nota/releases">Nota 版本下载</a> ·
  <a href="https://nota-md.github.io/docs/">在线文档</a>
</p>

![Nota 界面主题合集](docs/images/interface-themes-light.png)

Nota 把外观分成两套独立主题：

- **界面主题**改变菜单、侧栏、按钮、图标和界面字体
- **文档主题**改变正文页面、标题、代码块和正文排版

## 界面主题

| 主题 | 目录 | CSS id |
|---|---|---|
| Adwaita | [`ui/adwaita`](ui/adwaita/) | `adwaita` |
| GitHub | [`ui/ghub`](ui/ghub/) | `ghub` |
| Breeze / Plasma | [`ui/plasma`](ui/plasma/) | `plasma` |
| macOS | [`ui/macos`](ui/macos/) | `macos` |
| Windows 11 | [`ui/windows`](ui/windows/) | `windows` |
| Windows 10 | [`ui/windows10`](ui/windows10/) | `windows10` |
| Yaru | [`ui/yaru`](ui/yaru/) | `yaru` |
| Carbon-inspired | [`ui/carbon`](ui/carbon/) | `carbon` |
| CDE-inspired | [`ui/cde`](ui/cde/) | `cde` |
| CDE Solaris | [`ui/cde-solaris`](ui/cde-solaris/) | `cde-solaris` |

CDE 界面主题有意只提供一套经典配色。Nota 的全局明暗设置仍可传入，但浅色和
深色会命中完全相同的一组 CDE 颜色。
CDE Solaris 是与经典 CDE 并列的独立主题，采用 Solaris 10 Crimson 调色板：
窗口主体为 `#AEB2C3`，窗框为 `#B24D7A`。

Adwaita、Yaru、Breeze、GitHub、Windows 11、Windows 10、macOS 和 Carbon 在存在准确语义对应时，
会使用各自上游设计体系的界面图标。图标保存在各主题的
`assets/icons-theme/` 目录中，并保留对应的上游许可证。

展示截图与官网预览会把界面主题和合适的文档主题配对：Adwaita/Yaru 使用
Adwaita，GitHub 使用 GitHub，Carbon 使用 IBM Documentation，CDE 使用 CDE，
其余界面主题使用极简文档主题。主程序仍保持两条主题轴独立。

![浅色界面主题合集](docs/images/interface-themes-light.png)

![深色界面主题合集](docs/images/interface-themes-dark.png)

### 安装界面主题

1. 打开 Nota 的 **设置 → 外观 → 风格文件夹…**
2. 将自包含主题目录（`<id>/theme.css` 与相关资源）复制进去
3. 目录名就是主题 id
4. 在“界面风格”中选择主题

## 文档主题

| 主题 | 文件 |
|---|---|
| Adwaita（自适应） | [`document/adwaita/theme.css`](document/adwaita/theme.css) |
| Adwaita 亮色 | [`document/adwaita-light/theme.css`](document/adwaita-light/theme.css) |
| Adwaita 深色 | [`document/adwaita-dark/theme.css`](document/adwaita-dark/theme.css) |
| 极简（自适应） | [`document/minimal/theme.css`](document/minimal/theme.css) |
| 极简亮色 | [`document/minimal-light/theme.css`](document/minimal-light/theme.css) |
| 极简深色 | [`document/minimal-dark/theme.css`](document/minimal-dark/theme.css) |
| LaTeX（自适应） | [`document/latex/theme.css`](document/latex/theme.css) |
| LaTeX 亮色 | [`document/latex-light/theme.css`](document/latex-light/theme.css) |
| LaTeX 深色 | [`document/latex-dark/theme.css`](document/latex-dark/theme.css) |
| CDE（自适应） | [`document/cde/theme.css`](document/cde/theme.css) |
| CDE 亮色 | [`document/cde-light/theme.css`](document/cde-light/theme.css) |
| CDE 深色 | [`document/cde-dark/theme.css`](document/cde-dark/theme.css) |
| CDE Solaris（自适应） | [`document/cde-solaris/theme.css`](document/cde-solaris/theme.css) |
| CDE Solaris 亮色 | [`document/cde-solaris-light/theme.css`](document/cde-solaris-light/theme.css) |
| CDE Solaris 深色 | [`document/cde-solaris-dark/theme.css`](document/cde-solaris-dark/theme.css) |
| Vellum（自适应） | [`document/vellum/theme.css`](document/vellum/theme.css) |
| Vellum 亮色 | [`document/vellum-light/theme.css`](document/vellum-light/theme.css) |
| Vellum 深色 | [`document/vellum-dark/theme.css`](document/vellum-dark/theme.css) |
| GitHub（自适应） | [`document/github/theme.css`](document/github/theme.css) |
| GitHub 亮色 | [`document/github-light/theme.css`](document/github-light/theme.css) |
| GitHub 深色 | [`document/github-dark/theme.css`](document/github-dark/theme.css) |
| IBM Documentation（自适应） | [`document/ibm-documentation/theme.css`](document/ibm-documentation/theme.css) |
| IBM Documentation 亮色 | [`document/ibm-documentation-light/theme.css`](document/ibm-documentation-light/theme.css) |
| IBM Documentation 深色 | [`document/ibm-documentation-dark/theme.css`](document/ibm-documentation-dark/theme.css) |

![文档主题合集](docs/images/document-themes.png)

### 安装文档主题

1. 打开 Nota 的 **设置 → 文档主题 → 打开…**
2. 将自包含主题目录（`<id>/theme.css` 与资源）放入主题目录
3. 从“主题”菜单选择

包结构规则见 [`docs/PACKAGE-SPEC.md`](docs/PACKAGE-SPEC.md)。
当前系统主题所依据的 Figma 测量与授权边界见
[`docs/FIGMA-ANALYSIS.md`](docs/FIGMA-ANALYSIS.md)。

## 下载与更新

主题包从 [Releases](https://github.com/Nota-MD/Nota-themes/releases) 下载。

版本、兼容范围和下载地址同时发布在 [`latest.json`](latest.json)，使用方可忽略其中不认识的字段。

GitHub Release 使用 `release-20270101` 这样的滚动日期标签，主题包自身仍保留语义
版本。详见 [`docs/RELEASES.md`](docs/RELEASES.md)：`latest.json` 中未变化的包可以
继续指向旧 Release。

## 贡献

主题必须只使用 CSS 和声明的资源，不需要主程序加入主题专用分支；随附字体、图像和图标许可证；
保持键盘焦点可见、文字对比度可读，并在浅色与深色界面下完成实测；如果主题
有意只有单一配色，则在说明中明确写出。

主题编写教程见 [Nota 文档](https://nota-md.github.io/docs/#/developer/themes/README)。

## 许可证

主题源码使用 BSD-2-Clause，除非主题目录内另有说明。第三方字体与图标继续使用各自许可证，
详见 [`THIRD-PARTY.md`](THIRD-PARTY.md)。

## 随主题分发的字体

- Yaru：Ubuntu 与 Ubuntu Mono（Ubuntu Font Licence 1.0）
- Adwaita：Adwaita Sans 与 Adwaita Mono（SIL Open Font License 1.1）
- LaTeX / LaTeX 深色：New Computer Modern Serif/Sans/Mono（GUST Font License），
  并保留上游 LaTeX 主题的 Apache-2.0 说明
- Vellum：Special Elite（Apache-2.0）与汇文明朝体 GBK（作者声明允许个人及
  企业免费商用）
- IBM Documentation：IBM Plex Sans SC 与 IBM Plex Mono（SIL Open Font License 1.1）

每套主题把字体和许可正文放在自己的 `assets/fonts/` 中。这些鸣谢只属于主题包，
不会同步进 Nota 的“关于 → 鸣谢”窗口。
