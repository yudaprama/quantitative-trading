
> Name

币安合约BNB手续费抵扣-自动购买自动划转

> Author

Xueqiu Bot

> Strategy Description

Contact : ck@xueqiubot.com / WeChat@stay37
本策略为自动从合约账户划转USDT至现货账户购买BNB，将BNB转入合约账户抵扣手续费。
需提前添加bnb_usdt交易对



> Source (python)

``` python

import time


def supply_bnb(transfer_usdt,i):
    Log("当前BNB不足，补充BNB作为手续费抵扣")
    depth = _C(exchanges[i].GetDepth)
    timestamp = time.time() * 1000
    transfer = exchanges[i].IO("api","POST","/sapi/v1/futures/transfer","asset=USDT&amount="+str(transfer_usdt)+"&type=2&timestamp=+"+str(timestamp))
    time.sleep(1)
    depth = _C(exchanges[i].GetDepth)
    buyamount = round(transfer_usdt / (depth.Asks[0].Price + 0.2) , 2)
    buyid = exchanges[i].Buy(round(depth.Asks[0].Price + 0.1 , 4) , buyamount)
    time.sleep(1)
    acc = _C(exchanges[i].GetAccount)
    transfer_usdt = acc.Balance
    transfer_bnb = acc.Stocks
    timestamp = time.time() * 1000
    transfer = exchanges[i].IO("api","POST","/sapi/v1/futures/transfer","asset=USDT&amount="+str(transfer_usdt)+"&type=1&timestamp=+"+str(timestamp))
    transfer = exchanges[i].IO("api","POST","/sapi/v1/futures/transfer","asset=BNB&amount="+str(transfer_bnb)+"&type=1&timestamp=+"+str(timestamp))
    Log("BNB补充完成")




def main():
    if '合约账户内BNB不足':
        supply_bnb(transfer_usdt,i)

```

> Detail

https://www.fmz.com/strategy/236437

> Last Modified

2020-11-11 22:38:54
