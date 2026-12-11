# 抖音审阅下载器

抖音作品（视频 / 图集 / 实况）审阅下载器：左侧嵌真实抖音网页（WebView2，登录态在你本机），右侧是下载面板，解析、选画质、批量下载、打包。

## 目录

| 路径 | 是什么 |
|---|---|
| `douyin-dl/` | 源码（.NET Framework 4.8 + WinForms + WebView2，用框架自带 `csc.exe` 直接编译）。说明见 [douyin-dl/README.md](douyin-dl/README.md) |
| `release/run/` | 可运行发布件，双击 `DouyinReviewDL.exe` |
| `release/抖音审阅下载器-便携版.zip` | `release/run/` 的压缩包，解压即用 |

## 构建与自检

```powershell
cd douyin-dl
powershell -ExecutionPolicy Bypass -File scripts\smoke.ps1     # 编译 + 面板/RPC/布局回归，全绿 exit 0
```

产物部署到 `release/run/`。真机联网链路用 `DouyinReviewDL.exe --paneldrive=<作品链接>` 验，细节见 [docs/measurements.md](douyin-dl/docs/measurements.md) §五。