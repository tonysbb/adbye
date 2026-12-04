# adbye

状态: 在用

自用 rewrite / module 仓库，当前同时维护：

- Quantumult X：原始 rewrite 配置
- Egern：重写后的本地化模块与脚本

目标不是做“大而全”公共仓库，而是把常用条目拆成可控、可维护、可单独测试的模块。

## 当前模块

### Quantumult X

- `Quantumult X/jpapp.conf`
  - 日本 App 去广告

### Egern

- `egern/jpapp.module.yaml`
  - 日本 App 去广告
- `egern/ilovepdf.module.yaml`
  - iLovePDF Pro
- `egern/camscanner.module.yaml`
  - 扫描全能王 Pro
- `egern/busuu.module.yaml`
  - Busuu Premium
- `egern/youtube_ads.module.yaml`
  - YouTube 去广告
- `egern/youtube_merged.module.yaml`
  - YouTube 合并版
- `egern/spotify.module.yaml`
  - Spotify Premium
- `egern/duolingo.module.yaml`
  - Duolingo Max Family
- `egern/reloc.module.yaml`
  - Reloc 防回弹（拦截 `gs-loc` 定位校验，来源 Reukix/Reloc）

## 仓库结构

```text
.
├── README.md
├── Quantumult X
│   └── jpapp.conf
└── egern
    ├── camscanner.module.yaml
    ├── busuu.module.yaml
    ├── duolingo.module.yaml
    ├── ilovepdf.module.yaml
    ├── jpapp.module.yaml
    ├── spotify.module.yaml
    ├── youtube_ads.module.yaml
    ├── youtube_merged.module.yaml
    └── scripts
        ├── camscanner_query_property.js
        ├── busuu_user.js
        ├── duolingo_batch.js
        ├── duolingo_features.js
        ├── duolingo_level.js
        ├── ilovepdf_user.js
        ├── rakuten_link_empty.js
        ├── respond_empty_200.js
        ├── spotify_artist_album_request.js
        ├── spotify_customize_request.js
        ├── spotify_proto_response.js
        └── youtube.response.legacy.js
```

## 远程地址

### Quantumult X

```text
https://raw.githubusercontent.com/tonysbb/adbye/main/Quantumult%20X/jpapp.conf
```

### Egern

```text
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/jpapp.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/ilovepdf.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/camscanner.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/busuu.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/spotify.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/duolingo.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/youtube_ads.module.yaml
https://raw.githubusercontent.com/tonysbb/adbye/main/egern/youtube_merged.module.yaml
```

## 已完成的重写方式

- 日本 App 去广告：
  - `url reject` 改成 Egern `url_rewrites`
  - `url reject-200` 改成 Egern `http_request` 脚本
  - `hostname` 改成 Egern `mitm.hostnames`
- iLovePDF Pro：
  - Quantumult X `script-response-body` 改成 Egern `http_response`
- 扫描全能王 Pro：
  - Quantumult X `script-response-body` 改成 Egern `http_response`
- Busuu Premium：
  - Quantumult X `script-response-body` 改成 Egern `http_response`
- YouTube 去广告：
  - `url 302` 改成 Egern `url_rewrites`
  - `reject-200` 改成 Egern `http_request` 空响应
  - `script-response-body` 改成 Egern `http_response`
- YouTube 合并版：
  - 保留 `Maasea` 响应增强脚本的默认行为
  - 叠加 `adbye` 的广告请求空响应与 `ctier` URL 修正
  - 使用 `response_jq` 移除网页播放器 `player` 和 `get_watch` 响应中的广告字段。macOS Safari 已验证可跳过测试视频的片头广告，正片播放和进度跳转正常。
  - 作为单独模块测试，不建议和 `youtube_ads.module.yaml` 同时启用
- Spotify Premium：
  - 请求头处理改成 Egern `http_request`
  - URL 修正改成 Egern `http_request`
  - protobuf 响应改写改成 Egern `http_response` + `binary_body`
- Duolingo Max Family：
  - Loon `response` 脚本改成 Egern `http_response`
  - 三个 JS 脚本从原作仓库复制到本仓库自托管

## 使用说明

- 模块测试阶段，建议一条一条单独添加到 Egern，确认通过后再并入主配置。
- 这批模块都依赖 MITM；没开 MITM 或证书没信任，行为不会完整生效。
- Spotify 这类二进制响应改写模块，建议单独测试，不要和同类脚本并开。
- `youtube_merged.module.yaml` 和 `youtube_ads.module.yaml` 二选一，不要同时开。

如果效果不对，优先检查：

- App 版本是否变化
- 接口路径是否变化
- MITM 是否启用
- CA 是否已安装并信任
- App 缓存是否需要清理

## 更新记录

- `2024-11-12`：创建仓库
- `2024-11-16`：仓库改名为 `adbye`
- `2024-12-06`：增加 LINE 群聊窗口广告拦截
- `2025-01-07`：增加 LINE 聊天窗口 banner 广告拦截
- `2025-11-19`：增加 Rakuten Link banner 广告拦截
- `2026-04-18`：新增日本 App 的 Egern 模块
- `2026-04-18`：新增 iLovePDF、扫描全能王、Spotify 的 Egern 模块
- `2026-04-18`：新增 Busuu 的 Egern 模块
- `2026-04-18`：新增 YouTube 的 Egern 模块
- `2026-04-19`：新增 YouTube 合并版模块
- `2026-11-11`：YouTube 合并版增加网页播放器去广告规则，并在 macOS Safari 实测
- `2026-11-23`：新增 Duolingo Max Family 模块（从 Loon 插件转换，脚本自托管）
