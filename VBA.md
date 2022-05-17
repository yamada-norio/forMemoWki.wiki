## 分岐

### IF
```
If char < 0 Then
Else
End If
```

### case
```
num as Long

Select Case num
    Case 1
        Debug.Print "numは1"
    Case 2
        Debug.Print "numは2"
    Case Else
        Debug.Print "numはその他"
End Select
```

### 繰り返し
#### for 

```
For i = 0 To 10


Next i
```


## 配列

### 宣言

```
# 基本
Dim a(8) As String 

# これは怒られる
youso as Long
youso = 8
Dim a(youso) As String 

# だからこう書く
youso as Long
youso = 8
Dim a() As String 
ReDim a(youso)
```

## 変数
```
Dim baseSheet As Worksheet
Dim targetSheet As Worksheet

Set baseSheet = Worksheets("sheet1")
Set targetSheet = Worksheets("sheet2")
```

### 関数
```
Function funcName(yousoNum As Long, lineNumber As Long)
call funcName(1,2)
```



### その他
```
Cells(行,列)

```

