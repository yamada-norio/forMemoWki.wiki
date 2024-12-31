# 典型的な書き方

## 配列の中身をカウントして辞書形式で出力する。
```python
import numpy as np

lst = [2, 2, 4, 3, 4, 1, 2, 4, 5, 5, 4, 4, 2, 1, 3, 2, 2, 4, 5, 1]
uniq, count = np.unique(lst, return_counts=True)
count_dict = dict(zip(uniq, count))

# 普通の辞書と同じように扱える
for key, value in count_dict.items():
    print(key, value)

# 中の値をnp.int64形式→intに変える
count_dict = {int(key): int(value) for key, value in zip(uniq, count)}

# 変えても扱いはあんまりかわんない
for key, value in count_dict.items():
    print(key, value)


```

## 以上以下、条件指定して、indexを返す
```python
import numpy as np
lst = list(range(1,10))
print(lst)
# [1, 2, 3, 4, 5, 6, 7, 8, 9]
lst = np.array(lst)
condition = lst > 5
idx = np.where(condition)[0][0]
print(idx)
# 5
```


## 二次元配列をzipする書き方
```python
a = [x for x in zip(*lst_sorted)]
```


## 二次元配列の、要素のN番目の要素で並び替える
```python
li = [[1,4,3],[2,3,4],[3,4,5],[4,5,6],[2,3,4],[1,5,3],[2,3,4],[5,6,7]]
li = sorted(li, reverse=False, key=lambda x: x[0])  #[1]に注目してソート
print(li)


```


## 単一行の入力をリストにする
```python
nums = list(map(int, input().split()))
```

## 複数行の入力がある場合
```python
for i in range(a):
    nums = list(map(int, input().split()))
    b.append(nums)
```


## 2点を斜め移動する
```python
# (a,b)(c,d)を移動する場合
import math

a = 0
b = 0
c = 20
d = 50

distance = math.sqrt((a - c) ** 2 + (b - d) ** 2)
print(distance)


```


## 累積和
```python
lst = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
ruisekiwa = [0] * (10 + 1)

for i in range(1, 10 + 1):
    ruisekiwa[i] = lst[i - 1] + ruisekiwa[i - 1]
    print(ruisekiwa)
```




# AtCoder Beginner Contest 374

```python
import sys

N = 20
INF = int(2e9)

def main():
    n = int(input())
    a = list(map(int, input().split()))
    
    ss = sum(a)
    ans = INF
    
    for i in range(1 << n):
        s = 0
        for j in range(n):
            if i & (1 << j):
                s += a[j]
        ans = min(ans, max(s, ss - s))
    
    print(ans)

if __name__ == "__main__":
    main()
```