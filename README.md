# KazumiRules（精简优化版）

基于上游 [Predidit/KazumiRules](https://github.com/Predidit/KazumiRules)（MIT License，署名保留，见 LICENSE）的自用精简优化版：只留无反爬验证码、响应快、片库覆盖全且实测可用的源，统一开 HLS 广告过滤（`adBlocker: true`）。

## 在 Kazumi 里添加

设置 → 规则仓库 → 添加仓库地址，填：

```
https://raw.githubusercontent.com/JHeyzo/KazumiRules/main/
```

`index.json` 就在仓库根目录，按**主源 → 精选无反爬番剧站 → 备用采集源**排序，添加后按需安装即可。

注意：HLS 广告过滤（`adBlocker`）需要 Kazumi 1.9.3 及以上（API Level 5+），部分新规则（`cyfz`、`zakoway`）为 API Level 10，请确保 Kazumi 客户端为较新版本。

## 优化与精简记录

### 2026-12-22 深度实测精简 + 提速优化（20 条 → 11 条）
- **MacCMS 搜索提速优化**：`ruyi`、`guangsu`、`mdzy` 升级到 `v1.1`，搜索参数由 `ac=videolist` 改为 `ac=list`（实测返回体积减少 55%～76%，`ruyi` 搜索耗时缩短约 35%，端到端搜+选集+m3u8 完全一致）。
- **同步上游更新**：`DM84` v1.5（`dm84.top` + 稳定选择器 + 自适应正序）、`giriGiriLove` v2.7（补官方播放器 `episodePage`），并并入沙盒实测表现优秀的 `cyfz`、`Fantuan`、`mifun`、`zakoway`。
- **清理 9 条不好用/失效/反爬慢源**：`mutefun`、`LMM`、`7sefun`、`moonci`、`xfdmnext`、`baimao`、`MXdm`、`akianime`、`lzizy`（以及此前删掉的 `ezdmw`）。
- **统一规范**：全部 11 条规则均 `adBlocker: true`、无反爬验证码、统一 2 空格缩进 JSON。

### 2026-11-08 首次优化
- 全量开启 `adBlocker: true`（`api >= 5`），删掉重复/失效规则，新增自用 MacCMS API 源（`ruyi`、`maoyan`、`guangsu`、`mdzy`）。

## 当前 11 条精选规则及核查结果

核查边界说明：2026-12-22 沙盒核查覆盖 4 部新番/热番搜索覆盖度、耗时、XPath/API 选集解析、播放页及直链 m3u8；**实际视频播放流畅度、中文字幕与无烧屏广告仍以手机日本节点实测为准**。

| 规则 | 定位 / 版本 | 核查结果 |
| --- | --- | --- |
| ruyi（如意资源） | **主源** · API v1.1 | 搜索已优化为 `ac=list`（快 35%）；4/4 全覆盖，两条线（选 `rym3u8` 直链，别选 `ruyi` 云播），m3u8 200 有效；此前已验 1080p 中字、画面干净无广告。 |
| maoyan（猫眼资源） | **主源（告警）** · API v1.0 | 此前已验 1080p 中字、画面干净（单 `mym3u8` 线）；**2026-12-22 多次复测全站返 HTTP 500（连同官网 `maoyanzy.vip`/`.com` 同崩）**，属站方服务器故障，暂保留待恢复。 |
| giriGiriLove | 番剧站 · API v2.7 | 4/4 全覆盖（均 270ms），已同步上游官方播放器 `episodePage`；搜索需用短词（源站特性）。 |
| cyfz（次元方舟） | 番剧站 · API v1.1 | 4/4 全覆盖（均 425ms），API 搜索+选集，主线 `cyfunB` 实测自建 OSS m3u8 返 200 有效 `#EXTM3U`；真机待验中字与流畅度。 |
| Fantuan | 番剧站 · XPath v3.0 | 4/4 全覆盖（均 431ms），手机/桌面 UA 均正常，播放页直出有效 HTTP 200 `#EXTM3U`；真机待验中字与流畅度。 |
| mifun | 番剧站 · XPath v1.1 | 4/4 全覆盖（均 274ms），手机/桌面 UA 均正常，5 条线路完整，播放页 200 含 `player_aaaa` 与 m3u8；真机待验中字与流畅度。 |
| DM84 | 番剧站 · XPath v1.5 | 4/4 全覆盖（均 487ms），已迁 `dm84.top` + 自适应正序选集，播放页 200 含标准播放器 iframe；备用网址记录：`dm84.vip` / 发布页 `dm84.pro`。 |
| AGE | 番剧站 · XPath v1.6 | 4/4 全覆盖（均 400ms），老牌大站 7 条线路，播放页 iframe 200 且含 m3u8。 |
| zakoway（扎口动漫） | 番剧站 · API v1.2 | Bangumi 搜索/选集 + `zakoway.com` 播放页均 200（约 200ms）；真机待验资源覆盖与中字。 |
| guangsu（光速资源） | **备用** · API v1.1 | 搜索已优化为 `ac=list`；4/4 全覆盖（均 277ms），选 `gsm3u8` 直链线（别选 `gsyun`）。画面烧有赌博广告，仅作备用。 |
| mdzy（魔都新域） | **备用** · API v1.1 | 搜索已优化为 `ac=list`；单 `modum3u8` 线，m3u8 200 有效，此前已验 1080p 中字，片头烧有赌博广告，仅作备用（搜完整番名如“葬送的芙莉莲”命中更全）。 |

## 删掉或未引入的规则及原因

| 规则 | 原因 |
| --- | --- |
| mutefun | 强制反爬验证码，无验证直接 403，解析极慢。 |
| LMM | 旧域 `lmm85.com` API 已 404；上游新版迁 `lmm21.com` 后改强制智能验证，体验慢。 |
| 7sefun | 4 番搜索最慢（1002ms），手机 Android UA 直接跳 `/app/android.php` 下载页，选集含空线路，2 号线采集已死 `lmm85.com`，站方自述需挂梯。 |
| moonci | 播放页套壳指向 `next.xifanacg.com` 且实测多条播放页 404。 |
| xfdmnext | 上游已于 2026-12-05 禁用，社区反馈无法切线路且频繁加载超时。 |
| baimao | 上游已于 2026-12-02 禁用；换皮跳 `bmddm.com`，播放页无常规流/iframe，搜索首位常排无选集占位页。 |
| MXdm | 上游已于 2026-12-02 禁用；换域跳 `880nnn.com`，实测 m3u8 直连返 403。 |
| akianime | 上游已于 2026-12-02 禁用；实测播放页触发权限/登录提示且依赖私有加密解析。 |
| lzizy | 实测 4 部番 8 个条目、5 个 CDN 域名 `lzm3u8` 均返 404，首页 Cloudflare 1010 拦截；同类采集站已有更优选项。 |
| ezdmw | 两个时段复测均 >8s 超时，上游已于 2026-12-02 禁用。 |
| dalvdm / xzh | 多次核查均被 Cloudflare 403 拦截，无法核实可用。 |
| aafun / xfdmneo | 重复或损坏规则。 |
| TvTFun / sorani / mgnacg / modu / wujin | 此前实测域名解析失败、无播放地址、资源不全或卡顿播不动。 |

## 来源与许可

- 上游规则：Predidit/KazumiRules，MIT License。
- 本仓库只做精简、同步、修复与优化，规则本身的版权 / 责任归原站和上游所有。
