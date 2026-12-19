# 公共领域电台

一个把唱片直接放在背景上转动的 CD 机式在线电台，打开就能听瑞士公共领域基金会（Swiss Foundation Public Domain）的三路实时电台：**古典、爵士、民俗**。

> 软件设计：姜

页面主体是一个 `index.html`，界面、唱片、唱臂与纹理由 HTML / CSS / SVG 生成，不依赖外部图片、字体或前端框架；应用图标与预览图作为独立文件另附。

## 使用

直接双击 `index.html`，用 Chrome、Edge、Firefox 或 Safari 打开即可。

如果浏览器限制本地文件，也可以在当前目录起一个本地服务器：

```powershell
python -m http.server 8000
# 打开 http://localhost:8000/
```

打开页面后：

- 点击金色播放按钮，唱针落下并开始实时播放；再次点击暂停。
- 点击下方三张唱片封套，切换 **古典 / 爵士 / 民俗**，播放中切换会自动换片并重新连接实时流。
- 音量完全交给设备控制：页面内不提供滑杆或音量按钮，使用电脑或手机的系统音量 / 硬件音量键 / 耳机线控即可，页面不会拦截这些按键。
- 快捷键：`Space` 播放 / 暂停，`1` `2` `3` 切换三张唱片。
- 曲目名称来自电台的实时元数据，每 12 秒刷新一次；暂停后再次播放会重新连接，避免停在旧缓冲上。
- 曲目信息是增强项，不影响收听：上游 JSONP 偶尔会因为曲名中的引号而变成非法脚本。若还没有拿到过有效数据，卡片会退回显示“正在直播 · 古典”，并在下次轮询时自动恢复；已经显示的上一首曲目则会保留到下一次成功刷新。
- 所选唱片会记在 `localStorage`，下次打开自动恢复。

## 三个频道

| 唱片 | 风格 | 直播流 |
| --- | --- | --- |
| 古典 Classical | 古典音乐、室内乐、交响曲 | `http://relay.publicdomainradio.org/classical.mp3` |
| 爵士 Jazz | 爵士、拉格泰姆、摇摆乐 | `http://relay.publicdomainradio.org/jazz_swing.mp3` |
| 民俗 Folk | 瑞士民谣、施拉格 | `http://relay.publicdomainradio.org/swiss_schlager.mp3` |

三路都是官方 128 kbps MP3 直播。曲目信息来自 `http://relay.publicdomainradio.org/json.xsl`；因为该接口只有 JSONP，页面把它放进一个不带 `allow-same-origin` 的沙箱 iframe，再用 `postMessage` 只取回曲目数据，避免第三方脚本接触页面 DOM。

电台服务、曲目与曲目信息由第三方（Swiss Foundation Public Domain）提供，本项目与其没有关联。

## 关于 HTTPS

官方 relay 只提供 HTTP，因此：

- **本地文件、`http://localhost` 或普通 HTTP 站点**：直接可用，使用上面的官方地址。
- **HTTPS 站点**：浏览器会拦截混合内容。页面在这种情况下会自动改用同源的 `/pdr/...` 路径；需要你在反向代理上把 `/pdr/*` 转发到 `http://relay.publicdomainradio.org/`。页面固定使用根路径 `/pdr`；如果希望改用其他前缀，才需要修改 `index.html` 里的 `'/pdr'` 并同步调整反向代理。
建议直接把index.html文件保存在本地使用

完整的域名、证书、部署、验证和排查步骤见 [deploy/README.md](deploy/README.md)。可直接复制的配置：[Caddyfile.example](deploy/Caddyfile.example)、[nginx.conf.example](deploy/nginx.conf.example)。

例如 Caddy：

```caddyfile
radio.example.com {
    handle_path /pdr/* {
        reverse_proxy http://relay.publicdomainradio.org {
            flush_interval -1
            header_up Host relay.publicdomainradio.org
        }
    }
    handle {
        root * /srv/public-domain-gramophone
        file_server
    }
}
```

Nginx 的关键部分：

```nginx
location ^~ /pdr/ {
    proxy_pass http://relay.publicdomainradio.org/;
    proxy_http_version 1.1;
    proxy_set_header Host relay.publicdomainradio.org;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

没有反向代理时，HTTPS 页面会显示“电台暂时失联”，曲目信息也会不可用。

## 细节

- 页面顶部不再保留标题横幅；木质底座与转盘托盘已移除，打开即见唱片，唱臂和阴影直接落在页面背景上。
- 唱臂落下时唱针压到唱片纹路中；暂停时唱臂抬起、唱片停转，并断开直播连接。
- 三种唱片使用不同颜色与标签：古典是奶白标 + 黑胶，爵士是橙标 + 墨绿胶，民俗是墨绿标 + 墨绿胶。
- 唱片以 33⅓ 转/分的视觉速度旋转；切换唱片时有抬起、闪换、落针的过渡。`prefers-reduced-motion` 下会关闭装饰性动画。
- 响应式：桌面为左侧控台 + 右侧唱片盘；窄屏从唱片盘开始，按“唱片盘 → 控制 → 曲目卡 → 唱片架”的顺序排布。
- 已接入 Media Session API，系统媒体键可以播放 / 暂停。
- 播放时 `audio.volume` 固定为 1，音频以满电平交给操作系统；最终音量始终由电脑或手机的外部音量控制决定。



## 来源

- 电台官网：<http://publicdomainradio.org/>
- 原始介绍：<https://www.appinn.com/public-domain-radio/>
