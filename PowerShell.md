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



powershell -NoProfile -ExecutionPolicy unrestricted -command "Start-Process -Verb runas -FilePath powershell.exe -ArgumentList ‘-command remove-item C:\Users\Public\Desktop\test'"
