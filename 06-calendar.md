# 交易日历

本节介绍获取交易日历和交易日列表的相关 API。

## 目录

- [交易日历](#交易日历)
  - [目录](#目录)
  - [tq.get\_trading\_calendar - 获取交易日历](#tqget_trading_calendar---获取交易日历)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [返回参数](#返回参数)
    - [使用示例](#使用示例)
  - [tq.get\_trading\_dates - 获取交易日列表](#tqget_trading_dates---获取交易日列表)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例)
  - [相关链接](#相关链接)

---

## tq.get_trading_calendar - 获取交易日历

### 功能说明

获取指定时间段的交易日历。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| market | Y | str | 市场代码 |
| start_time | Y | str | 起始日期，格式 YYYYMMDD |
| end_time | Y | str | 结束日期，格式 YYYYMMDD |

**market 常量值：**

| 值 | 说明 |
|------|------|
| 'SH' | 上海市场（上证） |
| 'SZ' | 深圳市场（深证） |

### 返回参数

返回交易日列表

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

calendar = tq.get_trading_calendar(market='SH', start_time='20250101', end_time='20251231')
print(calendar)
```

---

## tq.get_trading_dates - 获取交易日列表

### 功能说明

根据指定时间段获取交易日列表。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| market | Y | str | 市场代码（暂固定为 SH） |
| start_time | N | str | 起始日期 |
| end_time | N | str | 结束日期 |
| count | N | int | 返回最近的 count 个交易日 |

> 注意：
> - 需要现在客户端下载上证指数（代码 999999）的盘后数据，目前仅支持 A 股
> - count > 0 时，限制返回从结束日期往前最近的 count 个在限定时间段中的交易日

### 函数原型

```python
get_trading_dates(market: str,
                  start_time: str,
                  end_time: str,
                  count: int = -1) -> List:
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

trade_dates = tq.get_trading_dates(market='SH', start_time='20220101', end_time='', count=10)
print(trade_dates)
```

### 返回示例

```python
['20251211', '20251212', '20251215', '20251216', '20251217', '20251218', '20251219', '20251222', '20251223', '20251224']
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [缓存与数据刷新](./09-cache.md)
- [返回主目录](../README.md)
