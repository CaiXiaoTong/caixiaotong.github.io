# 财小通官网

财小通官网独立仓库，GitHub Pages 根地址为 https://caixiaotong.github.io/ 。首页和下载页共用主题、动效与当前应用截图。

## 本地预览

在本仓库根目录运行（主项目检出在 `../CaiXiaoTong`）：

```powershell
python -m pip install -r requirements.txt
python tools/build_pages.py --project ../CaiXiaoTong
python tools/preview_server.py --directory _site
```

打开 `http://127.0.0.1:4173/`。构建自动读取主项目 GitHub Releases，在 `_site/releases.json` 生成版本数据，源码不维护版本快照。完整构建过一次后，可用 `--offline` 复用上次生成的数据进行本地样式预览。发布目录 `_site/` 不提交。

## 自动部署

`.github/workflows/deploy.yml` 在 `main` 的网站改动、手动运行、定时刷新以及主项目触发的 `repository_dispatch`（`refresh-website`）后部署。构建时会检出 `CaiXiaoTong/CaiXiaoTong` 的 `main` 到 `app/`，从该检出读取文档、更新配置、历史标签与 Releases。生产部署使用 `main`，PR 仅构建校验。

仓库 Settings → Pages 的 Build and deployment Source 使用 **GitHub Actions**。工作流只在部署任务申请 `pages: write` 与 `id-token: write`，不需要额外部署密钥。可手动运行 **Deploy website**。只改网站不会触发 APK 构建。

## 复用主项目

- 生活服务、使用统计等页面直接读取主项目 `CaiXiaoTong/CaiXiaoTong` 的 `docs/`，不复制一套 Markdown。相关说明、开发文档与许可证之间的链接会转为站内链接。
- `LICENSE`、`NOTICE` 与 `app/libs/README.md` 生成站内许可页面。
- 下载来源读取 `updates/sources.json`；更新公钥读取 `updates/public-key.txt`。分别验证 `updates/stable/`、`updates/ios/stable/` 的签名和有效期，核对对应 GitHub 资产及源码标识。`releases.json` 保留 GitHub 全局 `latest`，增加 `latestByPlatform.android` 和 `latestByPlatform.ios`。优先取对应签名版本，否则选有该平台安装包的最高正式版，无包为 `null`。
- 下载页默认按设备选择平台：iPhone、iPad、iPod 和以 Mac 身份访问的触屏 iPad 使用 iOS，其余默认 Android。`?platform=ios` 或 `?platform=android` 可指定平台，缺少该端正式版时显示另一端。切换同时更新版本、安装包、测速、详情、更新说明及历史搜索分页。GitHub 专用单端发布提示不进入更新说明。
- Action 自动生成版本、发布时间、原始更新说明、APK 与未签名 IPA 的地址和大小；APK 的 SHA-256 来自发布元数据，IPA 在 GitHub 提供摘要时一并展示。各版本的系统要求和包名读取对应 Release 标签，不是把当前配置填到历史版本中。缺少必须的包信息会令构建失败，保留上次成功部署。
- 更新说明在下载页内展示；其中引用到已生成的项目文档时也使用站内入口。GitHub 图标与问题反馈保留原入口。
- 下载按钮在用户浏览器中并行检测当前配置的全部下载来源，请求安装包前 16 KiB 并检查响应、可读的长度字段和 ZIP 文件头，首个通过检查的来源立即用于下载，并取消其余检测，不等待慢源超时。跨域拦截、超时或返回错误页面的来源仅在本轮排除，不维护固定可用名单；成功结果在当前页面复用两分钟。最新版本加载后预先检测，历史版本点击下载时检测，不显示下载源状态文案。检测不触发页面跳转；全部失败时打开安装包详情供用户手动选择。样本检测不等同于完整安装包的 SHA-256 校验，也不保证后续完整下载速度或可用性。

构建后检查所有静态页面的本地链接及章节锚点。使用统计文档是说明页面，官网本身没有加入统计 SDK。

## 文件范围

`assets/screens/` 仅包含当前应用的 48 张 WebP，`assets/fonts/` 包含本地字库及许可证，`vendor/` 包含更新说明的 Markdown 解析器、清理器与许可证。不包含 Android 截图工具、原始 PNG、临时构建、旧版脚本或设计审查输出。
