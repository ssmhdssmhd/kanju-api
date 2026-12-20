# kanju-api

官解取流接口（PHP 单文件）。输入官方视频站播放页地址或片名，返回可直接播放的 m3u8 直链。

- 当前版本：**v0.0.7**
- 运行环境：PHP 7.4+（需 curl、json 扩展）
- 主文件：[`1.php`](1.php)、[`JB/`](JB/)（油猴脚本转换的解析接口集合）

> 注意：本仓库为公开仓库，脚本顶部含登录账号与密码，任何人均可查看。如不希望公开，请把仓库改回私有，或把 `KJ_ACCOUNT` / `KJ_PASSWORD` 改为环境变量。

## 接口

```
GET /1.php?url=<播放页地址或片名>[&ep=集数][&line=线路关键字][&cookie=Cookie]
```

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `url` | 是 | 官方播放页地址（腾讯/爱奇艺/优酷/芒果/B站等），或直接传片名 |
| `ep` | 否 | 指定集数，默认取播放页标题里的集数，取不到按第 1 集 |
| `line` | 否 | 指定线路关键字，如 `1080`、`官方R`，默认按清晰度优先 |
| `cookie` | 否 | 已抓到 App 会话 Cookie 时传入，优先级高于自动登录 |

**建议对播放页地址做 URL 编码**，否则地址里的 `&vid=` 等参数会被截断。

## 返回

成功：

```json
{"code":200,"msg":"success","url":"https://.../index.m3u8","title":"完美世界","ext":"m3u8"}
```

失败：

```json
{"code":404,"msg":"未找到匹配影片"}
{"code":401,"msg":"该内容的所有公开线路都需要登录，请把 App 的 Cookie 填入 KJ_COOKIE 或请求带 ?cookie="}
{"code":502,"msg":"播放页抓取失败，请直接传剧名: /1.php?url=影片名"}
```

业务码放在 body 的 `code` 字段，HTTP 状态码恒为 200，方便播放器直接解析。

## 匹配策略

1. 抓官方播放页标题（`og:title` / `itemprop=name` / `<title>`），清洗站点后缀，拆出片名与集数。
   - 腾讯视频桌面 `/x/cover/` 播放页是前端渲染，服务端只返回「腾讯视频」这类空标题，此时改用官方标题接口（`node.video.qq.com/x/api/float_vinfo2?vid=`）或移动端播放页（`m.v.qq.com/x/m/play?cid=&vid=`）补全真实片名。
2. 用片名搜索同名资源，按匹配度排序（完全匹配 > 包含匹配，可直接播放的加分）。
3. 逐个资源取对应剧集，再逐条尝试该剧集的所有线路。
   - 线路里 `url_kind=m3u8/mp4` 的本身已是直链，直接用，不再送进 `resolve-line`（之前会把直链当票据，被上游判成「需要登录」而整体返回 401）。
   - 只有 `resolve://` 票据才调用 `resolve-line` 换真实地址。
4. 某条线路返回 `playback_user_session_required` 时**跳过该线路**，继续试其他线路和其他同名资源；只有全部失败才返回 401。
5. 全部公开线路都要求登录时，用文件顶部账号自动登录一次并重试，仍失败才提示传 `?cookie=`。

## 部署

1. 把 `1.php` 上传到支持 PHP 的站点目录（Apache/Nginx + PHP-FPM 均可）。
2. 直接访问 `https://你的域名/1.php?url=...`。
3. 已内置 CORS（`Access-Control-Allow-Origin: *`），前端可跨域调用。

## 本地验证

```bash
php -S 127.0.0.1:8897 -t .
curl 'http://127.0.0.1:8897/1.php?url=%E6%B3%B0%E5%9D%A6%E5%B0%BC%E5%85%8B%E5%8F%B7'
```

实测结果：

| 输入 | 结果 |
| --- | --- |
| `泰坦尼克号` | 200，第 2 条公开线路返回 m3u8（跟随后 200 `application/vnd.apple.mpegurl`） |
| `完美世界` | 200，m3u8 |
| 腾讯播放页链接 | 200，标题「完美世界」 |
| `https://v.qq.com/x/cover/mzc00200nx1hbcr/j0041h6t8nu.html` | 200，标题「长津湖」，m3u8 |
| `千与千寻` | 401，所有公开线路均需登录 |

## JB 解析接口集合

`JB/` 目录由 scriptcat.org 上的 190 个油猴脚本批量转换而来。v0.0.5 已按 19 个脚本的最新版本重新提取解析源并逐个实测，剔除失效源后保留 **19 个接口**。

```
GET /JB/<脚本ID>.php?url=<官方视频页地址>
```

返回格式与 `1.php` 一致，但 `ext` 多一种取值：

```json
{"code":200,"msg":"success","url":"https://.../index.m3u8","title":"...","ext":"m3u8"}
{"code":200,"msg":"success","url":"https://...mp4","title":"...","ext":"mp4"}
{"code":200,"msg":"success","url":"https://jx.xxx/?url=...","title":"...","ext":"player"}
```

- `ext=m3u8/mp4`：直接拿到播放直链
- `ext=player`：解析服务的播放器页地址，前端用 iframe 嵌入即可播放

`JB/index.php` 是索引页，列出全部接口；访问 `/JB/?url=...` 会用第一个接口自动解析。

可用解析源（实测）：`video-crack`（可返回直链）、`jx.m3u8.tv`、`jx.xmflv.com`、`jx.aidouer.net`、`jx.dj6u.com`、`jx.618g.com`、`jx.yangtu.top`、`jx.77flv.cc`、`jx.hls.one`、`jx.pianku.online`、`jx.lxyy.club`、`jx.xymp4.cc`、`jx.dmflv.cc`、`jx.789jiexi.com`、`jiexi.789jiexi.com`、`jiexi.789jiexi.icu`、`jiexi.site`、`yparse.ik9.cc`、`jx.yparse.com`、`bd.jx.cn`、`bfq.txnp.cn`、`aibox.eu.org`、`svip.qlplayer.cyou`、`jsap.attakids.com`、`api.qianqi.net`、`www.ckplayer.vip`、`www.ckmov.vip`、`www.8090g.cn`、`www.playm3u8.cn`、`www.yemu.xyz`、`free.maccms.xyz`、`lecurl.cn`。

> 第三方解析接口稳定性较差，`ext=player` 为常态；接口失效时返回播放器页仍可能不可播，属上游问题。

## 更新日志

### v0.0.7 202612202156
- 全量维护：用真实链接（腾讯《长津湖》播放页）逐个实测 `1.php` 与 19 个 `JB/` 接口，全部返回 `code=200`
- 修复伪直链误判：`extract_video` 以前会把解析源页面里的模板占位（如 `flvcd.com/parse.php?...{url_enc}`）或站点首页（如 `https://jiexi.site/`）当成视频地址
  - 新增 `media_url_ok()`：过滤含 `{}`/`<>`/`&amp;` 的模板串、`flvcd.com` 占位地址、无资源路径的站点首页
  - `walk_json`、`data.url`、两处正则抽取统一走该校验
- 新增 `media_alive()`：直链返回前做一次 Range 探测，失效的 m3u8/mp4（如 `jx.dj6u.com/mcdn/*` 已 404）不再当成功，自动继续下一条解析源，最终回退播放器页
- `JB/index.php` 与各接口文件头补「维护记录：v0.0.7 · 2026-12-20 21:56」

实测结果（真实链接：`https://v.qq.com/x/cover/mzc00200nx1hbcr/j0041h6t8nu.html`）：

| 接口 | 结果 | 说明 |
| --- | --- | --- |
| `1.php` | m3u8 | 长津湖，直链回源 200 `application/vnd.apple.mpegurl` |
| `52` / `61` | mp4 | 腾讯 CDN 直链（带 vkey） |
| `1118` / `1254` / `1258` / `1655` / `2149` / `2589` / `271` / `3299` / `4107` / `420` / `5716` / `5739` / `5855` / `7648` / `7883` / `8035` / `947` | player | 返回第三方播放器页（iframe 嵌入），解析源均可达 |

### v0.0.6 202612202050
- 修复腾讯视频桌面播放页（`v.qq.com/x/cover/...`）解析报 `502 播放页抓取失败`：这类页面由前端渲染，服务端 `og:title`/`<title>` 只有「腾讯视频」，现按 `vid`/`cid` 调官方标题接口或移动端播放页补全片名（例：`mzc00200nx1hbcr/j0041h6t8nu` → 长津湖）。
- 修复线路返回 401 `该内容的所有公开线路都需要登录`：`line_options` 里 `url_kind=m3u8/mp4` 的条目本身就是直链（红牛/魔都/新浪/1080zyk 等），旧逻辑把它当作 `resolve://` 票据塞给 `resolve-line`，被上游判成需要登录后整体失败；现在直链直接使用，只有 `resolve://` 票据才换地址。

### v0.0.5 202612050739
- 按 scriptcat.org 对应脚本的最新版本重新提取解析源，并逐个实测，剔除失效源。
- 每个接口最多保留 6 个当前可用解析源，可返回直链的排前；`JB/index.php` 的脚本名与源数量同步刷新。
- `JB/` 各文件补充脚本版本号标注，便于追溯来源。

### v0.0.4 202612050730
- 修复标题清洗时 `trim()` 按字节截断 UTF-8 字符（如「所」）导致接口返回空响应的问题。
- 标题括号后缀新增清理「[普通话版]」「[国语版]」「[粤语版]」「[日语版]」「[会员版]」「[抢先版]」等，避免整串搜索导致 404。
- `ext` 字段改为按直链实际后缀（m3u8/mp4/flv）校正，修复返回 mp4 却标注 `m3u8` 的问题。
- 移除 PHP 8.5 已废弃的 `curl_close()` 调用，避免废弃警告混入 JSON 响应。

### v0.0.3 202612050714
- 修复爱奇艺等站点标题带「-电视剧全集-完整版视频」后缀时，整串被当作片名搜索导致 404 的问题。
- 标题拆解时自动剔除描述性后缀片段，正常提取剧名与集数（如 `原罪2第1集-电视剧全集-完整版视频` → `原罪2`、第 1 集）。

### v0.0.2 202611170830
- 新增 `JB/` 目录：把 190 个 scriptcat 油猴脚本批量转换为 PHP 解析接口。
- 逐个实测 141 个解析源，剔除 132 个失效源，仅保留 9 个可用源、19 个可用接口。
- 新增 `JB/index.php` 索引页与 `?url=` 快捷跳转。
- 支持三种返回类型：`m3u8`、`mp4`、`player`。

### v0.0.1 202611160720
- 初始版本：官方播放页/片名取 m3u8 直链。
- 支持多同名资源、多线路自动回退，单线路需登录不再整体中断。
- 内置按需登录（仅全部公开线路失败时使用）与 `?cookie=` 覆盖。
- 内置 CORS，业务码统一放 body。

## 免责声明

仅供学习与自用，接口数据来自第三方应用，请勿用于商业用途；因使用产生的任何问题由使用者自行承担。
