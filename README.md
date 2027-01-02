# MarcoMovie 直播源（自用）

本仓库只放一份自用直播源清单，由本地清洗器实测生成，不收集、不转售、不对外分发。

## 文件

| 文件 | 说明 |
|---|---|
| `live.txt` | TXT 清单，格式 `台名,地址`，带 `#genre#` 分组。给只认 txt 的通道 |
| `live.m3u` | 标准 M3U，带 `tvg-id/tvg-name/group-title` 与 EPG 地址。给吃 m3u 的播放器 |

两份内容同源：同一批台、同一批地址，只是格式不同。

## 订阅地址（固定，不用改）

**主地址（fastly 节点，实测最快最稳）**

```
https://fastly.jsdelivr.net/gh/sdzcun/marcomovie-live@main/live.m3u
https://fastly.jsdelivr.net/gh/sdzcun/marcomovie-live@main/live.txt
```

**备用地址（quantil 节点，与主地址同速，主地址打不开时换）**

```
https://quantil.jsdelivr.net/gh/sdzcun/marcomovie-live@main/live.m3u
https://quantil.jsdelivr.net/gh/sdzcun/marcomovie-live@main/live.txt
```

**不要用 `cdn.jsdelivr.net`**：实测它在 TLS 握手阶段就被重置（curl 错误 35，HTTP 000），换 IP 也无效；`gcore.jsdelivr.net` 能通但慢 3～4 倍，仅作最后兜底。

**GitHub 原始地址（`raw.githubusercontent.com` 本网 TLS 被重置，基本不通，仅列出备查）**

```
https://raw.githubusercontent.com/sdzcun/marcomovie-live/main/live.txt
```

## 缓存：提交后为什么没马上变

jsDelivr 对 `@main` 这种分支引用有缓存，大约 **12 小时**。三种办法让它立刻生效：

1. 地址后面加版本尾巴：`...@main/live.txt?v=202601020757`
2. 用某次提交的 hash 代替 `main`：`...@<commit前7位>/live.txt`
3. 播放器里删掉旧订阅，重新添加一次

`raw.githubusercontent.com` 不缓存，提交后马上就是新的，但国内连通性差。

## 怎么更新

1. 本机清洗器出一轮新清单后，双击 `..\更新发布包.bat`
2. 它做三件事，一般不用再碰网页：
   - 把最新的 `live.txt`、`live-epg.m3u` 覆盖进本目录（`live-epg.m3u` 改名为 `live.m3u`）
   - 调用 `上传GitHub.ps1` 自动提交到本仓库（走 GitHub API，内容没变的文件会跳过）
   - 清 jsDelivr 缓存并回验：仓库侧比 GitHub API 返回的 blob sha，终端侧比 `fastly.jsdelivr.net` 下载文件的 SHA256 与本地是否一致（fastly 不一致时自动再看 quantil），结果记到 `输出\GitHub上传日志.txt`
3. 上传要一个 GitHub 令牌（细粒度令牌，只授权本仓库，权限 Contents = Read and write），存在本机：
   `%LOCALAPPDATA%\MarcoMovieGitHub\token.txt`（不在坚果云同步目录里）
4. 自动上传失败时，脚本会问是否改用 envs.sh 备用渠道（临时地址，会过期，只当应急）；也可手工兜底：
   - 网页：仓库页面 → `Add file` → `Upload files` → 拖入这两个文件 → Commit
   - 或：`git add live.txt live.m3u` → `git commit -m "更新直播源 日期"` → `git push`

## 注意

- **地址会失效**。IPTV 源生命周期普遍很短，几天到几周就可能整批挂掉。失效了就在本机重跑一次清洗，再更新这两个文件。
- **`live.m3u` 里的 EPG 地址**是 `http://epg.51zmt.top:8000/e.xml`，这是第三方节目单，与本仓库无关；它挂了不影响播放，只是没节目表。
- **不要把这个仓库设为公开后到处传**。频道源本身有版权，公开传播容易被打掉，也会加速失效。
- 本仓库不含任何 `http-user-agent` 类第三方包。那种包必须原样托管成单独地址，转成 txt 会丢 UA，默认 UA 一律 404。
