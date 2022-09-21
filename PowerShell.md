### 配列の何番目に指定の値があるか

### 子プロセスIDの取り方
```
$reboot_pid=(Start-Process -PassThru -FilePath $ttpm_bin -ArgumentList "$reboot_ttl $router_ip $router_name $router_login_name $router_password $ttl_macro_log")
sleep 5
#-PassThruすると起動を待たないので注意。
$hoge=$reboot_pid.Id

#ParentProcessId=に直接突っ込めない
$moge=(Get-CimInstance Win32_Process -Filter "ParentProcessId=$hoge").ProcessId
Stop-Process -id $moge
```

## JSON
### ConvertFrom-Json
```
$json=C:\bin\speedtest\speedtest.exe -f json
$data=ConvertFrom-Json $json
$data.download
bandwidth     bytes elapsed
---------     ----- -------
 96616455 851184216    8904

($data.download).bytes
851184216
```

## クラス

### [math]
```
[math]::Truncate($uploadSpeed * 10) /10
[math]::Truncate($downloadSpeed * 10)/10
$hiduke=([datetime]($data.timestamp)).ToString("yyyy/mm/dd hh:mm")
```



powershell -NoProfile -ExecutionPolicy unrestricted -command "Start-Process -Verb runas -FilePath powershell.exe -ArgumentList '-command remove-item C:\Users\Public\Desktop\test'"


([string](adb.exe shell service call iphonesubinfo $a  | Select-String -Pattern "'" | ForEach-Object{($_ -split "'")[1]}).replace(".","")).Replace(" ","")