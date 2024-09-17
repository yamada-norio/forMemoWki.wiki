# AtCoder用メモ

> 引用

1. 番号付きリスト
1. 番号付きリスト
1. 番号付きリスト
---
1. 番号付きリスト
1. 番号付きリスト
1. 番号付きリスト

``


```python
# 累積和を求める
pre = [0] * (N + 1) # 累積和は0スタートで+1しないと数が足らない
for i in range(1, N + 1):
    pre[i] = pre[i - 1] + A[i - 1]

# クエリ日付の二次元リストを作る
p = []
for j in range(Q):
    temp = list(map(int, input().split()))
    p.append(temp)

# 累積和の差分を求める
for k in p:
    result = pre[k[1]] - pre[k[0] - 1]
    print(result)


```
