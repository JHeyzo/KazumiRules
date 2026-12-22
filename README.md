# KazumiRules（优化版）

基于上游 [Predidit/KazumiRules](https://github.com/Predidit/KazumiRules)（MIT License，署名保留，见 LICENSE）的优化复刻，只做有把握的修复、同步和删减，不重写未实测的 XPath / baseURL。

## 在 Kazumi 里添加

设置 → 规则仓库 → 添加仓库地址，填：

```
https://raw.githubusercontent.com/JHeyzo/KazumiRules/main/
```

`index.json` 就在仓库根目录。添加后在规则管理里安装需要的规则即可。

注意：HLS 广告过滤（`adBlocker`）需要 Kazumi 1.9.3 及以上（API Level 5+），部分新规则（`cyfz`、`lzizy`、`zakoway`）为 API Level 10，请确保 Kazumi 客户端为较新版本。

## 优化与同步记录

### 2026-12-22 同步上游 + 本地核查
- **同步上游更新（3 条，均保留 `adBlocker: true`）**：
  - `DM84`（v1.4 → v1.5）：域名迁至 `dm84.top`，改用更稳的 `class/id` 选择器，新增正/倒序选集自适应排序。
  - `giriGiriLove`（v2.6 → v2.7）：新增 `chapterApiConfig.episodePage` 指向官方播放器页 `pl.girigirilove.com/addons/aplyer/atom.php`，修复部分端 m3u8 直链嗅探超时。
  - `LMM`（v2.3 → v2.7）：旧域名 `lmm85.com` 搜索 API 已 404；同步上游新域名 `www.lmm21.com`，改 XPath 模式并开启 `antiCrawlerConfig` 智能验证。
- **并入上游新增规则（5 条，均开 `adBlocker: true`，沙盒已验搜索与选集/播放页，实际播放与中文字幕待真机实测）**：
  - `cyfz`（v1.1）、`Fantuan`（v3.0）、`lzizy`（v1.0.2）、`mifun`（v1.1）、`zakoway`（v1.2）。
  - 未并入：`dalvdm`（v1.2）、`xzh`（v1.0）——两者沙盒实测均被 Cloudflare 403 拦截，无法核实可用性。
- **本地规则更新与清理**：
  - `baimao`（v1.0 → v1.1）：原 `www.baimaodm.com` 已 301 重定向至 `www.bmddm.com`，实测新域名搜索与选集 XPath 均命中，同步更新 `baseURL`/`searchURL`。
  - `MXdm`（v2.4 → v2.5）：原 `www.dcc3.com` 已 301 重定向至 `www.880nnn.com`，实测新域名搜索与选集 XPath 均命中，同步更新 `baseURL`/`searchURL`。
  - 删掉 `ezdmw`：两个时段沙盒复测均连接超时，且上游已于 2026-12-02 禁用。
  - 格式化 `ruyi.json`、`maoyan.json`、`mdzy.json` 为标准缩进 JSON（不改键值）。

### 2026-11-08 首次优化
- `adBlocker` 开成 `true`（原来是 false / 缺失，API 等级 ≥5，支持 HLS 广告过滤）：LMM、moonci、ezdmw、giriGiriLove、xfdmnext。
- `7sefun`、`akianime`：`api` 由 `"4"` 升到 `"5"`，同时开 `adBlocker: true`。
- 新增自用 MacCMS API 规则：`ruyi`、`maoyan`、`guangsu`、`mdzy`。

## 删掉或未引入的规则及原因

| 规则 | 原因 |
| --- | --- |
| aafun | 与 moonci 同站（base 都是 `www.moonci.com`），且 `chapterRoads` 是 `"//"`，属重复 + 损坏规则，留 moonci 即可。 |
| xfdmneo | 同一 Xifan 站，已有更新的 API 版 xfdmnext；xfdmneo 是 XPath + `useLegacyParser` 旧版，属被取代的重复规则。 |
| TvTFun | 首页与搜索 API 两次独立核查均 DNS / 连接失败，删掉。 |
| dalvdm | 2026-11-08 与 2026-12-22 多次核查均被 Cloudflare 返回 403，无法核实可用，不推。 |
| xzh | 2026-12-22 核查首页与搜索页均被 Cloudflare 盾（403）拦截，无法核实可用，暂不并入。 |
| sorani | 2026-11-08 实机核查：选集 API `playUrl` 全空、播放页需登录，播不了。 |
| mgnacg | 2026-11-08 实机核查：详情页拼不出、无选集，播不了（上游后续也已禁用）。 |
| modu（魔都旧域） | 2026-11-08 实机核查：资源不全，已删（新域见 `mdzy`）。 |
| wujin（无尽资源） | 2026-11-08 实机核查：太卡，播不动，删掉。 |
| ezdmw | 2026-12-22 两个时段沙盒核查首页与搜索均 >8s 超时，且上游已于 2026-12-02 禁用，删掉。 |

## DM84 备用域名

DM84 已于 2026-12-22 同步上游迁至 `https://dm84.top/`（原 `dmbus.cc` 亦仍可达）。站内公告曾称永久网址为 `dm84.vip`、发布页为 `dm84.pro`，记在这里备用。

## 当前 20 条规则及核查结果

核查边界说明：2026-12-22 沙盒核查覆盖 HTTP 可达性、API 搜索/选集 JSON、XPath 真实命中、直链 m3u8 的 `#EXTM3U` 响应；**实际视频播放、中文字幕确认与无烧屏广告仍以真机日本节点实测为准**。

| 规则 | 角色 / 类型 | 核查结果 |
| --- | --- | --- |
| ruyi（如意资源） | **主源** · MacCMS API | 2026-12-22 沙盒复测：搜多番 200，两条线（选 `rym3u8` 直链，别选 `ruyi` 云播），m3u8 200 有效；此前真机/浏览器已验 1080p 中字、画面干净无广告。 |
| maoyan（猫眼资源） | **主源（告警）** · MacCMS API | 此前已验 1080p 中字、画面干净（单 `mym3u8` 线）；**2026-12-22 两次沙盒复测全站返 HTTP 500 System Error**，暂保留待多时段/真机观察。 |
| guangsu（光速资源） | **备用** · MacCMS API | 选 `gsm3u8` 直链线，别选 `gsyun`；画面烧有赌博广告（`adBlocker` 去不掉），仅作备用。2026-12-22 沙盒 API 200，但美区直连 `v.gsuus.com` m3u8 被断开，以真机日本节点为准。 |
| mdzy（魔都新域） | **备用** · MacCMS API | 单 `modum3u8` 线，此前已验 1080p 中字、片头有烧进画面的赌博广告，仅作备用。2026-12-22 沙盒搜“胆大党” 200 且 m3u8 有效，搜“芙莉莲”返回 0（片库偏窄）。 |
| giriGiriLove | API（v2.7） | 2026-12-22 同步上游 v2.7（新增官方播放器 `episodePage`）；搜索/选集 API 及播放页均 200。搜索需用短词（源站特性）。 |
| DM84 | XPath（v1.5） | 2026-12-22 同步上游 v1.5（`dm84.top` + 自适应排序）；沙盒搜索 2 条、详情 3 线各 10 集正序全命中。 |
| LMM | XPath + 反爬（v2.7） | 2026-12-22 同步上游 v2.7（迁至 `www.lmm21.com` + 开启智能验证）；首页 200 可达，搜索需过验证，待真机实测。 |
| cyfz（次元方舟） | API（v1.1，新增） | 2026-12-22 并入：沙盒搜索 API 200、详情 API 3 线各 10 集 200、播放页 200；播放与中文字幕待真机实测。 |
| Fantuan | XPath（v3.0，新增） | 2026-12-22 并入：沙盒 `acgfta.com` 搜索与选集 XPath 全命中；播放与中文字幕待真机实测。 |
| lzizy（量子资源） | MacCMS API（v1.0.2，新增） | 2026-12-22 并入：沙盒搜索（短语匹配）与选集 API 均 200（`liangzi`/`lzm3u8` 双线）；但美区沙盒直连多部番 `lzm3u8` CDN 全返 404，需真机日本节点实测能否播、有无中字与烧屏广告。 |
| mifun | XPath（v1.1，新增） | 2026-12-22 并入：沙盒 `ios.mifun.org` 搜索与 5 线各 28 集 XPath 全命中；播放与中文字幕待真机实测。 |
| zakoway（扎口动漫） | API（v1.2，新增） | 2026-12-22 并入：沙盒 Bangumi 搜索/分集 API 与 `zakoway.com` 播放页均 200；播放与中文字幕待真机实测。 |
| moonci | API + XPath | 2026-12-22 沙盒搜索 API 200、详情页 3 线各 10 集 XPath 命中。 |
| 7sefun | XPath | 2026-12-22 沙盒桌面 UA 搜索与选集 XPath 命中；注意 Android UA 会被站方重定向至 `/app/android.php`，若真机撞跳转可考虑补桌面 UA。 |
| AGE | XPath | 2026-12-22 沙盒搜索与 7 线选集 XPath 命中（页面含验证标记）。 |
| akianime | XPath | 2026-12-22 沙盒搜索与 3 线各 28 集 XPath 命中（上游 12-02 已禁用，实际播放待真机复测）。 |
| baimao | XPath（v1.1） | 2026-12-22 迁至新域名 `www.bmddm.com`（黑猫动漫）；沙盒搜索与 6 线选集 XPath 命中（上游 12-02 已禁用，实际播放待真机复测）。 |
| MXdm | XPath（v2.5） | 2026-12-22 迁至新域名 `www.880nnn.com`；沙盒搜索与 4 线选集 XPath 命中（上游 12-02 已禁用，实际播放待真机复测）。 |
| xfdmnext | API | 2026-12-22 沙盒搜索/详情 RPC 与播放页均 200（上游 12-05 已禁用，实际播放待真机复测）。 |
| mutefun | XPath + 反爬 | 首页 200、无验证直接搜索 403，自带反爬 + 验证码，解析慢，慎当主力。 |

## 来源与许可

- 上游规则：Predidit/KazumiRules，MIT License。
- 本仓库只做上述同步、修复和删减，规则本身的版权 / 责任归原站和上游所有。
