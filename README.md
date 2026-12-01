# Quantumult X Configuration

Routing policies and remote rules for Quantumult X, based on [the Cuttlefish profile by ddgksf2013](https://ddgksf2013.top/Profile/QuantumultX.conf).

Surge Mac 用户见 [精简分流版安装说明](SURGE_MAC.md)。

## 快速导入

[打开 Raw 配置](https://raw.githubusercontent.com/rui1z3/quantumult-x-config/refs/heads/main/QuantumultX.conf)

```text
https://raw.githubusercontent.com/rui1z3/quantumult-x-config/refs/heads/main/QuantumultX.conf
```

1. 用代码框右上角的复制按钮复制地址。已有配置先导出备份，重新下载会覆盖现有配置。
2. 打开 **Quantumult X → 配置文件 → 下载**，粘贴地址并确认。
3. 在「节点订阅」添加自己的节点链接，再切到「规则分流」。如需使用依赖 MITM 的重写，在本机设置证书。

## 策略

| 策略 | 选择方式 |
| --- | --- |
| 香港、台湾、日本、狮城、美国 | 地区内自动测速优选，检测间隔 10 分钟，闲置时不测 |
| 全局「自动选择」 | 自动测速优选，检测间隔 20 分钟，闲置时不测 |
| Google Drive | 从所有节点手动选一个。分流覆盖 Drive 专用域名 |
| AI | 手动选台湾、日本、狮城、美国或香港，地区内自动优选 |
| Google AI | 手动选台湾、日本、狮城、美国或香港，地区内每 10 分钟测速优选，闲置时不测 |
| Claude | 手动选台湾、日本、狮城或美国，地区内自动优选 |

普通 Google 搜索走全球加速，YouTube 走国际媒体。AI、Google AI 和 Claude 都可以选 `PROXY`，使用内置 `PROXY` 里选定的节点。Claude 和 TikTok 的地区选项为台湾、日本、狮城、美国。TikTok 和兜底分流首选项为「自动选择」。声田音乐首选项为美国，倒数第二项为「自动选择」，与国际媒体一样在最后提供「直连（DIRECT）」。

## AI 规则

Google AI、Claude、AI 直接订阅 [MetaCubeX 的规则](https://github.com/MetaCubeX/meta-rules-dat)，Quantumult X 每 24 小时刷新。Google AI 包含 Gemini、AI Studio、NotebookLM 和 Antigravity。AI 保留 ChatGPT、Grok、Perplexity 等的分流，Google AI 和 Claude 使用各自的规则。

Google AI 选择地区时使用对应的自动测速组。各项 Google 服务能否使用仍取决于节点的出口和服务支持情况。

## 更新

AI 和 TikTok 的域名列表按 24 小时刷新。策略组、测速参数或图标变动时，先备份本机配置和节点订阅，再用上面的 Raw 链接在「配置文件 → 下载」重新下载主配置。更新远程资源只刷新对应的规则、节点或重写。

AI 使用自制黑色字标。其他策略图标来自 [fmz200](https://github.com/fmz200/wool_scripts)、[lige47](https://github.com/lige47/lige_icon) 和 [Qure](https://github.com/Koolson/Qure)。「国际媒体」和「全球加速」分别使用 Google Material Symbols 和 Microsoft Fluent UI System Icons，见 [第三方图标许可](THIRD_PARTY_ICON_NOTICES.txt)。
