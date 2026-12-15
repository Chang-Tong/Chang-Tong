# Chang-Tong

**[打开我的网页版 Profile ↗](https://chang-tong.github.io/)**　·　[访问揽京数据](https://lanjinginsight.cn/)

我是 AI 基础设施工程师，也是揽京数据创始人。

## 揽京数据

我把售楼处的推广名与备案名、预售证关联起来，让购房者从一个楼盘简称出发，在网站和微信小程序里找到对应项目，比较签约进度和冬季采光。

- [楼盘筛选与对比](https://lanjinginsight.cn/data)　覆盖 83 个板块、692 个楼盘，其中期房 121 个、现房 571 个。期房看累计签约，现房看剩余房源。
- [土地观察](https://lanjinginsight.cn/land-auction)　按地块和竞得主体追踪 82 笔住宅用地成交，查阅规划、交通与噪声要求。
- **经纪人工作台**　支持授权用户按房号查询、查看楼栋销控和导出脱敏对比图。
- [MCP 开放平台](https://lanjinginsight.cn/mcp)　提供 20 个工具，开通后可让 AI 助手查询楼盘、网签、采光、通勤及土地信息。

网签和土地统计截至 2026-12-13，工具数核于 2026-12-15。

## 从 ClickHouse 到分布式训练

我经常处理两个问题。查询只需要判断一条记录是否属于某个集合，能不能少做一次大表关联？训练任务能不能在第一批数据到达时就开始处理？

- **ClickHouse 查询优化**　对只需要判断成员关系的查询，先把 ID 聚合成位图，再用 `bitmapContains` 判断归属。涉及右表字段或重复匹配的查询保留关联语义。
- **[ray-clickhouse](https://github.com/Chang-Tong/ray-clickhouse)**　沿用 Ray Data 的查询规划，按 HTTP 数据流逐批交付 Arrow 数据，避免单个读取任务先把全部结果装进内存。
- **[Tributo](https://github.com/Chang-Tong/Tributo)**　参与基于 Ray 的分布式中间件研发，把数据读取、分布式训练和批量推理接入统一的任务入口。这里是我的开发分支，原仓库见 [jiangxt2/Tributo](https://github.com/jiangxt2/Tributo)。

我也参与了 [Ray 的 HiveServer2 集成测试改进](https://github.com/ray-project/ray/pull/67144)，让相关测试在代码合并前运行。

