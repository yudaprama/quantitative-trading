
> Name

移植-OKCoin-韭菜收割机-多品种版-注释python版

> Author

去者伯仁

> Strategy Description

应某位坛友请求，改成了多品种版（参数还是统一的参数，若有各币种不同参数的需求，请自己改）

> Strategy Arguments



|Argument|Default|Description|
|----|----|----|
|BurstThresholdPct|5e-05|burst.threshold.pct|
|BurstThresholdVol|10|burst.threshold.vol|
|MinStock|0.1|最小交易量|
|CalcNetInterval|60|净值计算周期(秒)|
|BalanceTimeout|10000|平衡等代时间(毫秒)|
|TickInterval|280|轮训周期(毫秒)|


> Source (python)

``` python
'''backtest
start: 2022-03-28 00:00:00
end: 2022-03-28 23:59:00
period: 1m
basePeriod: 1m
exchanges: [{"eid":"Binance","currency":"BTC_USDT","stocks":0,"fee":[0,0]},{"eid":"Binance","currency":"ETH_USDT"}]
mode: 1
args: [["BurstThresholdPct",0.00127],["MinStock",0.001]]
'''

import time
class LeeksReaper():  
    def __init__(self,exchange):                                      #创建构造函数LeeksReaper                                          #构造一个空的对象
        self.numTick = 0
        self.lastTradeId = 0
        self.vol = 0
        self.askPrice = 0
        self.bidPrice = 0
        self.orderBook = {}
        self.prices = []
        self.tradeOrderId = 0
        self.p = 0.5
        self.account = None
        self.preCalc = 0
        self.preNet = 0

        self.sgnum = 0

        self.exchange = exchange

    def updateTrades(self):

        trades = _C(self.exchange.GetTrades)                     #创建一个变量trades用来接收_C函数返回的值，传入的参数为：exchange.GetTrades
        if (len(self.prices)== 0):                       #如果self.prices的长度等于0
            while (len(trades) == 0):                      #如果trades等于0时执行下方的语句
                trades = _C(self.exchange.GetTrades) #通过数组拼接的方法把_C函数返回的值与trades进行拼接，传入的参数为：exchange.GetTrades

            for i in range(15):                      #循环，结束条件为i=15，每次循环i都自加1
                self.prices.append(trades[-1].Price)#每次循环都把trades数组的最后一个值赋值给self对象的prices数组上，共循环15次

        tradesvol = 0
        for trade in trades:
            if ((trade.Id > self.lastTradeId) or (trade.Id == 0 and trade.Time > self.lastTradeId)):
                temp = trade.Time if trade.Id == 0 else trade.Id
                self.lastTradeId = max(temp, self.lastTradeId)
                tradesvol = tradesvol + trade.Amount


        self.vol = 0.7 * self.vol + 0.3 * tradesvol


    def updateOrderBook(self):

        orderBook = _C(self.exchange.GetDepth)
        self.orderBook = orderBook                              #self.orderBook 的值等于orderBook
        if (len(orderBook.Bids)< 3 or len(orderBook.Asks) < 3):#前半段是判断orderBook.Bids的长度是否小于3，后半段是判断orderBook.Asks的长度是否小于3，如果两边都小于3就执行下方的语句
            return
        
        self.bidPrice = orderBook.Bids[0].Price * 0.618 + orderBook.Asks[0].Price * 0.382 + 0.01
        self.askPrice = orderBook.Bids[0].Price * 0.382 + orderBook.Asks[0].Price * 0.618 - 0.01
        del(self.prices[0])
        self.prices.append(_N((orderBook.Bids[0].Price + orderBook.Asks[0].Price) * 0.35 +
            (orderBook.Bids[1].Price + orderBook.Asks[1].Price) * 0.1 +
            (orderBook.Bids[2].Price + orderBook.Asks[2].Price) * 0.05))

    def balanceAccount(self):
        account = _C(self.exchange.GetAccount)
        if account is None:
            return

        self.account = account
        now = time.time()
        if (len(self.orderBook.Bids) > 0 and now - self.preCalc > (CalcNetInterval)):
            self.preCalc = now
            net = _N(account.Balance + account.FrozenBalance + self.orderBook.Bids[0].Price * (account.Stocks + account.FrozenStocks))
            if (net != self.preNet):
                self.preNet = net
                LogProfit(net-10000)

        self.btc = account.Stocks
        self.cny = account.Balance
        self.p = self.btc * self.prices[-1] / (self.btc * self.prices[-1] + self.cny)
        balanced = False
        if (self.p < 0.48):
            Log("开始平衡", self.p)
            self.cny -= 300
            if (len(self.orderBook.Bids) > 0):
                self.exchange.Buy(self.orderBook.Bids[0].Price + 0.00, 0.001)
                self.exchange.Buy(self.orderBook.Bids[0].Price + 0.01, 0.001)
                self.exchange.Buy(self.orderBook.Bids[0].Price + 0.02, 0.001)

                Log("持币数:",self.btc,"现金数:",self.cny)

        elif (self.p > 0.52):
            Log("开始平衡", self.p)
            self.btc -= 0.03
            if (len(self.orderBook.Asks) > 0):
                self.exchange.Sell(self.orderBook.Asks[0].Price - 0.00, 0.001)
                self.exchange.Sell(self.orderBook.Asks[0].Price - 0.01, 0.001)
                self.exchange.Sell(self.orderBook.Asks[0].Price - 0.02, 0.001)

                Log("持币数:",self.btc,"现金数:",self.cny)

        Sleep(BalanceTimeout)
        orders = _C(self.exchange.GetOrders)
        if (orders):
            Log(orders)
            for i in range(len(orders)):
                if (orders[i].Id != self.tradeOrderId):
                    Log(orders[i].Id)
                    self.exchange.CancelOrder(orders[i].Id)





    def poll(self):

        self.numTick +=1
        self.updateTrades()
        self.updateOrderBook()
        self.balanceAccount()
        burstPrice = self.prices[-1] * BurstThresholdPct
        bull = False
        bear = False
        tradeAmount = 0
        if (self.account):
            Log(self.exchange.GetCurrency(),self.account, 'Tick:', self.numTick, ', lastPrice:', self.prices[-1], ', burstPrice: ', burstPrice,",收割机当前启动次数:",self.sgnum)

        if (self.numTick > 2 and ((self.prices[-1] - max(self.prices[-6:-1]) > burstPrice) or (self.prices[-1] - max(self.prices[-6:-2]) > burstPrice and self.prices[-1] > self.prices[-2]))):
            bull = True
            tradeAmount = self.cny / self.bidPrice * 0.99

        elif (self.numTick > 2 and ((self.prices[-1] - min(self.prices[-6:-1]) < -burstPrice) or (self.prices[-1] - min(self.prices[-6:-2]) < -burstPrice and self.prices[-1] < self.prices[-2]))):
            bear = True
            tradeAmount = self.btc

        if (self.vol < BurstThresholdVol):
            tradeAmount *= self.vol / BurstThresholdVol

        if (self.numTick < 5):
            tradeAmount *= 0.8

        if (self.numTick < 10):
            tradeAmount *= 0.8

        if (((not bull) and (not bear)) or tradeAmount < MinStock):
            return

        tradePrice = self.bidPrice if bull else self.askPrice
        while (tradeAmount >= MinStock):
            orderId = self.exchange.Buy(self.bidPrice, tradeAmount) if bull else self.exchange.Sell(self.askPrice, tradeAmount)
            self.sgnum+=1
            Log("收割机第",self.sgnum,"次启动")
            Sleep(400)
            if (orderId):
                self.tradeOrderId = orderId
                order = None
                while (True):
                    order = self.exchange.GetOrder(orderId)
                    if (order):
                        if (order.Status == ORDER_STATE_PENDING):
                            self.exchange.CancelOrder(orderId)
                            Sleep(200)
                        else:
                            break


                self.tradeOrderId = 0
                tradeAmount -= order.DealAmount
                tradeAmount *= 0.9
                if (order.Status == ORDER_STATE_CANCELED):
                    self.updateOrderBook()
                    while (bull and self.bidPrice - tradePrice > 0.1):
                        tradeAmount *= 0.99
                        tradePrice += 0.1

                    while (bear and self.askPrice - tradePrice < -0.1):
                        tradeAmount *= 0.99
                        tradePrice -= 0.1
        self.numTick = 0




def main():
    reaperlist=[]
    for coinexchange in exchanges:
        reaper = LeeksReaper(coinexchange)
        reaperlist.append(reaper)
        reaper=None
    while (True):
        for coinreaper in reaperlist:
            coinreaper.poll()
        Sleep(TickInterval)

```

> Detail

https://www.fmz.com/strategy/354232

> Last Modified

2022-03-30 13:31:09
