# 板块与股票列表

本节介绍获取板块列表、股票列表以及板块成分股的相关 API。

## 目录

- [板块与股票列表](#板块与股票列表)
  - [目录](#目录)
  - [tq.get\_sector\_list - 获取板块列表](#tqget_sector_list---获取板块列表)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
    - [返回示例](#返回示例)
  - [tq.get\_user\_sector - 获取用户自选股板块列表](#tqget_user_sector---获取用户自选股板块列表)
    - [功能说明](#功能说明-1)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例-1)
  - [tq.get\_stock\_list\_in\_sector - 获取板块成分股](#tqget_stock_list_in_sector---获取板块成分股)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型-2)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例-2)
  - [tq.get\_stock\_list - 获取股票列表](#tqget_stock_list---获取股票列表)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-2)
    - [函数原型](#函数原型-3)
    - [使用示例](#使用示例-3)
    - [返回示例](#返回示例-3)
  - [tq.get\_gp\_one\_data - 获取股票单个数据](#tqget_gp_one_data---获取股票单个数据)
    - [功能说明](#功能说明-4)
    - [输入参数](#输入参数-3)
    - [使用示例](#使用示例-4)
    - [返回示例](#返回示例-4)
  - [tq.get\_relation - 获取股票所属板块](#tqget_relation---获取股票所属板块)
    - [功能说明](#功能说明-5)
    - [输入参数](#输入参数-4)
    - [函数原型](#函数原型-4)
    - [使用示例](#使用示例-5)
    - [返回示例](#返回示例-5)
  - [相关链接](#相关链接)

---

## tq.get_sector_list - 获取板块列表

### 功能说明

获取A股全部板块代码列表。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| list_type | Y | int | 返回数据类型 |

**list_type 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 只返回代码 |
| 1 | 返回代码和名称 |

> 注：此接口相当于 `get_stock_list('10')`

### 函数原型

```python
def get_sector_list(list_type: int = 0) -> List:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

block_list = tq.get_sector_list()
print(block_list)

block_list2 = tq.get_sector_list(list_type=1)
print(block_list2)
```

### 返回示例

```python
['880081.SH', '880082.SH', '880201.SH', '880202.SH', '880203.SH', '880204.SH', '880205.SH', '880206.SH', ...]

[{'Code': '880081.SH', 'Name': '轮动趋势'}, {'Code': '880082.SH', 'Name': '板块趋势'}, {'Code': '880201.SH', 'Name': ...}]
```

---

## tq.get_user_sector - 获取用户自选股板块列表

### 功能说明

获取自定义板块代码列表。

### 函数原型

```python
get_user_sector(cls) -> List:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

user_list = tq.get_user_sector()
print(user_list)
print(len(user_list))
```

### 返回示例

```python
[{'Code': 'CSBK', 'Name': '测试板块'}, {'Code': 'CSBK2', 'Name': '测试板块2'}]
```

---

## tq.get_stock_list_in_sector - 获取板块成分股

### 功能说明

根据板块代码获取其成份股列表。获取A股成份股时支持板块名称或板块代码两种方式传入。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| block_code | Y | str | 板块代码 |
| block_type | N | int | 板块类型 |
| list_type | Y | int | 返回数据类型 |

**block_type 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 传入板块代码或名称（默认） |
| 1 | 传入自定义板块 |

> block_type=1 时：
> - ZXG 表示自选股
> - TJG 表示临时条件股
> - 其他为客户端中预先定义好的自定义板块简称 |

**list_type 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 只返回代码 |
| 1 | 返回代码和名称 |

> 说明：
> - 获取A股成份股时支持板块名称或板块代码两种方式传入
> - block_type=0 表示传入板块代码或名称（默认）
> - block_type=1 表示传入自定义板块（需是客户端中预先定义好的板块，不能是自选股或临时条件）

> 注意：get_stock_list_in_sector 入参的板块只能是自定义板块或15板块指数，不支持系统全部A股、沪深A股等板块

### 函数原型

```python
def get_stock_list_in_sector(block_code: str,
                             block_type: int = 0,
                             list_type: int = 0) -> List:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 通过板块代码获取成份
block_stocks = tq.get_stock_list_in_sector('880081.SH')
print(block_stocks)
print(len(block_stocks))

# 通过板块名称获取成份股
block_stocks = tq.get_stock_list_in_sector('钛金属')
print(block_stocks)
print(len(block_stocks))

block_stocks2 = tq.get_stock_list_in_sector('钛金属', list_type=1)
print(block_stocks2)

# 获取自定义板块成份股
block_stocks = tq.get_stock_list_in_sector('CSBK', block_type=1)
print(block_stocks)
print(len(block_stocks))
```

### 返回示例

```python
['159922.SZ', '510500.SH', '512500.SH']

['000545.SZ', '000629.SZ', '000635.SZ', '000688.SZ', '000709.SZ', ...]

[{'Code': '000545.SZ', 'Name': '金浦钛业'}, {'Code': '000629.SZ', 'Name': '钒钛股份'}, {'Code': '000635.SZ', ...}]
```

---

## tq.get_stock_list - 获取股票列表

### 功能说明

根据入参返回指定证券代码列表。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| market | Y | str | 市场类型 |
| list_type | Y | int | 返回数据类型 |

**market 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 自选股 |
| 1 | 持仓 |
| 2 | 全部基金 |
| 3 | 货币基金 |
| 4 | 私募基金 |
| 5 | 所有A股 |
| 6 | 上证指数成份 |
| 7 | 上证主板 |
| 8 | 深证主板 |
| 9 | 重点指数 |
| 10 | 所有板块指数 |
| 11 | 缺省行业板块 |
| 12 | 概念板块 |
| 13 | 风格板块 |
| 14 | 地区板块 |
| 15 | 缺省行业分类+概念板块 |
| 16 | 研究行业一览 |
| 17 | 研究行业二级 |
| 18 | 区域板块 |
| 21 | 含H股 |
| 22 | 含可转债 |
| 23 | 沪深300 |
| 24 | 中证500 |
| 25 | 中证1000 |
| 26 | 国证2000 |
| 27 | 中证2000 |
| 28 | 中证A500 |
| 29 | QDII基金 |
| 30 | REITs |
| 31 | ETF基金 |
| 32 | 可转债 |
| 33 | LOF基金 |
| 34 | 所有可交易基金 |
| 35 | 所有沪深基金 |
| 36 | T+0基金 |
| 49 | 金融类企业 |
| 50 | 沪深A股 |
| 51 | 创业板 |
| 52 | 科创板 |
| 53 | 北交所 |
| 91 | ETF追踪的指数 |
| 92 | 国内期货主力合约 |
| 101 | 国内期货 |
| 102 | 港股 |
| 103 | 美股 |

**list_type 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 只返回代码 |
| 1 | 返回代码和名称 |

### 函数原型

```python
def get_stock_list(market = None,
                   list_type: int = 0) -> List:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

stock_list = tq.get_stock_list('16')
print(stock_list)

stock_list2 = tq.get_stock_list('16', list_type=1)
print(stock_list2)
```

### 返回示例

```python
['881001.SH', '881006.SH', '881015.SH', '881061.SH', '881070.SH', '881090.SH', '881105.SH', ...]

[{'Code': '881001.SH', 'Name': '煤炭'}, {'Code': '881006.SH', 'Name': '石油'}, {'Code': '881015.SH', ...}]
```

---

## tq.get_gp_one_data - 获取股票单个数据

### 功能说明

获取股票单个数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表 |
| field_list | Y | List[str] | 字段列表 |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

go = tq.get_gp_one_data(stock_list=['688318.SH'], field_list=['GO1', 'GO2', 'GO3', 'GO4', 'GO5'])
print(go)
```

### 返回示例

```python
{'688318.SH': {'GO1': '107.41', 'GO2': '1667.00', 'GO3': '0.00', 'GO4': '2025.00', 'GO5': '1.74'}}
```

---

## tq.get_relation - 获取股票所属板块

### 功能说明

获取指定股票所属的板块信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 股票代码 |

> 注意：没有板块代码的板块，其 BlockCode 字段返回 "0"

### 函数原型

```python
def get_relation(stock_code: str = ''):
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

gp_block_res = tq.get_relation(stock_code='688318.SH')
print(gp_block_res)
```

### 返回示例

```python
[{'BlockCode': '881355.SH', 'BlockName': '软件服务', 'BlockType': '行业', 'GPNume': '234'},
 {'BlockCode': '880218.SH', 'BlockName': '深圳板块', 'BlockType': '地区', 'GPNume': '427'},
 {'BlockCode': '880592.SH', 'BlockName': '互联金融', 'BlockType': '概念', 'GPNume': '211'},
 {'BlockCode': '880722.SH', 'BlockName': '华为鸿蒙', 'BlockType': '概念', 'GPNume': '262'},
 {'BlockName': '沪股通标的', 'BlockType': '风格', 'GPNume': '1763'},
 {'BlockName': '融资融券', 'BlockType': '风格', 'GPNume': '4354'},
 {'BlockCode': '880805.SH', 'BlockName': '保险重仓', 'BlockType': '风格', 'GPNume': '200'},
 {'BlockName': '中证500', 'BlockType': '指数', 'GPNume': '500'},
 {'BlockName': '科创100', 'BlockType': '指数', 'GPNume': '100'}]
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [订阅与实时更新](./03-subscription.md)
- [自定义板块管理](./08-custom-sectors.md)
- [返回主目录](../README.md)
