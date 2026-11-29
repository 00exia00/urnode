# 2026年11月29日07时08分 免费节点订阅说明

## 本次发布状态

本轮目标日期：2026-11-29。保留旧版的格式未在本轮重新验证。

| 格式 | 状态 | 文件日期 | 订阅 |
| --- | --- | --- | --- |
| Clash | 本轮更新 | 2026-11-29 | [clash-merged-20261129.yaml](clash-merged-20261129.yaml) |
| V2Ray | 本轮更新 | 2026-11-29 | [v2ray-merged-20261129.txt](v2ray-merged-20261129.txt) |
| Sing-box | 本轮更新 | 2026-11-29 | [sing-box-20261129.json](sing-box-20261129.json) |

各格式本轮结果与失败原因：[检测报告](availability-20261129.json)。


本目录中的配置整理自公开节点页面。

文件已于 2026年11月29日07时08分 下载、合并和校验。它们是当天的静态快照，不会自动更新。

## AI 中转站推荐

[**Krill**](https://www.krill-ai.net/register?invite=01DNZVB0RF) 是一个 AI API 中转服务，适合需要稳定调用多模型接口、降低直连波动、统一管理额度和密钥的使用场景。服务侧重高可用接入、快速响应和便捷配置，新用户可通过注册地址了解试用与套餐信息。最低0.1倍率，大促期间折上折。grok0.001倍率。

网站注册地址：[**Krill**](https://www.krill-ai.net/register?invite=01DNZVB0RF)

说明：以上链接包含邀请参数，请按需自行判断是否使用。

## 文件说明

### `clash-merged-20261129.yaml`

- 适用于使用 Clash Meta（Mihomo）内核的客户端，例如 Clash Verge Rev。
- 尝试合并页面上的 Clash 订阅链接 0-4；无法下载或解析的附加源会被跳过并记录在文件头部。
- 可用性测试后保留 103 条节点。
- 已处理节点重名、下载来源后缀和已知内核兼容性问题。
- YAML 结构、节点名称唯一性和策略组引用均已校验。

导入方式：在 Clash Verge Rev 中打开“订阅”或“配置”页面，选择导入本地配置，然后选择此 YAML 文件。

### `v2ray-merged-20261129.txt`

- 适用于支持标准 V2Ray Base64 订阅格式的客户端。
- 尝试合并页面上的 V2Ray 订阅链接 0-4；无法下载、格式无效或不含节点的来源会被跳过并记录警告。
- 合并去重并完成可用性测试后保留 1309 条节点。
- 文件内容为 Base64 编码的节点 URI 列表。
- 已校验 Base64 可正常解码。

导入方式：如果客户端支持从文件导入订阅，可直接选择此 TXT 文件；如果客户端只接受订阅网址，需要先将该文件托管到可访问的 HTTPS 地址，再填入文件链接。

### `sing-box-20261129.json`

- 适用于 Sing-box 客户端。
- 页面当天只提供了一份 Sing-box 配置，因此没有执行多文件合并。
- 可用性测试后配置包含 23 个代理节点（另保留必要的策略出站）。
- JSON 语法和主要结构已校验。

导入方式：备份现有配置后，将此文件作为 Sing-box 配置导入；不同客户端的图形界面和配置目录可能不同，请以对应客户端文档为准。

## 客户端工具

| 工具 | Windows | macOS | Android | iOS | 备注 |
| --- | --- | --- | --- | --- | --- |
| V2Ray | [V2rayN](https://github.com/2dust/v2rayN/releases) | [V2rayU](https://github.com/yanue/V2rayU/releases)<br>[V2rayX](https://github.com/Cenmrev/V2RayX/releases) | [V2rayNG](https://github.com/2dust/v2rayNG/releases)<br>[Actinium](https://github.com/V2Ray-Android/Actinium/releases)<br>[BifrostV](https://play.google.com/store/apps/details?id=com.github.dawndiy.bifrostv) | [Kitsunebi](https://apps.apple.com/us/app/kitsunebi-proxy-utility/id1446584073) | [官网](https://www.v2ray.com/) |
| Sing-box | [sing-box](https://github.com/SagerNet/sing-box/releases) | [SFM](https://sing-box.sagernet.org/clients/apple/) | [SFA](https://sing-box.sagernet.org/clients/android/) | [SFI](https://sing-box.sagernet.org/clients/apple/) | Windows 客户端可在 sing-box Releases 下载；iOS/macOS 可能需要非中国大陆 Apple 账号或 TestFlight |
| Clash | [**Clash Verge Rev**](https://github.com/clash-verge-rev/clash-verge-rev/releases)<br>[**Clash**](https://github.com/Fndroid/clash_for_windows_pkg/releases)<br>[ClashDotNet](https://github.com/ClashDotNetFramework/ClashDotNetFramework/releases)<br>[Clashy](https://github.com/SpongeNobody/Clashy/releases)<br>[ClashXW](https://github.com/ysc3839/ClashXW/releases)<br>[ClashMini](https://github.com/MetaCubeX/Clash.Mini/releases) | [**Clash Verge Rev**](https://github.com/clash-verge-rev/clash-verge-rev/releases)<br>[**ClashX Pro**](https://install.appcenter.ms/users/clashx/apps/clashx-pro/distribution_groups/public)<br>[**ClashX**](https://github.com/yichengchen/clashX/releases)<br>[Clashy](https://github.com/SpongeNobody/Clashy/releases) | [Clash](https://github.com/Kr328/ClashForAndroid/releases)<br>[**ClashR**](https://github.com/BROBIRD/ClashForAndroid/releases) |  | [Clash Verge Rev 官网](https://www.clashverge.dev/)<br>[ClashR 文档](https://docs.cfw.lbyczf.com/) |

## 使用提示

- 免费公开节点通常存在失效快、速度波动大、连接不稳定等情况，节点数量不代表实际可用数量。
- 建议导入后先运行延迟测试，并删除长期不可用的节点。
- 不要通过来源不明的免费节点传输密码、支付信息、私密文件或其他敏感数据。
- 部分协议或字段需要较新的客户端内核；如果导入失败，请先更新 Clash Meta、V2Ray 或 Sing-box 客户端。
- 使用前请了解并遵守所在地法律法规及所访问服务的使用条款。

## 免责声明

本目录内容仅用于技术研究、配置格式学习和客户端兼容性测试，不提供任何可用性、稳定性、速度或安全性保证。公开节点可能由第三方维护，存在失效、劫持、记录流量、泄露信息等风险；使用者应自行判断并承担全部后果。

请勿将本项目内容用于违反当地法律法规、服务条款或侵犯他人权益的用途。因使用、复制、分发或修改本目录内容造成的任何问题，维护者不承担责任。

## 开源说明

本目录中的整理脚本和说明文档采用 MIT License，可用于学习、研究和二次整理。若进行公开分发，请保留必要的说明、免责声明和来源性质描述，并避免加入个人隐私信息、账号凭据、访问令牌或其他敏感内容。

节点配置来自公开网络页面，版权、商标和服务条款归原作者或对应服务方所有；第三方客户端名称和链接仅作兼容性参考，不代表与相关项目存在从属、授权或背书关系。

## 可用性测试

本轮发布的节点已于 2026-11-29 15:08 CST 通过对应代理内核实际访问 `https://cp.cloudflare.com/generate_204`。连通性检查仅保留至少一次测试成功的节点；测试失败、超时、格式不受支持及指向非公网地址的节点均已移除。Clash 节点还需通过下述五来源 TCP 筛选才进入发布文件。

- Clash：原始 2177，可测试 2165，通过 103
- V2Ray：原始 2110，可转换测试 2079，通过 1309
- Sing-box：原始 30，可测试 30，通过 23

测试结果只代表生成时从 GitHub Actions 运行环境访问成功，免费节点仍可能随后失效、限速或因使用者所在网络不同而无法连接。

### Clash 五来源 TCP 筛选

实际代理连通性检查后，对剩余全部 Clash 节点按服务器地址和端口去重，轮流分配给 ping.pe、阿里云、BOCE、ping.sx 和 ITDOG，总并发 10 路。任一探针明确不通即立即舍弃，不等待收齐，也不再换源；尚无明确失败但结果不完整时换源复测。只有完整通过的节点才进入下载测速和发布，最终未确认的节点也已移除。延迟不参与筛选或排序。

- 代理连通性通过 1285 个节点；TCP 通过 103、失败 1182、未确认 0。
- 逐探针结果与换源记录：[tcp-screening-20261129.json](tcp-screening-20261129.json)。

### 下载测速

仅对代理连通性和五来源 TCP 筛选均通过的 Clash 节点实际下载 `https://speed.cloudflare.com/__down?bytes=2097152`，每节点最多 2 MiB、5 秒，并发 8 路。速率按下载字节数除以请求总耗时计算，包含连接和 TLS 握手时间；达到时间上限但收到数据的样本标为 partial。测速失败会单独记录，不影响已经通过的连通性结果。Clash 节点名称添加 `[12.34 Mbps]` 形式的实测速度前缀；没有有效下载样本时标为 `[测速失败]`。V2Ray 和 Sing-box 仅检查连通性，保留原节点名。

- Clash：测速成功 92/103，最高 32.75 Mbps。

每节点的速度、下载字节数、耗时和状态见同目录 `availability-*.json` 的 `speed_test.results.clash`。`node_index` 从 1 开始，对应发布文件的 Clash proxies 顺序。Mbps 为兆比特/秒（除以 8 得 MB/s）。小样本与并发、测试机网络会影响结果，不能代表使用者所在地的持续下载速度。
