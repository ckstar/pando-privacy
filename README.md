# Pando PDF 公开政策站（GitHub Pages）

本目录是可直接托管的**纯静态站点**（无外部依赖、无构建步骤），用于：

- Microsoft Store 的 **Privacy policy URL**（强制）；
- 公开的 EULA（可选，商店可填 License terms）；
- 开源许可与 Qt LGPLv3 源码要约 / 重链接材料（可选，但建议有）；
- 应用内「关于」页可引用的在线版本。

## 发布步骤（一次性）

1. 在 GitHub 新建一个**公开仓库**，例如 `pando-privacy`（**只放本目录内容，不要放源码**）。
2. 把 `site/` 下的**全部内容**复制到该仓库根目录（`.nojekyll` 也要）。
3. 提交并推送：
   ```bash
   git add -A && git commit -m "Pando policy site" && git push
   ```
4. 仓库 **Settings → Pages → Build and deployment**
   - Source：`Deploy from a branch`
   - Branch：`main` / `(root)`
5. 等 1–2 分钟，得到 `https://<账号>.github.io/<仓库>/`。
6. 打开 `https://<账号>.github.io/<仓库>/privacy-zh.html`，用无痕窗口确认：
   HTTPS、无需登录、内容完整。
7. 把这个 URL 填进 Partner Center → **Properties → Privacy policy URL**。

## 生成时已自动填入（无需手工改）

| 项 | 值 |
| --- | --- |
| 应用名 / App Name | `Pando PDF` |
| 商店标识 | `9N63BGXHDXC5`（Store ID） |
| 隐私政策 URL（zh） | `https://ckstar.github.io/pando-privacy/privacy-zh.html` |
| 隐私政策 URL（en） | `https://ckstar.github.io/pando-privacy/privacy-en.html` |
| 通信地址 / Mailing address | 以邮箱联系（个人开发者） |

> 以上值写在 `tools/site_build/build_site.py` 顶部；换仓库/域名时改那里再重跑生成器。
> 隐私页生成后**不应再有高亮占位符**；`eula.html` 仍保留草案 banner 与法务占位符
> （`<开发者真实姓名>` 等，法务定稿后处理）。

> 商店 Properties 建议填 `privacy-zh.html` 的完整 URL（面向中文用户）或
> `privacy-en.html`（面向英文市场）。

## 内容来源与更新

页面由脚本从合规文档生成（单一事实源）：

- `doc/compliance/dist/privacy-policy-zh.md`
- `doc/compliance/dist/privacy-policy-en.md`
- `doc/compliance/dist/EULA-draft.md`

修改上述文档后，在仓库根目录运行：

```bash
python tools/site_build/build_site.py
```

重新生成 `site/`，再同步到公开仓库即可。

## 注意

- 不要在本仓库放源码、日志、证书或未公开材料；它必须是**可公开**的内容。
- `eula.html` 当前由 **EULA 草案 v0.2** 生成，必须经法务复核后再对外；若商店使用微软
  标准条款（SALT），可不提供自定义 EULA 链接。
- 页面无 Cookie、无统计脚本、无外部字体/CDN。
