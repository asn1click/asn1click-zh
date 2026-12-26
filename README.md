# asn1click — V2X 消息在线解码与编码

**我们懂 ASN.1。** 粘贴一段 UPER 十六进制，立即看懂消息内容：车速、位置、信号灯何时变绿，全部以真实单位显示。

👉 **中文介绍：https://asn1click.com/zh**
👉 **网页工具：https://tools.asn1click.com**（免费，无需注册）

## 现在就能用：欧洲 C-ITS 消息

进入欧洲市场的车企和供应商，需要按 ETSI 标准收发 V2X 消息。asn1click 支持全部 ETSI C-ITS 消息及其各个版本：

| 消息 | 内容 | 在线解码 |
|---|---|---|
| CAM | 车辆位置、速度、航向 | [解码 CAM](https://asn1click.com/zh/decode/cam) |
| DENM | 道路事件预警（事故、施工、危险） | [解码 DENM](https://asn1click.com/zh/decode/denm) |
| CPM | 传感器感知到的目标 | [解码 CPM](https://asn1click.com/zh/decode/cpm) |
| VAM | 弱势交通参与者（行人、骑行者） | [解码 VAM](https://asn1click.com/zh/decode/vam) |
| MAPEM | 路口与车道拓扑 | [解码 MAPEM](https://asn1click.com/zh/decode/mapem) |
| SPATEM | 信号灯相位与配时 | [解码 SPATEM](https://asn1click.com/zh/decode/spatem) |
| IVIM | 道路标志与限速信息 | [解码 IVIM](https://asn1click.com/zh/decode/ivim) |
| SREM | 优先通行请求 | [解码 SREM](https://asn1click.com/zh/decode/srem) |
| SSEM | 优先通行请求的状态回复 | [解码 SSEM](https://asn1click.com/zh/decode/ssem) |
| RTCMEM | GNSS 差分改正数据 | |

- 解码与编码：UPER、JER（JSON）、XER（XML）
- 直接粘贴抓到的完整数据包：自动剥离以太网、GeoNetworking、IEEE 1609.2 和 BTP 头部，并识别消息类型和版本；也可以打开 .pcap 文件。
- 解码失败时，逐位分析会指出出错的字段。
- 每种类型都与独立实现 asn1tools 逐位比对。
- 也可以上传您自己的 ASN.1 文件。

欧洲 ETSI 与中国 CSAE 53 消息的对比：https://asn1click.com/zh/etsi-csae53

## 计划中：中国标准

- T/CSAE 53 与 YD/T 3709 的应用层消息：BSM、MAP、SPAT、RSI、RSM
- 中文界面

暂无确定日期。可以在 https://asn1click.com/zh 留下邮箱，上线时我们会通知您。

## 三种使用方式

- **网页工具** — 在浏览器里粘贴、解码、编辑：https://tools.asn1click.com
- **REST API** — 从您的代码或测试中调用；提供 Python 客户端（`pip install asn1click`）。
- **MCP** — 让 Claude 等 AI 助手直接读写 V2X 消息：`https://mcp.asn1click.com/mcp`

网页工具目前为英文界面，内置的 Ask AI 可以直接用中文提问。解码和编码时，您的消息内容不会被保存。

## 问题与建议

欢迎在本仓库提交 Issue（中文或英文均可）。

---

由一位从事 V2X 工作十年的工程师开发。服务器位于欧盟。
