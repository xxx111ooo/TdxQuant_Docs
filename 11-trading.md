# 交易接口

本节介绍股票下单交易的相关 API。

## 目录

- [交易接口](#交易接口)
  - [目录](#目录)
  - [tq.stock_account - 获取资金账户句柄](#tqstock_account---获取资金账户句柄)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [使用示例](#使用示例)
  - [tq.query_stock_asset - 查询账户资产信息](#tqquery_stock_asset---查询账户资产信息)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [返回数据](#返回数据)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例-1)
  - [tq.query_stock_orders - 查询账户委托信息](#tqquery_stock_orders---查询账户委托信息)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [返回数据](#返回数据-1)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例-2)
  - [tq.query_stock_positions - 查询账户持仓信息](#tqquery_stock_positions---查询账户持仓信息)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [返回数据](#返回数据-2)
    - [使用示例](#使用示例-3)
    - [返回示例](#返回示例-3)
  - [tq.order_stock - 下单接口](#tqorder_stock---下单接口)
    - [功能说明](#功能说明-4)
    - [输入参数](#输入参数-4)
    - [返回参数](#返回参数)
    - [使用示例](#使用示例-4)
  - [tq.cancel_order_stock - 撤单](#tqcancel_order_stock---撤单)
    - [功能说明](#功能说明-5)
    - [输入参数](#输入参数-5)
    - [返回参数](#返回参数-1)
    - [使用示例](#使用示例-5)
  - [tq.get_ipo_info - 获取新股/新债申购信息](#tqget_ipo_info---获取新股新债申购信息)
    - [功能说明](#功能说明-6)
    - [输入参数](#输入参数-6)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例-6)
    - [返回示例](#返回示例-4)
  - [相关链接](#相关链接)

---

## tq.stock_account - 获取资金账户句柄

### 功能说明

获取指定资金账户的句柄。涉及交易函数的调用前，必须先使用 stock_account 函数得到 account 句柄。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| account | Y | str | 资金账号 |
| account_type | Y | str | 账号类型 |

**account_type 常量值：**

| 值 | 说明 |
|------|------|
| 'STOCK' | 股票交易 |
| 'CREDIT' | 信用交易 |

**说明：**
- 获取句柄须先在客户端登陆指定账号
- 返回值大于0时为有效句柄，小于0时为无效句柄
- account为空时，默认为当前登陆账户

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)
myAccount = tq.stock_account(account="1190008847", account_type="STOCK")
print(myAccount)
```

### 返回示例

```
0
```

---

## tq.query_stock_asset - 查询账户资产信息

### 功能说明

查询指定账户的资产信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| account_id | Y | int | 资金账号句柄 |

### 返回数据

| 数据 | 默认返回 | 数据类型 | 数据说明 |
|------|----------|----------|----------|
| Currency | Y | str | 币种 |
| Balance | Y | str | 余额 |
| Cash | Y | str | 可用余额 |
| Asset | Y | int | 资产 |
| MarketValue | Y | int | 总市值 |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)
myAccount = tq.stock_account(account="1190008847", account_type="STOCK")
print(myAccount)
zc_res = tq.query_stock_asset(account_id=myAccount)
print(zc_res)
```

### 返回示例

```python
{'Currency': '人民币', 'Balance': '30234.070', 'Cash': '30234.070', 'Asset': '1233041.070', 'MarketValue': '1201690.000', 'ErrorId': '0'}
```

---

## tq.query_stock_orders - 查询账户委托信息

### 功能说明

查询指定账户的今日委托信息。委托查询只能查询当日委托。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| account_id | Y | int | 资金账号句柄 |
| stock_code | Y | str | 证券代码 |
| cancelable_only | Y | bool | 是否仅查询可撤委托（暂未生效） |

**订单状态（Status）：**

| 名称 | 数值 | 说明 |
|------|------|------|
| WTSTATUS_NULL | 0 | 无效单 |
| WTSTATUS_NOCJ | 1 | 未成交 |
| WTSTATUS_PARTCJ | 2 | 部分成交 |
| WTSTATUS_ALLCJ | 3 | 全部成交 |
| WTSTATUS_BCBC | 4 | 部分成交部分撤单 |
| WTSTATUS_ALLCD | 5 | 全部撤单 |

### 返回数据

| 数据 | 默认返回 | 数据类型 | 数据说明 |
|------|----------|----------|----------|
| Wtbh | Y | str | 委托编号 |
| Code | Y | str | 股票代码 |
| Time | Y | str | 时间，HHMMSS |
| BSFlag | Y | int | 买卖标志，0买 1卖 -1撤单 |
| KPFlag | Y | int | 开平标志，0开仓 1平仓 2平今 |
| WTFS | Y | str | 市价方式，根据沪深市场不一样 |
| Status | Y | int | 委托状态 |
| WtDate | Y | int | 撤单标志，为1表示已撤，为2表示是夜盘单 |
| CjPric | Y | str | 成交价 |
| CJVol | Y | str | 成交数量，如果是撤则为负值 |
| WtPrice | Y | str | 委托价 |
| WtVol | Y | str | 委托数量，如果是撤则为负值 |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)
myAccount = tq.stock_account(account="1190008847", account_type="STOCK")
print(myAccount)
stock_orders = tq.query_stock_orders(account_id=myAccount, stock_code="")
print(stock_orders)
```

### 返回示例

```python
[{'Wtbh': '48957', 'Code': '688318.SH', 'Time': '93605', 'BSFlag': -1, 'KPFlag': 0, 'WTFS': 0, 'Status': 0, 'WtPrice': '125.000', 'CjPrice': '0.000', 'CjVol': '0', 'WtVol': '1000'},
{'Wtbh': '58545', 'Code': '688318.SH', 'Time': '93853', 'BSFlag': -1, 'KPFlag': 0, 'WTFS': 0, 'Status': 0, 'WtPrice': '125.000', 'CjPrice': '0.000', 'CjVol': '0', 'WtVol': '1000'}]
```

---

## tq.query_stock_positions - 查询账户持仓信息

### 功能说明

查询指定账户的持仓信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| account_id | Y | int | 资金账号句柄 |

### 返回数据

| 数据 | 默认返回 | 数据类型 | 数据说明 |
|------|----------|----------|----------|
| Code | Y | str | 股票代码 |
| Cbj | Y | str | 成本价 |
| TotalVol | Y | str | 总持仓 |
| CanUseVol | Y | str | 可用持仓 |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)
myAccount = tq.stock_account(account="1190008847", account_type="STOCK")
print(myAccount)
stock_positions = tq.query_stock_positions(account_id=myAccount)
print(stock_positions)
```

### 返回示例

```python
[{'Code': '000001.SZ', 'Cbj': '10.693', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '000501.SZ', 'Cbj': '8.663', 'TotalVol': '1000', 'CanUseVol': '1000'},
{'Code': '000716.SZ', 'Cbj': '7.832', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '000800.SZ', 'Cbj': '6.642', 'TotalVol': '1000', 'CanUseVol': '1000'},
{'Code': '000858.SZ', 'Cbj': '102.939', 'TotalVol': '500', 'CanUseVol': '500'},
{'Code': '002029.SZ', 'Cbj': '6.106', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '002174.SZ', 'Cbj': '7.233', 'TotalVol': '10000', 'CanUseVol': '10000'},
{'Code': '002251.SZ', 'Cbj': '5.262', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '002555.SZ', 'Cbj': '24.648', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '002558.SZ', 'Cbj': '13.392', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '002624.SZ', 'Cbj': '7.405', 'TotalVol': '10000', 'CanUseVol': '10000'},
{'Code': '159850.SZ', 'Cbj': '0.609', 'TotalVol': '100000', 'CanUseVol': '100000'},
{'Code': '160416.SZ', 'Cbj': '1.678', 'TotalVol': '100000', 'CanUseVol': '100000'},
{'Code': '300459.SZ', 'Cbj': '3.351', 'TotalVol': '10000', 'CanUseVol': '10000'},
{'Code': '603444.SH', 'Cbj': '163.975', 'TotalVol': '100', 'CanUseVol': '100'},
{'Code': '688318.SH', 'Cbj': '117.425', 'TotalVol': '4000', 'CanUseVol': '4000'}]
```

---

## tq.order_stock - 下单接口

### 功能说明

对指定品种执行买卖下单操作。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| account_id | Y | int | 资金账号句柄 |
| stock_code | Y | str | 证券代码 |
| order_type | Y | int | 委托类型 |
| order_volume | Y | int | 委托数量 |
| price_type | Y | int | 报价类型 |
| price | Y | float | 委托价格 |

**order_type 常量值：**

| 名称 | 数值 | 说明 |
|------|------|------|
| STOCK_BUY | 0 | 买 |
| STOCK_SELL | 1 | 卖 |
| CREDIT_BUY | 0 | 担保品买入 |
| CREDIT_SELL | 1 | 担保品卖出 |
| CREDIT_FIN_BUY | 69 | 融资买入 |
| CREDIT_SLO_SELL | 70 | 融券卖出 |

**price_type 常量值：**

| 名称 | 数值 | 说明 |
|------|------|------|
| PRICE_MY | 0 | 自填价 |
| PRICE_SJ | 1 | 市价 |
| PRICE_ZTJ | 2 | 涨停价/笼子上限 |
| PRICE_DTJ | 3 | 跌停价/笼子下限 |

**说明：**
- 如果 price_type 为市价类型，具体是哪种市价，请在客户端 -> 系统设置 -> 参数中进行设置
- 对于实盘交易账户是提示下单让用户确认
- 实盘交易账户的自动下单请联系你的开户券商，开通并使用对应的支持TQ的版本

### 返回参数

| 数据 | 默认返回 | 数据类型 | 数据说明 |
|------|----------|----------|----------|
| Value | Y | int | 成功标志，0失败，1待用户确认，2成功 |
| Wtbh | Y | str | 委托编号，只有成功时才会返回 |
| Msg | Y | str | 返回提示信息 |

### 使用示例

```python
from tqcenter import tq
from tqcenter import tqconst
tq.initialize(__file__)

myAccount = tq.stock_account(account="1190008847", account_type="STOCK")
print(myAccount)
order_res = tq.order_stock(account_id=myAccount,
                            stock_code="688318.SH",
                            order_type=tqconst.STOCK_BUY,
                            order_volume=200,
                            price_type=tqconst.PRICE_MY,
                            price=160.0)
print(order_res)
```

### 返回示例

```python
{'ErrorId': '0', 'Msg': '已发送信号至客户端，待用户确认！', 'Value': 1}
```

---

## tq.cancel_order_stock - 撤单

### 功能说明

根据委托编号撤单。撤单成功后 Status 状态会变成 WTSTATUS_NULL 无效单(0)、WTSTATUS_BCBC 部分成交部分撤单(4)或 WTSTATUS_ALLCD 全部撤单(5)。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| account_id | Y | int | 资金账号句柄 |
| stock_code | Y | str | 证券代码 |
| order_id | Y | str | 委托编号 |

### 返回参数

| 数据 | 默认返回 | 数据类型 | 数据说明 |
|------|----------|----------|----------|
| Value | Y | int | 成功标志，0失败，1成功 |
| Msg | Y | str | 返回提示信息 |

### 使用示例

```python
from tqcenter import tq
from tqcenter import tqconst
tq.initialize(__file__)

myAccount = tq.stock_account(account="1190008847", account_type="STOCK")
print(myAccount)

stock_orders = tq.query_stock_orders(account_id=myAccount, stock_code="")
print(stock_orders)

cancel_res = tq.cancel_order_stock(account_id=myAccount,
                            stock_code=stock_orders[0]['Code'],
                            order_id=stock_orders[0]['Wtbh'])
print(cancel_res)
```

### 返回示例

```python
{'Value': 1, 'ErrorId': '0', 'Msg': '提交撤单成功！'}
```

---

## tq.get_ipo_info - 获取新股/新债申购信息

### 功能说明

获取今天及未来的新股或新发债申购信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| ipo_type | Y | int | 申购类型 |
| ipo_date | Y | int | 日期类型 |

**ipo_type 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 获取新股申购信息 |
| 1 | 获取新发债信息 |
| 2 | 获取新股和新发债信息 |

**ipo_date 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 只获取今天信息 |
| 1 | 获取今天及以后信息 |

### 函数原型

```python
get_ipo_info(ipo_type: int = 0,
             ipo_date: int = 0):
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

ipo_info = tq.get_ipo_info(ipo_type=2, ipo_date=1)
print(ipo_info)
```

### 返回示例

```python
[{'MaxSG': '0.00', 'PE_Issue': '0.00', 'SGCode': '371036', 'SGDate': '20251226', 'SGPrice': '100.00', 'code': '301036', 'name': '双乐转债', 'setcode': '0'},
 {'MaxSG': '0.00', 'PE_Issue': '0.00', 'SGCode': '718676', 'SGDate': '20251225', 'SGPrice': '100.00', 'code': '688676', 'name': '金05转债', 'setcode': '1'}]
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [订阅与实时更新](./03-subscription.md)
- [常量附录](./13-constants.md)
- [返回主目录](../README.md)
