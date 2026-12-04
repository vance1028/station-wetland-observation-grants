# 湿地声学记录的离线授权和分级签收

台架由合成探头和区站组成。坐标为整数台架格，声音内容仅为虚拟计数。 所有设备标识、测量、时标和运行记录均为合成台架资料。

## 读取和验证来件

使用 Node.js 24.22.2 和随发行版提供的 npm。依赖只使用 Node.js 标准库，无需构建或访问外网。

```sh
npm ci --offline --no-audit --no-fund
npm test
npm start
```

`npm run --silent capture` 可逐行向标准输出重送原始来件。该入口只读取台架资料。

## 台架格式

`fixtures/frames.ndjson` 使用 UTF-8，每行一个 JSON 对象。外层 id 是采集来件的标识，source 表示原始报告方，kind 是来件类别，at 按台架接收顺序记录时间，data 是原始业务字段。没有另行注明单位时，at 使用毫秒。设备产生时间和送达时间分别记录。

坐标没有现实地理含义。网格编号是整数 x、y 分别除以 side 后向下取整的格号。slot 是 captureMs 按 gridSlotMs 对齐的起始时刻，视图中可交付的字段在 catalog.json。

policy 与 grant 是可信中心的本地来件，包含版本或可核实的授权号。有效期和采集范围均左闭右开。grant 明示它授权的区站、核查单及可用精确资料毫秒数。catalog.json 的 caseAllowances 给出整单上限。handover 为核查组的接力申请，不表示上一站已经交回额度。

clip 的 captureMs 是触发采集的索引时刻，exactTrackMs 是关联的连续声段长度，at 是台架收到索引的时刻。claim 的 request 是同一个业务申请标识。签收证据来自实际可读交付，生成资料草稿不代表已开放读。

台架角色分别为保护员、核查组及统计组。所有逻辑时刻使用同一合成基准，站点不存在真实野外敏感位置。
