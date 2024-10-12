## all()
```python
a = all(a % 2 == 0 for a in A)
```

## リスト内包表記

### 基本形
```python
i for in range(10) if i % 2 == 1
```

```python
A = [x /2 for x in A if x % 2 == 0]

# リスト内包表記
a = [i for i in range(10) if i % 2 == 1]
print(a)  # [1, 3, 5, 7, 9]（すでに全て生成されているリスト）

# ジェネレータ式
a = (i for i in range(10) if i % 2 == 1)
print(a)  # <generator object <genexpr> at 0x...>（ジェネレータオブジェクト）
print(list(a))  # [1, 3, 5, 7, 9]（ループやlist()で要素を取得）
print(list(a))  # [] （一度使うと空になる）
```


### 応用

## AtCoder用メモ

### 累積和

```python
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

```python
# 横5 x 縦10の配列を作る
lists = [[0] * 5 for i in range(10)] # ただし件数増えるとめちゃくちゃ遅い
schedules = np.zeros((5, 10), dtype=int).tolist() # ただし件数増えるとめちゃくちゃメモリ使う
```
