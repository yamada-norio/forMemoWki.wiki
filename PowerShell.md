## JSON
### ConvertFrom-Json
```
$json=C:\bin\speedtest\speedtest.exe -f json
{"type":"result","timestamp":"2022-05-10T13:19:58Z","ping":{"jitter":1.3360000000000001,"latency":3.2989999999999999},"download":{"bandwidth":96616455,"bytes":851184216,"elapsed":8904},"upload":{"bandwidth":92297870,"bytes":679257624,"elapsed":7422},"packetLoss":0,"isp":"au one net","interface":{"internalIp":"192.168.0.4","name":"","macAddr":"14:B3:1F:0C:63:38","isVpn":false,"externalIp":"106.163.68.78"},"server":{"id":14623,"host":"speed.coe.ad.jp","port":8080,"name":"IPA CyberLab","location":"Bunkyo","country":"Japan","ip":"103.95.184.74"},"result":{"id":"fd96cfd7-df94-4d7e-b8c4-3cd1a5cf3602","url":"https://www.speedtest.net/result/c/fd96cfd7-df94-4d7e-b8c4-3cd1a5cf3602","persisted":true}}
$data=ConvertFrom-Json $json
$data.download
bandwidth     bytes elapsed
---------     ----- -------
 96616455 851184216    8904

($data.download).bytes
851184216
```

クラス

[math]::Truncate($uploadSpeed * 10) /10


