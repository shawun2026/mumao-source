# 沐猫源 · 在线分发

`index.js` / `index.config.js` 的 GitHub 静态托管，附 md5 校验清单。

## 主入口：填 index.js.md5，不要填 index.js

新版猫影视 js 源规定入口可以是 `index.js` **或** `index.js.md5`。填 `index.js` 会让 App 把它当配置文本读，13 MB 直接撞体积上限报「接口配置过大，已停止解析」。填 `.md5` 只有 32 字节，App 读到哈希后自己走 spider 通道拉 index.js。

```
https://ghfast.top/https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.js.md5
https://gh-proxy.com/https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.js.md5
https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.js.md5
```

返回内容：`9e769b51e103b3329b9ac9226f79a852`

jsDelivr 不服务 `.md5`（403），入口只能用 raw 系镜像。

## 加速地址（国内直连，全部实测 md5 一致）

| 镜像 | index.js |
|---|---|
| jsDelivr · Fastly | https://fastly.jsdelivr.net/gh/shawun2026/mumao-source@main/index.js |
| jsDelivr · Gcore | https://gcore.jsdelivr.net/gh/shawun2026/mumao-source@main/index.js |
| ghfast.top | https://ghfast.top/https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.js |
| gh-proxy.com | https://gh-proxy.com/https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.js |

配置文件把文件名换成 `index.config.js` / `manifest.json` 即可。

实测（2026-12-02，本机电信）：jsDelivr 2.8 s、Pages 2.4 s、ghfast 3.7 s、gh-proxy 3.4 s，13 MB 全量下完且 md5 一致。

已测不通：`ghproxy.net`（超时）、`ghproxy.cc` / `hub.gitmirror.com` / `raw.gitmirror.com` / `github.moeyy.xyz` / `gh.xxooo.cf`（TLS 握手失败）、`gh.llkk.cc`（超时）。

jsDelivr 缓存 12 小时，更新后可能仍是旧文件；把 `@main` 换成 commit hash 可强制取新版。

## 原始地址

| 文件 | Raw |
|---|---|
| index.js | https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.js |
| index.config.js | https://raw.githubusercontent.com/shawun2026/mumao-source/main/index.config.js |
| manifest.json | https://raw.githubusercontent.com/shawun2026/mumao-source/main/manifest.json |

Pages 同源地址：`https://shawun2026.github.io/mumao-source/<文件名>`

## 校验

```
index.js         9e769b51e103b3329b9ac9226f79a852   13010211 bytes
index.config.js  b252c0f59f9d232904723fc5d4a1b528       8363 bytes
```

## 这包是什么

- `index.js` 是 CatPaw 系 App 的 **Node 引擎包**（esbuild 打包，13 MB）。里面有 `messageToDart`、`default.db.json`、`process.env.NODE_PATH`，靠 Dart↔Node 桥启动，默认 `listen 2333`。它自己会生成 `{video:{sites:[]},read:{sites:[]},comic:{...},music:{...},pan:{...},color:[...]}` 形态的配置，站点 `api` 指向 `<base>/<key>/<type>`。
- `index.config.js` 是它的配置：`customSpiders`（enabled / dir / urls / strict / allowOverride / 两个超时）+ `color`（三套 Material 主题色）。

所以：**这不是一份 TVBox / 影视TV 订阅 JSON**，它本身就是猫影视系 App 内嵌 Node 运行时里跑的引擎包 —— 模块导出 `start` / `stop` / `registerCatpawLogRoutes` / `_installEmbeddedProfileReadOverlay`，但 `start()` 依赖宿主注入的 `catServerFactory`、`messageToDart`、`catDartServerPort`（Dart↔Node 桥），直接 `node index.js` 只会打印补丁日志后 exit 0，`require('./index.js').start()` 报 `catServerFactory is not defined`。**它跑不出 App，只能由 App 自己加载。** 因此唯一的用法就是上面的 `.md5` 入口。

## 影视TV（fongmi）订阅配置写法

官方字典：<https://fongmi.github.io/TV/config/>

订阅 = 一个返回 **VodConfig JSON** 的 URL。顶层字段：

| 字段 | 说明 |
|---|---|
| `sites` **必需** | 点播站点数组 |
| `parses` | 需要二次解析的规则 |
| `lives` | 内嵌直播；也可用独立 LiveConfig |
| `spider` | 全局 spider JAR 地址，Site 未指定 `jar` 时用它 |
| `urls` | 配置仓库（Depot），登记多份配置，加载第一项 |
| `doh` / `proxy` / `rules` / `headers` / `hosts` / `ads` | 网络工具箱 |
| `danmaku` | 弹幕 API，可用 `{name}` `{episode}` 占位 |
| `notice` / `wallpaper` / `logo` / `flags` / `assrt` | 展示与杂项 |

Site 关键字段：`key`（唯一）、`name`、`type`、`api`、`ext`、`jar`、`header`、`searchable`、`hide`、`timeout`。

`type` 取值：

- `0` XML HTTP
- `1` JSON HTTP
- `3` Spider（`api` 填 `csp_类名` / `./x.py` / `./x.js` / 完整 URL）
- `4` 扩展 HTTP JSON

最小可用示例：

```json
{
  "spider": "https://example.com/spider.jar",
  "sites": [
    { "key": "demo", "name": "示例站", "type": 3, "api": "csp_Demo" },
    { "key": "api1", "name": "接口站", "type": 1,
      "api": "https://example.com/api.php/provide/vod/",
      "searchable": 1, "timeout": 15 }
  ],
  "parses": [
    { "name": "JSON解析", "type": 1, "url": "https://example.com/parse?url=",
      "ext": { "flag": ["demo"] } }
  ],
  "danmaku": "https://danmaku.example.com/api/v2/fongmi/danmaku?name={name}&episode={episode}"
}
```

直播走独立 LiveConfig（顶层 `lives`），`url` 指 `.m3u` / `.txt` / `.json`，格式由 LiveParser 自动判断；`groups` 内嵌则直接写频道数组。TXT 用 `#genre#` 分组，同频道多线路用 `#` 分隔，`$线路名` 打标签。

相对路径 `./` `../` 只在主配置内有效；外部数组与直播列表一律用完整 URL。

## 风险

仓库是公开的，包体来自第三方，内容是盗链/网盘取流一类实现，被 DMCA 打掉或 GitHub 封号都有可能。要长期用建议放私有仓库或自建机。
