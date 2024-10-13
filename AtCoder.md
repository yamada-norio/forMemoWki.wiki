# 典型的な書き方
## 単一行の入力をリストにする
```python
nums = list(map(int, input().split()))
```

## 複数行の入力がある場合
```python
for i in range(a):
    nums = list(map(int, input().split()))
    b.append(nums)＃＃
```

## 2点を斜め移動する
```python
# (a,b)(c,d)を移動する場合
import math
distance = math.aqrt(a - c) ** 2 + (b - d) ** 2
```

```python
for i in range(a):
    nums = list(map(int, input().split()))
    b.append(nums)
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