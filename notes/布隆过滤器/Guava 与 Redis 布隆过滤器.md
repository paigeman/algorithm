---
aliases: ["Guava", "Redis", "RBloomFilter", "Redisson", "Guava BloomFilter"]
用途: 例题
cssclasses: ["algo-guide"]
---

# 成员信息只在当前进程使用，还是要让多台机器共享？

[[布隆过滤器|← 布隆过滤器]]

## 进程内的 Guava

`bloom-filter/bloom-filter-in-guava` 的 `BloomFilterExample.java` 用整数 Funnel、预计 1,500 次插入、目标误报率 0.01 创建过滤器。先查 1 和 2，再插入这两个值后重查，空过滤器示例的预期输出依次为 `false, false, true, true`。

`mightContain` 为真仍需核实，见[[布隆过滤器的假正率]]。这个示例使用本地对象，各进程不会自动共享。若原容量明显不足，通常要规划新过滤器和数据重建，旧位图无法还原原始键。

## 通过 Redisson 共享

原页写着「参考 Redis 部分」。仓库对应示例在 `bloom-filter/bloom-filter-in-redisson` 的 `Example.java`，通过 `getBloomFilter` 获取命名过滤器，`tryInit(1000, 0.01)` 尝试初始化。加入两个字符串再查，已加入者应命中，未加入者仍有可能误报。

这个示例会写入 Redis。复现时用隔离实例和新的测试名称，确认初始化结果，结束后关闭客户端。复用已有名称时，数据和参数可能来自之前的运行。

> [!example]- Guava · 原页图文
>
> ![[Guava 与 Redis 布隆过滤器·101-01.png]]
>
> ![[Guava 与 Redis 布隆过滤器·101-02.png]]
