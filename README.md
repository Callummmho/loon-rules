# Apple 分流规则（Loon）

把 Apple 流量拆开分，不一条规则全包。每个文件一个用途，策略在引用时指定。

| 文件 | 用途 | 建议策略 |
|---|---|---|
| Apple-Update.list | 系统更新检查与下载 | DIRECT |
| AppStore.list | App Store 商店与下载 | DIRECT |
| Siri-Direct.list | 中文 Siri / 定位 | DIRECT |
| Apple-AI.list | Apple Intelligence / PCC | 美区固定节点 |

## 推送到 GitHub 后在 Loon 里引用

把本目录推到你自己的公开仓库后，在 Loon 配置的 `[Remote Rule]` 段加入（把用户名和仓库名换成你的）：

```
https://raw.githubusercontent.com/Callummmho/loon-rules/main/Apple-Update.list, policy=DIRECT, tag=Apple更新, enabled=true
https://raw.githubusercontent.com/Callummmho/loon-rules/main/AppStore.list, policy=DIRECT, tag=AppStore, enabled=true
https://raw.githubusercontent.com/Callummmho/loon-rules/main/Siri-Direct.list, policy=DIRECT, tag=Siri直连, enabled=true
https://raw.githubusercontent.com/Callummmho/loon-rules/main/Apple-AI.list, policy=美国手动策略, tag=AppleAI, enabled=true
```

顺序：这几条要排在通用 Apple 规则、AI 规则和 GEOIP,CN 之前，先匹配先赢。

## 注意

- 仓库只放域名规则。订阅链接、节点凭据、证书材料绝不能进仓库，公开仓库谁都能看。
- Apple-AI 的 PCC 需要 UDP 443。如果主配置有 `disable-udp-ports = 443`，AI 功能会被一起拦掉；要么不用 PCC，要么把 UDP 拦截改成只针对特定域名的 QUIC 规则。
- 改完规则重启 Loon，再去设置里检查更新验证。
