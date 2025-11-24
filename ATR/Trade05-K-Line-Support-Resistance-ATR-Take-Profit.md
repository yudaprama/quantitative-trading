Trade05-K线支撑阻力ATR止盈

> Name

Trade05-K-Line-Support-Resistance-ATR-Take-Profit

> Author

作手君TradeMan

> Strategy Description

In appreciation for the FMZ platform and community, we share strategies & codes & ideas & templates

Introduction:
Volume-Price Factor Combination

✱Contact Information (Welcome to exchange and discuss, learn and progress together)
WECHAT: haiyanyydss
TEL: https://t.me/JadeRabbitcm
✱Fully automatic CTA & HFT trading system @2018 - 2023

> Strategy Arguments

|Argument|Default|Description|
|----|----|----|
|LENTH|250|LENTH|
|percent|5|percent|

> Source (MyLanguage)

``` pascal
(*backtest
start: 2018-01-01 00:00:00
end: 2021-06-30 23:59:00
period: 1h
basePeriod: 1h
exchanges: [{"eid":"Futures_OKCoin","currency":"BTC_USD","stocks":10}]
args: [["percent",5],["ContractType","quarter",126961]]
*)

ATRS:=50;

// Trading Volume
//LOTS:=MAX(1,INTPART(percent/100*MONEY/(C*MARGIN*UNIT)));//Gold-based
LOTS:=MAX(1,INTPART(percent/100*MONEY*C/(MARGIN*UNIT)));//Coin-based

// Calculate weighted average, resistance and support lines for current K-line
AVGP:=(HIGH + LOW + (CLOSE * 2)) / 4;
RS^^HHV((AVGP * 2) - LOW,LENTH);
ST^^LLV((AVGP * 2) - HIGH,LENTH);

	// Calculate ATR
TR:=MAX(MAX((HIGH-LOW),ABS(REF(CLOSE,1)-HIGH)),ABS(REF(CLOSE,1)-LOW));
ATRVAL:=MA(TR,LENTH);
	

	// Opening Positions
IF BKVOL<=1 AND HIGH >= REF(RS,1) AND VOL > 0 THEN BEGIN
		1,BPK(LOTS);
END
IF SKVOL<=1 AND LOW <= REF(ST,1) AND VOL > 0  THEN BEGIN
		1,SPK(LOTS);
END
	
	
// Calculate take-profit price based on ATR of opening position BAR
IF BKVOL>0 AND BARSBK>0 THEN BEGIN

MYEXITPRICE:=BKPRICE + ATRVAL * ATRS;

END
IF SKVOL>0 AND BARSSK>0 THEN BEGIN

MYEXITPRICE:=SKPRICE - ATRVAL * ATRS;

END
		
	// Closing Positions
IF BKVOL>0 AND BARSBK>0 AND VOL>0 THEN BEGIN
		// Take-profit exit
		IF HIGH >= MYEXITPRICE THEN BEGIN
		1,SP(LOTS);
		END
END
	
IF SKVOL>0 AND BARSSK>0 AND VOL>0 THEN BEGIN
		// Take-profit exit
		IF LOW <= MYEXITPRICE THEN BEGIN
		1,BP(LOTS);
		END
END
```

> Detail

https://www.fmz.com/strategy/425800

> Last Modified

2023-09-04 22:33:45
