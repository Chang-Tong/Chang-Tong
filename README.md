# Chang-Tong

我做大数据系统和机器学习基础设施，也创办了一个面向购房者的房产数据产品。

## 从 ClickHouse 到分布式训练

我经常处理两个问题。查询只需要判断一条记录是否属于某个集合，能不能少做一次大表关联？训练任务能不能在第一批数据到达时就开始处理？

- **ClickHouse 查询优化**　对只需要判断成员关系的查询，先把 ID 聚合成位图，再用 `bitmapContains` 判断归属。涉及右表字段或重复匹配的查询保留关联语义。
- **[ray-clickhouse](https://github.com/Chang-Tong/ray-clickhouse)**　沿用 Ray Data 的查询规划，按 HTTP 数据流逐批交付 Arrow 数据，避免单个读取任务先把全部结果装进内存。
- **[Tributo](https://github.com/Chang-Tong/Tributo)**　参与基于 Ray 的分布式中间件研发，把数据读取、分布式训练和批量推理接入统一的任务入口。这里是我的开发分支，原仓库见 [jiangxt2/Tributo](https://github.com/jiangxt2/Tributo)。

我也参与了 [Ray 的 HiveServer2 集成测试改进](https://github.com/ray-project/ray/pull/67144)，让相关测试在代码合并前运行。

## 房产数据产品

作为创始人，我从购房者看房时常问的三个问题出发，开发了微信小程序，整合公开网签和土地成交信息，并制作楼栋采光分析。

| 购房者的问题 | 产品提供的依据 |
| --- | --- |
| 同一楼盘近期成交价怎么变了？ | 按时间对照网签价格和成交套数 |
| 周边还会有哪些新项目？ | 追踪附近住宅用地的成交情况 |
| 冬天哪栋楼更容易被遮挡？ | 在同一日期和时段对照楼栋阴影变化 |
