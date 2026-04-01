# 缓存与数据刷新

本节介绍刷新缓存行情、K线数据以及下载特定数据文件的相关 API。

## 目录

- [缓存与数据刷新](#缓存与数据刷新)
  - [目录](#目录)
  - [tq.refresh\_cache - 刷新行情缓存](#tqrefresh_cache---刷新行情缓存)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
    - [返回示例](#返回示例)
  - [tq.refresh\_kline - 刷新K线缓存](#tqrefresh_kline---刷新k线缓存)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例-1)
  - [tq.download\_file - 下载特定数据文件](#tqdownload_file---下载特定数据文件)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [函数原型](#函数原型-2)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例-2)
  - [相关链接](#相关链接)

---

## tq.refresh_cache - 刷新行情缓存

### 功能说明

刷新行情缓存（最新 snapshot 和 K 线数据）。如果不调用，首次取 snapshot 和 K 线时系统会自动刷新一次行情。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| force | Y | bool | 是否强制刷新 |
| market | Y | str | 指定刷新的市场 |

**market 常量值：**

| 值 | 说明 |
|------|------|
| 'AG' | A股 |
| 'HK' | 港股 |
| 'US' | 美股 |
| 'QH' | 国内期货 |
| 'QQ' | 股票期权 |
| 'NQ' | 新三板 |
| 'ZZ' | 中证和国证指数 |
| 'OF' | 基金净值 |
| 'ZS' | 沪深京指数 |
| 'OJ' | 期货期权 |

> 说明：
> - force 为 false 时，距离上次刷新不足 10 分钟则不会刷新；为 true 时强制刷新
> - market 赋值：'AG' 表示 A 股，'HK' 表示港股，'US' 表示美股，'QH' 表示国内期货，'QQ' 表示股票期权，'NQ' 表示新三板，'ZZ' 表示中证和国证指数，'OF' 表示基金净值，'ZS' 表示沪深京指数，'OJ' 表示期货期权

> 注意：使用后会在客户端弹出刷新数据的加载界面，加载完成后才会有返回

### 函数原型

```python
def refresh_cache(market: str = 'AG',
                  force: bool = False):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

refresh_cache = tq.refresh_cache(market='AG', force=False)  # market: 市场代码，force: 是否强制刷新
print(refresh_cache)
```

### 返回示例

```json
{
  "Error": "Refresh Cache Success.",
  "ErrorId": "0",
  "run_id": "1"
}
```

---

## tq.refresh_kline - 刷新K线缓存

### 功能说明

根据股票和周期刷新历史 K 线缓存。如果本地没有下载完整的日线等数据，则可以调用这个函数定向下载某些品种某些周期的历史 K 线数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表，证券代码格式为 6 位数+市场后缀 SH/.SZ/.BJ 等 |
| period | Y | str | 周期 |

**period 常量值：**

| 值 | 说明 |
|------|------|
| '1d' | 日线 |
| '1m' | 1分钟线 |
| '5m' | 5分钟线 |

> 注意：
> - 如果在盘中交易时间段下载 1m 分钟线，只能下载到截止上个交易日的数据
> - 使用后会在客户端弹出刷新数据的加载界面，加载完成后才会有返回

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

refresh_kline = tq.refresh_kline(stock_list=['688318.SH'], period='1d')
print(refresh_kline)
```

### 函数原型

```python
def refresh_kline(stock_list: List[str] = [],
                  period: str = '1d'):
```

### 返回示例

```json
{
  "Error": "refresh kline cache success.",
  "ErrorId": "0",
  "run_id": "1"
}
```

---

## tq.download_file - 下载特定数据文件

### 功能说明

下载特定数据文件，包括：10大股东数据文件、ETF 申赎清单文件、最近舆情信息文件、股票综合信息文档。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | List[str] | 证券代码 |
| down_time | Y | List[str] | 指定时间 |
| down_type | Y | int | 指定下载类型 |

**down_type 常量值：**

| 值 | 说明 |
|------|------|
| 1 | 10大股东数据文件（down_time 只生效到年） |
| 2 | ETF申赎清单文件（down_time 生效到日） |
| 3 | 最近舆情信息文件 |
| 4 | 股票综合信息文件 |

> 说明：
> - down_type=1 时，下载 10 大股东数据文件，down_time 只生效到年
> - down_type=2 时，下载 ETF 申赎清单文件，down_time 生效到日
> - down_type=3 时，下载最近舆情信息文件，其余两项无效
> - down_type=4 时，下载股票综合信息文件，其余两项无效
> - 下载的文件保存在 `.\PYPlugins\data` 目录

### 函数原型

```python
download_file(stock_code: str = '',
              down_time: str = '',
              down_type: int = 1):
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 下载 10 大股东数据
down_ptr_10 = tq.download_file(stock_code='688318.SH', down_time='20250101', down_type=1)
print(down_ptr_10)

# 下载 ETF 申赎数据
dowm_ptr_etf = tq.download_file(stock_code='159109.SH', down_time='20250101', down_type=2)
print(dowm_ptr_etf)
```

### 返回示例

```json
{
  "ErrorId": "0",
  "Msg": "下载十大股东数据[2025]成功",
  "run_id": "1"
}
```

```json
{
  "ErrorId": "0",
  "Msg": "下载ETF申赎清单[20250101]成功",
  "run_id": "1"
}
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [交易日历](./06-calendar.md)
- [返回主目录](../README.md)
