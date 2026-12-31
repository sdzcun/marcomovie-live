# MarcoMovie 直播源（自用）

本仓库只放一份自用直播源清单，由本地清洗器实测生成，不收集、不转售、不对外分发。

## 文件

| 文件 | 说明 |
|---|---|
| `live.txt` | TXT 清单，格式 `台名,地址`，带 `#genre#` 分组。给只认 txt 的通道 |
| `live.m3u` | 标准 M3U，带 `tvg-id/tvg-name/group-title` 与 EPG 地址。给吃 m3u 的播放器 |

两份内容同源：同一批台、同一批地址，只是格式不同。

## 订阅地址（两个选一个填）

把 `<用户>` `<仓库>` 换成你自己的 GitHub 用户名和仓库名。

**首选 jsDelivr（国内速度好、有缓存加速）**

```
https://cdn.jsdelivr.net/gh/<用户>/<仓库>@main/live.txt
https://cdn.jsdelivr.net/gh/<用户>/<仓库>@main/live.m3u
```

**备选 GitHub 原始地址（国内可能慢或不通）**

```
https://raw.githubusercontent.com/<用户>/<仓库>/main/live.txt
```

## 缓存：提交后为什么没马上变

jsDelivr 对 `@main` 这种分支引用有缓存，大约 **12 小时**。三种办法让它立刻生效：

1. 地址后面加版本尾巴：`...@main/live.txt?v=202612311223`
2. 用某次提交的 hash 代替 `main`：`...@<commit前7位>/live.txt`
3. 播放器里删掉旧订阅，重新添加一次

`raw.githubusercontent.com` 不缓存，提交后马上就是新的，但国内连通性差。

## 怎么更新

1. 双击 `..\更新发布包.bat`（在上一级目录），它会把最新的 `live.txt`、`live-epg.m3u` 覆盖进本目录
2. 提交到仓库，二选一：
   - 网页：GitHub 仓库页面 → `Add file` → `Upload files` → 拖入这两个文件 → Commit
   - 命令行：

```bash
git add live.txt live.m3u
git commit -m "更新直播源 2026-12-31"
git push
```

## 注意

- **地址会失效**。IPTV 源生命周期普遍很短，几天到几周就可能整批挂掉。失效了就在本机重跑一次清洗，再更新这两个文件。
- **`live.m3u` 里的 EPG 地址**是 `http://epg.51zmt.top:8000/e.xml`，这是第三方节目单，与本仓库无关；它挂了不影响播放，只是没节目表。
- **不要把这个仓库设为公开后到处传**。频道源本身有版权，公开传播容易被打掉，也会加速失效。
- 本仓库不含任何 `http-user-agent` 类第三方包。那种包必须原样托管成单独地址，转成 txt 会丢 UA，默认 UA 一律 404。
