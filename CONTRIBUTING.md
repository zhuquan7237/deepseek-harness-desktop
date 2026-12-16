# 参与贡献

感谢你关注 DeepSeek Harness Desktop。先说清这个仓库的定位，免得把改动提错地方。

## 这个仓库是什么

本仓库（`zhuquan7237/deepseek-harness-desktop`）只放项目说明（`README.md`）和产品落地页（`index.html`）。
桌面端源码、安装包和 bug 反馈都在源仓库
[zhuquan7237/zhuquan7237.github.io](https://github.com/zhuquan7237/zhuquan7237.github.io)，
所以本仓库关闭了空白 issue，点「New issue」会引导你去源仓库。

另外，这个项目只是 Electron 桌面壳：引擎是启动时从 npm 安装的官方
[`@deepseek-ai/dsh`](https://github.com/deepseek-ai/deepseek-harness)，不整仓拷贝官方源码。
提 bug 前先分清问题出在哪一层：

- 安装包、窗口、菜单、皮肤、更新检查等问题 → 源仓库 issue；
- 官方 Harness 本身的工具、插件、Plan/Agent 行为 → 先在官方仓库确认是否已知问题。

反馈时请写明系统（Windows / Linux / macOS 及架构）、桌面端版本、安装包类型
（exe / tar.gz / deb / dmg 等）和复现步骤。不要贴 API Key，也不要上传带密钥的日志或截图。

## 改 README 或落地页

`index.html` 引用的 `./assets/`、`./site.css`、`./site.js`、`compare.html` 等文件不在本仓库，
单独打开只能检查文案和结构，完整样式请对照线上站点 <https://dsh.zhuquan.xyz> 核对。

### 发新版时的版本同步清单

README 和落地页的版本号必须一起改，不要只改一处：

1. `README.md`：「当前版本」一行、顶部下载链接、各平台下载表、预览图 alt 文案。
2. `index.html`：`<title>`、`og:title`、hero 处的版本号、全部下载 `href`、页脚的页面版本，
   以及 `site.css` / `site.js` 的 `?v=` 缓存参数。
3. 改下载链接前，逐个确认新版安装包在 <https://dsh.zhuquan.xyz/dl/> 下确实存在再写进链接；
   不要假设上一版有的包型（例如 rpm、AppImage）新版一定还有。
4. 历史版本说明（如 0.1.x 的升级注意事项）是记录，不要跟着当前版本号一起替换。

### 皮肤署名不要删

默认皮肤「深海女仆工坊」是衍生创作，以 CC BY-NC-SA 4.0 发布、禁止商用，
README 里完整的署名链（一创、二创、三创）必须保留，改版时不要顺手删掉。

## 提交

- 一个提交只做一件事，提交信息用英文祈使句，正文简述原因。
- 改动请贴合仓库现状，不要写入不存在的功能或未经确认的下载链接。
