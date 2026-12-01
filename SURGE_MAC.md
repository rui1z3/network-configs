# Surge Mac 精简分流版

适用 Surge Mac 6.12 或更新版本。主配置在本机编辑，机场节点和远程规则可以独立更新。

## 安装

1. 从仓库下载 [Surge-Mac.conf](https://raw.githubusercontent.com/rui1z3/quantumult-x-config/refs/heads/main/Surge-Mac.conf) 到 Mac。
2. 用文本编辑器打开，搜索 `https://example.invalid/surge-nodes.conf`，替换为你的 **Surge 格式机场订阅**，保存为纯文本 `.conf`。只填 `[Proxy Group]` 下 `PROXY` 的这一处。订阅网址留在本机。
3. 把这个文件放进 Surge 的本地配置目录，在 Surge Mac 的配置列表里选中它。配置列表可以打开配置目录。也可以在 Surge 里创建本地配置、用文本模式把修改后的内容粘进去并保存。
4. 在策略组里打开 `PROXY`，确认能看到实际节点，再检查常用地区组和 Claude 是否出现候选。使用规则模式运行。

如果机场返回完整 Surge 配置，Surge Mac 6.12 起会从订阅中读取 `[Proxy]`。如果机场返回 Surge 节点列表，也可以用同一个入口。详见 [Surge 的外部节点文档](https://manual.nssurge.com/policy-groups/policy-including.html)。

## 策略

- **自动选择、港／台／日／新／美**使用 Smart。节点按名称筛选。地区组为空时，先检查机场节点名是否带有地区。Smart 的探测由 Surge 自己管理，间隔为 5 分钟。
- **AI、Google AI**手动选地区，再由该地区的 Smart 组选节点；也可以手动选 `PROXY` 或 `DIRECT`。
- **Claude**直接手动选台湾、日本、狮城、美国的具体节点，最后还可以选直连。
- **Google Drive**手动选具体节点。**全球加速、国际媒体、哔哩哔哩、TikTok、苹果服务、兜底分流**在菜单里选线路。
- Spotify 随通用流媒体规则分流。微信和国内 IP 直连。Google Voice 和 GitHub 使用美国节点，GitHub Copilot 使用通用 AI 策略。

## 更新和分流顺序

本地 `[Proxy Group]` 可以直接改。节点通过 `policy-path` 刷新，外部规则列表通过 `RULE-SET` 刷新。要采用仓库发布的主配置改动，可以对比后合并到本地文件。

Google Drive、Google AI 和 Claude 的专用域名规则位于宽泛规则之前。Google AI 额外覆盖 Antigravity 和 Cloud Code 的核心端点。Google 通用登录和搜索仍按全球加速匹配。远程规则来自 blackmatrix7、Sukka、ddgksf2013、RuleGo 和 GetSomeFries；TikTok 和部分 AI 端点的补充规则写在主配置里。
