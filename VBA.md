## 分岐

### IF
```vba
If char < 0 Then
Else
End If
```

### case
```vba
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

```vba
For i = 0 To 10


Next i
```


## 配列

### 宣言

```vba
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
```vba
Dim baseSheet As Worksheet
Dim targetSheet As Worksheet

Set baseSheet = Worksheets("sheet1")
Set targetSheet = Worksheets("sheet2")
```

### 関数
```vba
Function funcName(yousoNum As Long, lineNumber As Long)
call funcName(1,2)
```



### その他
```vba
Cells(行,列)

```

### VBAからps1実行して任意の値を返す。
```vba
'変数の宣言を必須
Option Explicit

Sub sample()
    
    Const START_ROW As Long = 2
    
    Dim psFile As String
    Dim psCommand As String
    Dim wsh As Object
    Dim execObj As Object
    Dim psCommandResult As String
    
    '実行するPower Shellのコマンドレットを指定
    psCommand = "(Invoke-WebRequest -Uri 'https://www.yahoo.co.jp/').StatusCode"
    psFile = "C:\Temp\test.ps1"

    Set wsh = CreateObject("WScript.Shell")
    
    'Power Shellのコマンドレットを実行
    'Set execObj = wsh.exec("powershell -NoProfile -ExecutionPolicy Unrestricted " & psCommand)
    'Set execObj = wsh.exec("powershell -NoProfile -ExecutionPolicy Unrestricted " & psFile)
    Set execObj = wsh.exec("powershell -NoProfile -ExecutionPolicy Unrestricted " & psFile)

    'Power Shellのコマンドレットの実行結果を取得
    psCommandResult = execObj.stdOut.ReadAll
    
    'Power Shellのコマンドレットの実行結果を表示
    MsgBox psCommandResult
    
    '後片付け
    Set execObj = Nothing
    Set wsh = Nothing
    
End Sub
```
### 上記でとる場合標準出力に出す
```powershell
$a=([string](C:\bin\platform-tools\adb.exe shell service call iphonesubinfo 1  | Select-String -Pattern "'" | ForEach-Object{($_ -split "'")[1]}).replace(".","")).Replace(" ","")
echo  $a
```




### 縦のRangeを二次元配列に収めて、それを横の1次元配列に変換。
```
Sub test()

Dim arr2d As Variant
Dim arr1d() As Variant
Dim i As Long, j As Long, k As Long
Dim str As String

' arr2dに適切な値を割り当てる
arr2d = Range(Cells(1, 1), Cells(5, 1))

' arr1dのサイズを計算
ReDim arr1d(1 To UBound(arr2d, 1) * UBound(arr2d, 2))

' arr2dを一次元配列に変換
k = 1
For i = LBound(arr2d, 1) To UBound(arr2d, 1)
    For j = LBound(arr2d, 2) To UBound(arr2d, 2)
        arr1d(k) = arr2d(i, j)
        k = k + 1
    Next j
Next i

' arr1d内のすべての値をカンマで区切って結合
str = Join(arr1d, ",")

Range("B1").Value = str

End Sub


```
