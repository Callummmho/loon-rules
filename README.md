# Apple 分流规则（Loon）

把 Apple 流量拆开分，不一条规则全包。每个文件一个用途，策略在引用时指定。

| 文件 | 用途 | 建议策略 |
|---|---|---|
| Apple-Update.list | 系统更新检查与下载 | DIRECT |
| AppStore.list | App Store 商店与下载 | DIRECT |
| Siri-Direct.list | 中文 Siri / 定位 | DIRECT |
| Apple-AI.list | Apple Intelligence / PCC | 美区固定节点 |

## 在 Loon 里引用

在 Loon 配置的 `[Remote Rule]` 段加入：

```
https://raw.githubusercontent.com/Callummmho/loon-rules/main/Apple-Update.list, policy=DIRECT, tag=Apple更新, enabled=true
https://raw.githubusercontent.com/Callummmho/loon-rules/main/AppStore.list, policy=DIRECT, tag=AppStore, enabled=true
https://raw.githubusercontent.com/Callummmho/loon-rules/main/Siri-Direct.list, policy=DIRECT, tag=Siri直连, enabled=true
https://raw.githubusercontent.com/Callummmho/loon-rules/main/Apple-AI.list, policy=美国手动策略, tag=AppleAI, enabled=true
```

顺序：这几条要排在通用 Apple 规则、AI 规则和 GEOIP,CN 之前，先匹配先赢。

## Muse 定向 QUIC 拦截（本地规则，不走远程）

Muse 长连接需要拦 QUIC 回落 TCP，但全局 `disable-udp-ports = 443` 会连 Apple Intelligence 的 PCC 一起拦掉。解法是只拦 Muse/Meta 域名的 QUIC，放在主配置 `[Rule]` 最前面：

```
AND,((PROTOCOL,QUIC),(DEST-PORT,443),(DOMAIN-SUFFIX,muse.ai)),REJECT
AND,((PROTOCOL,QUIC),(DEST-PORT,443),(DOMAIN-SUFFIX,meta.ai)),REJECT
AND,((PROTOCOL,QUIC),(DEST-PORT,443),(DOMAIN-SUFFIX,meta.com)),REJECT
AND,((PROTOCOL,QUIC),(DEST-PORT,443),(DOMAIN-SUFFIX,facebook.com)),REJECT
AND,((PROTOCOL,QUIC),(DEST-PORT,443),(DOMAIN-SUFFIX,fbcdn.net)),REJECT
```

注意协议写 `QUIC` 不是 `UDP`，Loon 把这类流量识别成 QUIC，写 UDP 匹配不上。

这几条是本地逻辑规则，没有做成远程 list：远程规则文件对 AND 逻辑规则的支持没验证过，不拿能用的配置冒险。换设备或重装时照上面贴回 `[Rule]` 顶部即可。

## 已验证的组合（2026-12-15）

- Muse：定向 QUIC 规则 + 固定手动节点（不走自动测速组），长时间放后台不断连。
- Apple：更新检查、App Store 走 DIRECT 后恢复正常；中文 Siri 直连有回复。
- Apple Intelligence 的 Siri AI 中文目前只有繁体可选，是 Apple 地区限制，不是规则问题。

## 注意

- 仓库只放域名规则。订阅链接、节点凭据、证书材料绝不能进仓库，公开仓库谁都能看。
- 改完规则重启 Loon，再去设置里检查更新验证。
- 这套组合验证通过后，记得在 Loon 里备份一份当前配置，之后改插件、改规则出问题能一键回滚。
