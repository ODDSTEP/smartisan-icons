# Smartisan 风格图标库镜像

本仓库同步自公开项目 [RANH-F/Smartisan-original-launcher](https://github.com/RANH-F/Smartisan-original-launcher) 的 `icons/` 目录，以及其公开下载镜像 [Smartisan-original-launcher-download](https://gitee.com/RANH-F/Smartisan-original-launcher-download)。

## 按包名加载图标

```text
https://raw.githubusercontent.com/ODDSTEP/smartisan-icons/main/drawable/<packageName>.png
```

例如：

```text
https://raw.githubusercontent.com/ODDSTEP/smartisan-icons/main/drawable/com.tencent.mm.png
```

## 目录内容

| 文件 | 说明 |
| --- | --- |
| `drawable/*.png` | 按 Android 包名命名的图标 PNG（透明背景） |
| `catalog.json` | 应用身份、包名、别名、关键词、图标映射 |
| `index.json` | 完整文件清单（含 `_2`、`_3` 等候选图） |
| `search-index.json` | 全库搜索元数据 |
| `variants.json` | 单应用多候选图标映射 |
| `UPSTREAM_LICENSE_MulanPSL2.txt` | 上游 Gitee 下载镜像仓库的许可证原文 |
| `UPSTREAM_README.md` | 上游图标库原始说明 |
| `NOTICE.md` | 版权来源与授权边界说明 |

## 版权与授权

图标版权归原作者与 Smartisan 所有。上游主仓库未发布覆盖整个仓库的统一许可证，应用内投稿作品标示的授权协议为 CC BY 4.0 / CC BY-NC 4.0。本镜像仅供非商业个人桌面美化与技术研究使用，请阅读 [NOTICE.md](NOTICE.md) 了解完整权利边界与来源。
