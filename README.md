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

### 2026-12-26 全仓库源码审查与深度优化（共 11 条）
- **删除失效主源 `maoyan`（猫眼资源）**：2026-12-22 至 12-26 跨 4 天多次复测，接口与官网（`maoyanzy.vip`/`.com`）全站持续 HTTP 500，确认移除。
- **过滤云播废线，直出单直链 m3u8**：
  - `ruyi`（`v1.1` → `v1.2`）：接口改用 `/api.php/provide/vod/from/rym3u8/`，彻底去掉无法在 `useWebview: false` 下播放的 `ruyi` 云播线，6 部热番实测搜索覆盖 100% 不变，选集直接单线 `rym3u8`。
  - `guangsu`（`v1.1` → `v1.2`）：接口改用 `/api.php/provide/vod/from/gsm3u8/`，彻底去掉原先排第 1 位导致默认无法播放的 `gsyun` 云播线，6 部热番实测覆盖 100% 不变，直接单线 `gsm3u8`。
- **XPath 搜索升级 API 搜索**：
  - `mifun`（`v1.1` → `v1.2`）：`api` 升至 `"9"`，搜索由整页 HTML XPath 升级为 `index.php/ajax/suggest` JSON API + `sourceTemplate` 详情模板，实测搜索耗时由 ~478ms 降至 ~276ms（快 42%），4 部番端到端选集全命中。
- **加固脆弱绝对位置 XPath**：
  - `AGE`（`v1.6` → `v1.7`）：将脆弱的绝对位置路径（`//div[2]/div/section/...`）替换为稳定的语义 `class` 选择器（`cata_video_item`、`tab-pane` + `video_detail_episode`），4 部番搜索与详情选集断言与原选择器 100% 一致。
- **全仓库 JSON 源码标准化**：统一全部规则的键顺序与标准缺省字段（`usePost`、`useLegacyParser`、`referer`），并复核 `cyfz` 的 `/vodplay/@source-@episodeNumber-@roadNumber.html` 与站方路由 `{id}-{nid}-{sid}` 完全吻合。

### 2026-12-22 深度实测精简 + 提速优化 + 无广源普查（共 12 条）
- **无广新源普查（实测 150+ 源 + `ffmpeg` 抽帧肉眼核验）**：
  - **新增 `jiujiu`（久久动漫，API v1.0）**：API 搜索 + XPath 选集，走自建 Alist 网盘 MP4 直链；双番抽帧实锤——《葬送的芙莉莲》`3840x2160` 真 4K 清晰中字、《咒术回战第三季》`1920x1080` 真 1080p，片头与正片均零赌博/色情水印（偏国语/台配/粤语及 4K 特色片库）。
  - 同时顺手抽帧确认了已入库的 `Fantuan`（饭团动漫）画面零赌博水印。
  - **否决大批带硬烧/插播广告源**：红牛/金鹰（同源马甲，片头硬烧棋牌赌博水印）、淘片（片头及正片右下角硬烧同城约炮色情水印）、爱奇艺资源（正片顶部硬烧赌博跑马灯）、iKun（片头插开元棋牌贴片广告且连接不稳）、樱花资源（片头插异分辨率广告切片）、`yhdmat`/`anime1`/`hmgdm`（底层套壳上述赌博源）、`animoe`（m3u8 为私有二进制加密 `enc!...`）。
- **MacCMS 搜索提速优化**：`ruyi`、`guangsu`、`mdzy` 升级到 `v1.1`，搜索参数由 `ac=videolist` 改为 `ac=list`（实测返回体积减少 55%～76%，`ruyi` 搜索耗时缩短约 35%，端到端搜+选集+m3u8 完全一致）。
- **同步上游更新**：`DM84` v1.5（`dm84.top` + 稳定选择器 + 自适应正序）、`giriGiriLove` v2.7（补官方播放器 `episodePage`），并并入沙盒实测表现优秀的 `cyfz`、`Fantuan`、`mifun`、`zakoway`。
- **清理 9 条不好用/失效/反爬慢源**：`mutefun`、`LMM`、`7sefun`、`moonci`、`xfdmnext`、`baimao`、`MXdm`、`akianime`、`lzizy`（以及此前删掉的 `ezdmw`）。
- **统一规范**：全部规则均 `adBlocker: true`、无反爬验证码、统一 2 空格缩进 JSON。

### 2026-11-08 首次优化
- 全量开启 `adBlocker: true`（`api >= 5`），删掉重复/失效规则，新增自用 MacCMS API 源（`ruyi`、`maoyan`、`guangsu`、`mdzy`）。

## 当前 11 条精选规则及核查结果

核查边界说明：2026-12-26 沙盒（美国机房 IP）复核全部 11 条规则的 API/XPath 搜索、选集与直链响应；**实际视频播放流畅度、其余源的中文字幕与无烧屏广告仍以手机日本节点实测为准**。

| 规则 | 定位 / 版本 | 核查结果 |
| --- | --- | --- |
| ruyi（如意资源） | **主源** · API v1.2 | 搜索 `ac=list` + `/from/rym3u8/` 过滤单直链线；6 番全覆盖不漏番，m3u8 200 有效；此前已验 1080p 中字、画面干净无广告。 |
| giriGiriLove | 番剧站 · API v2.7 | 4/4 全覆盖（均 ~260ms），已同步上游官方播放器 `episodePage`；搜索需用短词（源站特性）。 |
| jiujiu（久久动漫） | 番剧站 · API+XPath v1.0 | API 搜索 5/5 命中（均 ~620ms），走自建 Alist 网盘直链 MP4；双番抽帧实锤 4K/1080p、有中字、零广告水印（偏国语/台配/粤语及 4K 特色资源）。 |
| cyfz（次元方舟） | 番剧站 · API v1.1 | 4/4 全覆盖，API 搜索+选集，已复核 `/vodplay/@source-@episodeNumber-@roadNumber.html` 路由正确；主线 `cyfunB` 走自建 OSS m3u8；真机待验中字与流畅度。 |
| Fantuan | 番剧站 · XPath v3.0 | 4/4 全覆盖，手机/桌面 UA 均正常，播放页直出有效 HTTP 200 `#EXTM3U`；抽帧确认 720p、无赌博水印。 |
| mifun | 番剧站 · API+XPath v1.2 | 2026-12-26 升级 API 搜索（提速 42%，~276ms），4 番端到端详情与多线选集全命中；真机待验中字与流畅度。 |
| DM84 | 番剧站 · XPath v1.5 | 4/4 全覆盖，已迁 `dm84.top` + 自适应正序选集，播放页 200 含标准播放器 iframe；备用网址记录：`dm84.vip` / 发布页 `dm84.pro`。 |
| AGE | 番剧站 · XPath v1.7 | 2026-12-26 替换绝对路径为稳定 `class` 选择器，4 番与原规则 100% 一致；老牌大站 7～8 条线路，播放页 iframe 200 含 m3u8。 |
| zakoway（扎口动漫） | 番剧站 · API v1.2 | Bangumi 搜索/选集 + `zakoway.com` 播放页均 200（约 200ms）；真机待验资源覆盖与中字。 |
| guangsu（光速资源） | **备用** · API v1.2 | 搜索 `ac=list` + `/from/gsm3u8/` 过滤单直链线（去掉默认废线 `gsyun`），6 番全覆盖；画面烧有赌博广告，仅作备用。 |
| mdzy（魔都新域） | **备用** · API v1.1 | 搜索已优化为 `ac=list`；单 `modum3u8` 线，m3u8 200 有效，此前已验 1080p 中字，片头烧有赌博广告，仅作备用（搜完整番名如“葬送的芙莉莲”命中更全）。 |

## 删掉或未引入的规则及原因

| 规则 | 原因 |
| --- | --- |
| maoyan（猫眼资源） | 2026-12-22 至 12-26 跨 4 天多次复测，API 与官网（`maoyanzy.vip`/`.com`）均持续返 HTTP 500，已删除。 |
| 红牛 / 金鹰 / 淘片 / 爱奇艺资源 / iKun / 樱花资源 | 2026-12-22 抽帧实锤带硬烧赌博/约炮水印或片头广告贴片，不符合“无广”要求，不入库。 |
| yhdmat / xdm / anime1 / hmgdm | 播放页底层套壳上述带广告采集站（暴风/iKun/魔都/红牛/金鹰/极速），不入库。 |
| animoe | 播放流 m3u8 采用私有二进制加密（`enc!...`），原生播放器无法直接解码，不入库。 |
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
