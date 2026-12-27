---
aliases: ["kmp", "KMP", "nextval", "部分匹配表", "Knuth-Morris-Pratt"]
用途: 模板
cssclasses: ["algo-guide"]
---

# 已经匹配的字符里，哪些可以留给下一轮？

[[字符串与自动机|← 字符串与自动机]]　/　[[字典树与前缀检索|字典树与前缀检索 →]]

## 主串停在失配处

模式串 `abcac` 各前缀的最长相等真前后缀长度（PM）依次为 `0,0,0,1,0`。第 5 位失配时已经读过 `abca`，末尾的 `a` 就是下一次可用的开头。主串指针 i 不动，模式指针 j 从 5 回退到 2。

手稿的 `next[1]=0` 表示连第一个字符都不匹配。对 `j>1`，`next[j]` 等于**前 j−1 个字符**的 PM 值加 1。常见 0 起始前缀函数则存长度，不能直接拿表里的位置当长度。

## 按手稿实现首次出现位置

```python
def kmp(text, pattern):
    n, m = len(text), len(pattern)
    if not m:
        return 1
    p, t = ' '+pattern, ' '+text
    nxt = [0]*(m+1)
    j, k = 1, 0
    while j < m:
        if k == 0 or p[j] == p[k]:
            j, k = j+1, k+1
            nxt[j] = k
        else:
            k = nxt[k]
    i = j = 1
    while i <= n and j <= m:
        if j == 0 or t[i] == p[j]:
            i, j = i+1, j+1
        else:
            j = nxt[j]
    return i-m if j > m else 0
```

`kmp('ababcac', 'abcac')` 预期为 3。失败返回 0，空模式这里约定为 1。主串不回退，每次模式回退都消耗之前积累的匹配长度，建表与匹配合起来 $O(m+n)$。示例为对齐手稿复制了两个字符串，直接按 0 起始索引实现只需 $O(m)$ 辅助空间。

## nextval 跳过必然失败的比较

令 `k=next[j]`。如果 `p[j]==p[k]`，刚刚和 `p[j]` 失配的那个字符，换到 `p[k]` 也会失败。直接令 `nextval[j]=nextval[k]`。否则取 k，首项仍是 0。

| j       | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| ------- | --- | --- | --- | --- | --- | --- | --- |
| 模式    | A   | B   | A   | B   | A   | A   | B   |
| next    | 0   | 1   | 1   | 2   | 3   | 4   | 2   |
| nextval | 0   | 1   | 0   | 1   | 0   | 4   | 1   |

- [ ] #待实践 在第 5 位失配时，分别用两张表记录 j 的变化，比较跳过了几次字符比较。

> [!example]- kmp · 手写原页
>
> ![[KMP 的失配回退·047-01.png]]
>
> ![[KMP 的失配回退·047-02.png]]
>
> ![[KMP 的失配回退·047-03.png]]
>
> ![[KMP 的失配回退·047-04.png]]
>
> ![[KMP 的失配回退·047-05.png]]
