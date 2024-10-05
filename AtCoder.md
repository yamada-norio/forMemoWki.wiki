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