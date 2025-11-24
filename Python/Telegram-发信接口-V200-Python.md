
> Name

Telegram-发信接口-V200-Python

> Author

FawkesPan

> Strategy Description



```
Telegram = ext.Telegram(key=string, chat_id=integer)    # 创建一个新的接口对象
```
```
Telegram.Send(message=string, chat_id=integer)
```
在能够给自己发信息之前，你需要先在Telegram中给自己的机器人发送一条 /start 信息，不然机器人是没法给你发信的。
邮箱 i@fawkex.me
电报 [FawkesPan](https://telegram.me/FawkesPan)

接受策略定制

[Telegram API文档](https://core.telegram.org/bots/api)

[使用 WTFPL – Do What the Fuck You Want to Public License](http://www.wtfpl.net/)

> Strategy Arguments



|Argument|Default|Description|
|----|----|----|
|DEBUG|0|DEBUG模式: 0|1|
|KEY||Telegram 机器人 Key|
|CHATID|false|Telegram 会话 ID|


> Source (python)

``` python

try:
    import requests
except:
    print('Requests not installed. Try: pip install requests')
    Log('Requests not installed. Try: pip install requests')
    
    raise Exception('Requests not installed. Try: pip install requests')

class Telegram:
    def __init__(self):
        self.key = KEY
        self.chat_id = CHATID
        self.url = 'https://api.telegram.org/bot%s' % self.key
        
    def Send(self, message='', chat_id=None):
        if chat_id is None:
            chat_id = self.chat_id
        PARAM = {}
        PARAM['chat_id'] = chat_id
        PARAM['text'] = message
        PARAM['parse_mode'] = 'markdown'
        URL = self.url + '/sendMessage'
        try:
            res = requests.post(URL, data = PARAM)
            return True
        except IOError as e:
            print(e)
            return False
        

ext.Telegram = Telegram

def main():
    if DEBUG == 1:
        msger = ext.Telegram(KEY, CHATID)
        msger.Send("Hello World!")
    
    return True
```

> Detail

https://www.fmz.com/strategy/116201

> Last Modified

2019-05-16 20:06:03
