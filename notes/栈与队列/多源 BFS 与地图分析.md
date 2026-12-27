---
aliases: ["多源bfs", "地图分析", "超级源点"]
用途: 例题
cssclasses: ["algo-guide"]
---

# 每块海洋离最近的陆地有多远，要从每块海洋各搜一遍吗？

[[栈与队列|← 栈与队列]]　/　[[单调栈与下一个更大值|单调栈与下一个更大值 →]]

## 一次放入全部起点

力扣 1162 要求各海洋格到最近陆地距离中的最大值。想象增加一个虚拟源点，向每块陆地连一条等长的边。跳过这第一步，把所有陆地直接作为距离 0 的起点，后面就是普通的[[按层遍历与统计|按层搜索]]。

```python
from collections import deque

def farthest(grid):
    m, n = len(grid), len(grid[0])
    q = deque((i,j) for i in range(m) for j in range(n) if grid[i][j])
    if not q or len(q) == m*n:
        return -1
    seen, d = set(q), -1
    while q:
        d += 1
        for _ in range(len(q)):
            i, j = q.popleft()
            for x, y in ((i+1,j), (i-1,j), (i,j+1), (i,j-1)):
                if 0 <= x < m and 0 <= y < n and (x,y) not in seen:
                    seen.add((x,y))
                    q.append((x,y))
    return d
```

四角为陆地的 3×3 地图，中心最后出队，预期距离 2。入队就标记，每格最多进队一次。无障碍四邻域下与[[曼哈顿距离与切比雪夫距离|曼哈顿距离]]一致。全海或全陆都返回 -1。

> [!example]- 多源bfs · 原页图文
>
> ![[多源 BFS 与地图分析·091-01.png]]
>
> ![[多源 BFS 与地图分析·091-02.png]]
>
> ![[多源 BFS 与地图分析·091-03.png]]
>
> ![[多源 BFS 与地图分析·091-04.png]]
