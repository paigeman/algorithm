---
aliases: ["倍增", "Binary Lifting", "LCA", "RMQ", "ST 表"]
用途: 模板
cssclasses: ["algo-guide"]
---

# 查询第 13 个祖先，要沿父指针走 13 次吗？

[[树与图|← 树与图]]　/　[[并查集与岛屿计数|并查集与岛屿计数 →]]

## 先跳 8，再跳 4 和 1

`up[j][v]` 表示从 v 往上跳 $2^j$ 次到哪。上一层记录一半距离，查两次就得到下一层。根的父亲用 -1 表示，必须在索引前截住，否则 Python 会把 -1 当成最后一项。

```python
def ancestors(parent):
    up = [list(parent)]
    for j in range(1, len(parent).bit_length()):
        prev = up[-1]
        up.append([prev[x] if x != -1 else -1 for x in prev])
    def query(v, k):
        if k >= len(parent):
            return -1
        while k and v != -1:
            bit = k & -k
            v = up[bit.bit_length()-1][v]
            k -= bit
        return v
    return query
```

`ancestors([-1,0,0,1,1,2,2])(5,2)` 预期为 0。预处理时间和空间都是 $O(n\log n)$，每次查询 $O(\log n)$。对应力扣 1483 和 `KthAncestorOfATreeNodeMain.java`。

## 换一种查询

- 最近公共祖先（LCA）先把较深节点升到同一深度。若两点不同，从大步到小步尝试同步上跳，只在祖先不同且存在时跳。最后二者的父节点就是答案。
- 静态区间最值（RMQ）用稀疏表存长度为二次幂的区间最值。查询时取能盖住区间的两个等长块，允许重叠，因为重复取最值无影响。区间求和不能这样算，见[[一维与二维前缀和]]。

> [!example]- 倍增 · 含批注原页
>
> ![[倍增与第 k 个祖先·093-01.png]]
>
> ![[倍增与第 k 个祖先·093-02.png]]
>
> ![[倍增与第 k 个祖先·093-03.png]]
