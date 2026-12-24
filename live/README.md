# live/

影视仓 / TVBox 直播源播放列表（`live.txt` 格式，UTF-8 无 BOM）。

> 自 2026-12-24 起，内容同步自 `MarsAres0221/tv-iptv-zj`（每日自动验证：跟随重定向 + 真实分片下载 + **假直播/固定切片剔除**）。

| 文件 | 频道数 | 内容 |
|---|---|---|
| cctv.txt | 19 | CCTV-1～17 + 4K + 5+ |
| weishi.txt | 35 | 各省卫视 |
| zhejiang.txt | 38 | 浙江省级 10 台（含之江纪录/好易购）+ 浙江地市/县台 28 个 |

## 登记方式（二选一）

**方式 A：本仓库地址（jsDelivr，更新后需 purge 缓存）**
- `https://cdn.jsdelivr.net/gh/MarsAres0221/tvbox-config@master/live/cctv.txt`
- `https://cdn.jsdelivr.net/gh/MarsAres0221/tvbox-config@master/live/weishi.txt`
- `https://cdn.jsdelivr.net/gh/MarsAres0221/tvbox-config@master/live/zhejiang.txt`

**方式 B：Pages 直链（推荐，缓存仅 10 分钟，实时同步）**
- `https://marsares0221.github.io/tv-iptv-zj/cctv.txt`
- `https://marsares0221.github.io/tv-iptv-zj/weishi.txt`
- `https://marsares0221.github.io/tv-iptv-zj/zhejiang.txt`

## 填写位置

打开影视仓 → **设置 → 直播地址 → 添加直播源** → 粘贴上面任意一个地址。
（不要填在“配置地址”里——那里只放 `DC.json` 点播多仓。）
