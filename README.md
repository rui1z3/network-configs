# Quantumult X 个人配置

基于 [@ddgksf2013 的墨鱼自用配置](https://ddgksf2013.top/Profile/QuantumultX.conf)。去广告、重写和其他远程资源直接引用上游地址，继续按各自的刷新间隔更新。

## 导入

在圈叉的「配置文件 → 下载」粘贴 [主配置 Raw 链接](https://raw.githubusercontent.com/rui1z3/quantumult-x-config/main/QuantumultX.conf)。已有配置先导出备份，重新下载整份配置会覆盖现有配置。节点订阅和 MITM 证书只在本机添加。

使用「规则分流」模式。普通 Google 搜索经「全球加速」，YouTube 经「国际媒体」。Google AI 覆盖 Gemini、AI Studio、Gemini API 和 NotebookLM。Google AI、Claude 和 TikTok 可分别在策略页切换，未单独指定时跟随 AI 或全球加速策略。墨鱼的综合 AI 列表继续更新，过滤了容易误分普通 Google 服务的共享域名。

## AI 故障转移

导入后，默认沿用「AI」的出口。先分别验证几个节点的服务可用性，再在本机为候选节点添加名称标记。两组通用用 `[AI]`，Google AI 专用用 `[Gemini]` 或 `[Google AI]`，Claude 专用用 `[Claude]`。然后在对应服务策略选中「故障转移」。候选组未配置时先使用「AI」或手动选地区。

圈叉在候选节点里按顺序选择可用节点，检测目标是配置里的节点测试地址。目标服务报地区限制时，可手动切换出口。日常延迟组使用 20 分钟检测间隔，不开启闲置检测。

## 更新

`rules/` 中的服务列表由圈叉按 24 小时刷新。域名调整可以单独更新列表。策略组结构、订阅地址或 DNS 有变化时，需要重新下载整份主配置。
