# 特殊信息获取

本节介绍获取特殊信息的相关 API，包括可转债信息和新股申购信息。

## 目录

- [特殊信息获取](#特殊信息获取)
  - [目录](#目录)
  - [tq.get\_cb\_info - 获取可转债信息](#tqget_cb_info---获取可转债信息)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [返回参数](#返回参数)
    - [使用示例](#使用示例)
  - [tq.get\_kzz\_info - 获取单只可转债信息](#tqget_kzz_info---获取单只可转债信息)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [返回参数](#返回参数-1)
    - [使用示例](#使用示例-2)
  - [tq.get\_trackzs\_etf\_info - 获取跟踪指数的ETF信息](#tqget_trackzs_etf_info---获取跟踪指数的etf信息)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [返回参数](#返回参数-2)
    - [使用示例](#使用示例-3)
  - [tq.get\_ipo\_info - 获取新股申购信息](#tqget_ipo_info---获取新股申购信息)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例)
  - [相关链接](#相关链接)

---

## tq.get_cb_info - 获取可转债信息

### 功能说明

获取可转换债券（可转债）的相关信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| cb_type | N | int | 可转债类型筛选 |
| list_type | N | int | 返回数据类型：0 只返回代码，1 返回代码和名称 |

### 返回参数

返回可转债列表信息

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

cb_info = tq.get_cb_info()
print(cb_info)
```

---

## tq.get_kzz_info - 获取单只可转债信息

### 功能说明

根据可转债代码获取可转债详细信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 可转债代码 |
| field_list | N | List[str] | 字段筛选，传空则返回全部 |

### 返回参数

| 名称 | 类型 | 说明 |
|------|------|------|
| SetCode | str | 证券市场 |
| KZZCode | str | 可转债代码 |
| HSCode | str | 正股代码 |
| ZGPrice | str | 转股价格 |
| CurRate | str | 当期利率 |
| RestScope | str | 剩余规模（万） |
| PutBack | str | 回售触发价 |
| ForceRedeem | str | 强赎触发价 |
| ZGDate | str | 转股日 |
| EndPrice | str | 到期价 |
| EndDate | str | 到期日期 |
| ZGRate | str | 转股比率% |
| RealValue | str | 纯债价值 |
| ExpireYield | str | 到期收益率% |
| KZZScore | str | 可转债评级 |
| HSScore | str | 主体评级 |
| RedeemDate | str | 赎回登记日期 |
| RedeemPrice | str | 赎回价格 |
| PutDate | str | 回售申报起始日期 |
| PutPrice | str | 回售价格 |
| ZGCode | str | 转股代码 |
| AGPrice | str | 正股当前价格 |
| KZZPrice | str | 可转债当前价格 |
| KZZYj | str | 溢价率 |
| ZGValue | str | 转股价值 |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

kzz_info = tq.get_kzz_info(stock_code='123039.SZ')
print(kzz_info)
```

### 返回示例

```python
{'CurRate': '2.80', 'EndDate': '20251226', 'EndPrice': '115.00', 'ExpireYield': '0.00',
 'ForceRedeem': '37.90', 'HSCode': '300577', 'HSScore': 'A+', 'KZZCode': '123039',
 'KZZScore': 'A+', 'PutBack': '20.41', 'PutDate': '0', 'PutPrice': '0.00', 'RealValue': '0.00',
 'RedeemDate': '0', 'RedeemPrice': '0.00', 'RestScope': '22044.02', 'ZGCode': '123039',
 'ZGDate': '20200702', 'ZGPrice': '29.15', 'ZGRate': '1.15', 'setcode': '0'}
```

---

## tq.get_trackzs_etf_info - 获取跟踪指数的ETF信息

### 功能说明

根据指数代码获取跟踪它的 ETF 的信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| zs_code | Y | str | 指数代码 |

### 返回参数

| 名称 | 类型 | 说明 |
|------|------|------|
| Code | str | 证券代码 |
| Name | str | 证券名称 |
| NowPrice | str | 现价 |
| PreClose | str | 昨收 |
| IOPV | str | 净值 |
| Zgb | str | 净额（万份） |
| Sz | str | 规模（亿元） |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

trackzs_etf_info = tq.get_trackzs_etf_info(zs_code='950162.CSI')
print(trackzs_etf_info)
```

### 返回示例

```python
[{'Code': '589210.SH', 'Name': '科创芯片设计ETF', 'NowPrice': '1.208', 'PreClose': '1.192', 'IOPV': '1.2071', 'Zgb': '7646.90', 'Sz': '0.92'},
 {'Code': '589070.SH', 'Name': '科创芯片设计ETF', 'NowPrice': '0.954', 'PreClose': '0.942', 'IOPV': '0.9547', 'Zgb': '65129.30', 'Sz': '6.21'}]
```

---

## tq.get_ipo_info - 获取新股申购信息

### 功能说明

获取今天及未来的新股或新发债申购信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| ipo_type | Y | int | 申购类型 |
| ipo_date | Y | int | 日期筛选 |

**ipo_type 常量值：**

| 值 | 说明 |
|------|------|
| 0 | 新股申购信息 |
| 1 | 新发债信息 |
| 2 | 新股和新发债信息 |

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

# 获取今天的新股和新发债信息
ipo_info = tq.get_ipo_info(ipo_type=2, ipo_date=1)
print(ipo_info)
```

### 返回示例

```python
[
  {'MaxSG': '0.00', 'PE_Issue': '0.00', 'SGCode': '371036', 'SGDate': '20251226', 'SGPrice': '100.00', 'code': ''},
  {'MaxSG': '0.00', 'PE_Issue': '0.00', 'SGCode': '718676', 'SGDate': '20251225', 'SGPrice': '100.00', 'code': '6'}
]
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [财务数据获取](./05-financial.md)
- [返回主目录](../README.md)
