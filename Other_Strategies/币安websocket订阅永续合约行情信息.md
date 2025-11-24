
> Name

币安websocket订阅永续合约行情信息

> Author

GCC





> Source (python)

``` python
import json
def main():
    LogStatus("正在连接...")
    client = Dial("wss://fstream.binance.com/ws/btcusdt@aggTrade|reconnect=true")
    if not client:    
        Log("连接失败, 程序退出")
        return
    while True:
        buf = client.read(-2)
        Log('tt',buf)
        if buf:
            obj = json.loads(buf)
            Log(obj['p'])    #测试
        Sleep(5000)
    client.close()
```

> Detail

https://www.fmz.com/strategy/327491

> Last Modified

2021-11-24 14:29:50
