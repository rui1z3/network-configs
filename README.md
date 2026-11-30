# Quantumult X 个人配置

基于 [@ddgksf2013 的墨鱼自用配置](https://ddgksf2013.top/Profile/QuantumultX.conf)。去广告、重写和其他远程资源继续按各自的刷新间隔更新。

## 导入

在圈叉的「配置文件 → 下载」粘贴 [主配置 Raw 链接](https://raw.githubusercontent.com/rui1z3/quantumult-x-config/main/QuantumultX.conf)。重新下载整份配置会覆盖现有配置，先导出备份。节点订阅和 MITM 证书在本机添加。开启「规则分流」。

## 策略

| 策略 | 选择方式 |
| --- | --- |
| 日本、美国、台湾、香港、狮城 | 地区内自动测速优选，检测间隔 10 分钟，闲置时不测 |
| 全局「自动选择」 | 自动测速优选，检测间隔 20 分钟，闲置时不测 |
| Google Drive | 从所有节点手动选一个。分流覆盖 Drive 专用域名 |
| 通用 AI | 手动选出口，默认跟随「全球加速」 |
| Google AI、Claude | 各自手动选出口，默认跟随「通用 AI」。可分别选地区、PROXY 或对应的故障转移组 |

普通 Google 搜索走全球加速，YouTube 走国际媒体。需要临时指定一个具体节点时，可在相应策略选 PROXY，再在内置 PROXY 里选节点。

## AI 规则和故障转移

Google AI、Claude、通用 AI 直接订阅 [MetaCubeX 的规则](https://github.com/MetaCubeX/meta-rules-dat)，圈叉每 24 小时刷新。Google AI 包含 Gemini、AI Studio、NotebookLM 和 Antigravity。通用 AI 保留 ChatGPT、Grok、Perplexity 等的分流，Google AI 和 Claude 使用各自的规则。

故障转移需要先准备已验证可用的节点。可在本机给候选节点名加 `[AI]`（两个服务共用）、`[Gemini]` 或 `[Google AI]`（Google AI）、`[Claude]`（Claude）。然后在对应的服务策略选「故障转移」。圈叉按候选顺序选择第一个通过节点连通性检测的节点。遇到服务地区限制时，可手动切换出口。

## 更新

AI 和 TikTok 的域名列表按 24 小时刷新。策略组、订阅地址、测速参数或图标变动时，用同一条 Raw 链接重新下载主配置。

策略图标取自 [fmz200](https://github.com/fmz200/wool_scripts) 和 [lige47](https://github.com/lige47/lige_icon)。
