# 行情数据获取

本节介绍获取行情数据的相关 API，包括 K 线数据、快照数据、除权除息数据和股票基础信息等。

## 目录

- [行情数据获取](#行情数据获取)
  - [目录](#目录)
  - [tq.get\_market\_data - 获取K线市场数据](#tqget_market_data---获取k线市场数据)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [返回参数](#返回参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
    - [返回示例](#返回示例)
  - [tq.get\_market\_snapshot - 获取股票行情快照](#tqget_market_snapshot---获取股票行情快照)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [返回参数](#返回参数-1)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例-1)
  - [tq.get\_divid\_factors - 获取除权除息数据](#tqget_divid_factors---获取除权除息数据)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [返回参数](#返回参数-2)
    - [函数原型](#函数原型-2)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例-2)
  - [tq.get\_stock\_info - 获取股票基础信息](#tqget_stock_info---获取股票基础信息)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [返回参数](#返回参数-3)
    - [函数原型](#函数原型-3)
    - [使用示例](#使用示例-3)
  - [tq.get\_more\_info - 获取股票更多信息](#tqget_more_info---获取股票更多信息)
    - [功能说明](#功能说明-4)
    - [输入参数](#输入参数-4)
    - [返回参数](#返回参数-4)
    - [函数原型](#函数原型-4)
    - [使用示例](#使用示例-4)
    - [返回示例](#返回示例-3)
  - [相关链接](#相关链接)

---

## tq.get_market_data - 获取K线市场数据

### 功能说明

根据股票，获取历史行情数据（K线数据）。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| field_list | N | List[str] | 字段筛选，传空则返回全部 |
| stock_list | Y | List[str] | 证券代码列表 |
| period | Y | str | 周期 |
| start_time | N | str | 起始时间 |
| end_time | N | str | 结束时间 |
| count | N | int | 返回数据个数（每只股票） |
| dividend_type | N | str | 复权类型 |
| fill_data | N | bool | 是否向后填充空缺数据 |

**period 常量值：**

| 值 | 说明 |
|------|------|
| '1d' | 日线 |
| '1w' | 周线 |
| '1mon' | 月线 |
| '1m' | 1分钟线 |
| '5m' | 5分钟线 |
| '10m' | 10分钟线 |
| '15m' | 15分钟线 |
| '30m' | 30分钟线 |
| '1h' | 1小时线 |
| '45d' | 45日线 |
| '1q' | 季线 |
| '1y' | 年线 |

**dividend_type 常量值：**

| 值 | 说明 |
|------|------|
| 'none' | 不复权 |
| 'front' | 前复权 |
| 'back' | 后复权 |

### 返回参数

返回 dict { field1 : value1, field2 : value2, ... }

field1, field2, ... ：数据字段
value1, value2, ... ：pd.DataFrame 数据集，index为stock_list，columns为time_list

| 参数 | 默认返回 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| Date | Y | str | 日期 |
| Time | Y | str | 时间 |
| Open | Y | str | 开盘价 |
| High | Y | str | 最高价 |
| Low | Y | str | 最低价 |
| Close | Y | str | 收盘价 |
| Volume | Y | str | 成交量 |
| Amount | Y | str | 成交额 |
| ForwardFactor | Y | str | 前复权因子，当 dividend_type=none 时返回有效 |
| VolInStock | N | str | 持仓量（期货数据时 Amount 为 0，非期货数据时 VolInStock 为 0） |

> 注意：
> - 一次最多返回 24000 条数据，要获取完整分钟线需要多次分批获取
> - 期货数据时 Amount 为 0，非期货数据时 VolInStock 为 0

### 函数原型

```python
get_market_data(field_list: List[str] = [],
                stock_list: List[str] = [],
                period: str = '',
                start_time: str = '',
                end_time: str = '',
                count: int = -1,
                dividend_type: Optional[str] = None,
                fill_data: bool = True) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 获取688318.SH从2025-12-20到今天为止最新一条日K线的不复权数据
df = tq.get_market_data(
    field_list=[],
    stock_list=['688318.SH'],
    start_time='20251220',
    end_time='',
    count=1,
    dividend_type='none',
    period='1d',
    fill_data=True
)
print(df)
```

### 返回示例

```json
{
  'Amount': {'688318.SH': {'2025-12-24': 29394.81}},
  'Low': {'688318.SH': {'2025-12-24': 128.0}},
  'Date': {'688318.SH': {'2025-12-24': 20251224.0}},
  'Volume': {'688318.SH': {'2025-12-24': 2257325.0}},
  'Close': {'688318.SH': {'2025-12-24': 131.58}},
  'Open': {'688318.SH': {'2025-12-24': 128.01}},
  'Time': {'688318.SH': {'2025-12-24': 0.0}},
  'High': {'688318.SH': {'2025-12-24': 131.87}},
  'ForwardFactor': {'688318.SH': {'2025-12-24': 1.0}}
}
```

---

## tq.get_market_snapshot - 获取股票行情快照

### 功能说明

根据股票，获取最新行情快照数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 证券代码 |
| field_list | N | List[str] | 字段筛选，传空则返回全部 |

### 返回参数

| 参数 | 默认返回 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| ItemNum | Y | str | 快照笔数 |
| LastClose | Y | str | 前收盘价 |
| Open | Y | str | 开盘价 |
| Max | Y | str | 最高价 |
| Min | Y | str | 最低价 |
| Now | Y | str | 现价 |
| Volume | Y | str | 总手 |
| NowVol | Y | str | 现手 |
| Amount | Y | str | 总成交金额 |
| Inside | Y | str | 内盘 |
| Outside | Y | str | 外盘 |
| TickDiff | Y | str | 笔涨跌 |
| InOutFlag | Y | str | 内外盘标志：0:Buy 1:Sell 2:Unknown |
| Jjjz | Y | str | 基金净值 |
| Buyp | Y | List[str] | 五个买价 |
| Buyv | Y | List[str] | 对应的五个买盘量 |
| Sellp | Y | List[str] | 五个卖价 |
| Sellv | Y | List[str] | 对应的五个卖盘量 |
| UpHome | Y | str | 上涨家数（对于指数有效） |
| DownHome | Y | str | 下跌家数（对于指数有效） |
| Before5MinNow | Y | str | 5分钟前价值 |
| Average | Y | str | 均价 |
| XsFlag | Y | str | 小数位数 |
| Zangsu | Y | str | 涨跌幅 |
| ZAFPre3 | Y | str | 3日涨幅 |

### 函数原型

```python
def get_market_snapshot(stock_code: str,
                        field_list: List = []) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

market_snapshot = tq.get_market_snapshot(stock_code='688260.SH', field_list=[])
print(market_snapshot)
```

### 返回示例

```json
{
  'ItemNum': '3342',
  'LastClose': '34.21',
  'Open': '33.78',
  'Max': '36.49',
  'Min': '32.50',
  'Now': '35.06',
  'Volume': '122881',
  'NowVol': '1449',
  'Amount': '43068.48',
  'Inside': '60373',
  'Outside': '62509',
  'TickDiff': '0.00',
  'InOutFlag': '2',
  'Jjjz': '0.00',
  'Buyp': ['35.05', '35.04', '35.02', '35.01', '35.00'],
  'Buyv': ['154', '9', '49', '136', '154'],
  'Sellp': ['35.06', '35.07', '35.08', '35.09', '35.10'],
  'Sellv': ['4', '31', '4', '', '139', '4'],
  'UpHome': '0',
  'DownHome': '0',
  'Before5MinNow': '35.15',
  'Average': '35.05',
  'XsFlag': '2',
  'Zangsu': '-0.25',
  'ZAFPre3': '-1.83',
  'ErrorId': '0'
}
```

---

## tq.get_divid_factors - 获取除权除息数据

### 功能说明

根据股票，获取指定时间段内的分红配送数据（除权除息数据）。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 证券代码 |
| start_time | N | str | 起始时间 |
| end_time | N | str | 结束时间 |

### 返回参数

| 参数 | 默认返回 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| Type | Y | str | 类型：1:除权除息，11:扩缩，15:重新调整 |
| Bonus | Y | str | 红利 |
| AlloPrice | Y | str | 配股价 |
| ShareBonus | Y | str | 送股/扩缩股比 |
| Allotment | Y | str | 配股 |

### 函数原型

```python
get_divid_factors(stock_code: str,
                  start_time: str,
                  end_time: str) -> pd.DataFrame:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 获取688318.SH全部分红配送数据
divid_factors = tq.get_divid_factors(
    stock_code='688318.SH',
    start_time='',
    end_time=''
)
print(divid_factors)
```

### 返回示例

```
       Type  Bonus  AllotPrice  ShareBonus  Allotment
Date
2020-09-29    1    6.0         0.0         0.0        0.0
2021-05-27    1   10.0         0.0         0.0        0.0
2022-06-20    1   14.0         0.0         4.0        0.0
2023-06-13    1    5.0         0.0         4.0        0.0
```

---

## tq.get_stock_info - 获取股票基础信息

### 功能说明

根据股票，获取股票基础财务数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 证券代码 |
| field_list | Y | List[str] | 字段筛选，不能为空 |

### 返回参数

| 参数 | 默认返回 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| Name | Y | str | 证券名称 |
| Unit | Y | str | 交易单位 |
| VolBase | Y | str | 量比基准 |
| MinPrice | Y | str | 最小价格变动 |
| XsFlag | Y | str | 价格小数位数 |
| Fz[8] | Y | List[str] | 开收市时间（4段） |
| DelayMin | Y | str | 延时分钟 |
| QHVolBaseRate | Y | str | 期货期权的每手乘数 |
| HKVolBaseRate | Y | str | 港股/日股/新加坡股每手股数 |
| BelongHS300 | Y | str | 是否属于沪深300 |
| BelongHasKQZ | Y | str | 是否含可转债 |
| BelongRZRQ | Y | str | 是否是融资融券标的 |
| BelongHSGT | Y | str | 是否属于沪深股通 |
| IsHKGP | Y | str | 是否是港股 |
| IsQH | Y | str | 是否是期货 |
| IsQQ | Y | str | 是否是期权 |
| IsSTGP | Y | str | 是否是ST股票 |
| IsQuitGP | Y | str | 是否是退市整理板股票 |
| TodayDRFlag | Y | str | 当天是否有除权除息 |
| HSStockKind | Y | str | 沪深京品种类：0:指数，1:A股主板，2:北证A，3:创业板，4:科创板，5:B股，6:债券，7:基金，8:期权，9:其它，10:非沪深京品种 |
| ActiveCapital | Y | str | 流通股（万股） |
| J_zgb | Y | str | 总股本（万股） |
| J_bg | Y | str | B股（万股） |
| J_hg | Y | str | H股（万股） |
| J_zzc | Y | str | 总资产（万元） |
| J_ldzc | Y | str | 流动资产（万元） |
| J_gdzc | Y | str | 固定资产（万元） |
| J_wxzc | Y | str | 无形资产（万元） |
| J_ldfz | Y | str | 流动负债（万元） |
| J_cqfz | Y | str | 少数股东权益（万元） |
| J_zbgjj | Y | str | 资本公积（万元） |
| J_jzc | Y | str | 股东权益/净资产（万元） |
| J_yysy | Y | str | 营业收入（万元） |
| J_yycb | Y | str | 营业成本（万元） |
| J_yszk | Y | str | 应收账款（万元） |
| J_yyly | Y | str | 营业利润（万元） |
| J_tzsy | Y | str | 投资收益（万元） |
| J_jyxjl | Y | str | 经营现金净流量（万元） |
| J_zxjl | Y | str | 总现金净流量（万元） |
| J_ch | Y | str | 存货（万元） |
| J_lyze | Y | str | 利润总额（万元） |
| J_shly | Y | str | 税后利润（万元） |
| J_jly | Y | str | 净利润（万元） |
| J_wfply | Y | str | 未分配利润（万元） |
| J_jyl | Y | str | 净资产收益率 |
| J_mgwfp | Y | str | 每股未分配利润 |
| J_mgsy | Y | str | 每股收益（折算为全年） |
| J_mgsy2 | Y | str | 季报每股收益（财报中提供的每股收益） |
| J_mggjj | Y | str | 每股公积 |
| J_mgjzc | Y | str | 每股净资产 |
| J_mgjzc2 | Y | str | 季报每股净资产（财报中提供的每股收益） |
| J_gdqyb | Y | str | 股东权益 |
| J_gdrs | Y | str | 股东人数 |
| J_HalfYearFlag | Y | str | 报告期（月份：3,6,9,12） |
| J_start | Y | str | 上市日期 |
| tdx_dycode | Y | str | 通达信地域代码 |
| tdx_dyname | Y | str | 通达信地域名称 |
| rs_hycode_sim | Y | str | 通达信行业代码 |
| rs_hyname | Y | str | 通达信行业名称 |
| blockzscode | Y | str | 所属的行业板块指数代码 |
| underly_setcode | Y | str | 标的市场代码 |
| underly_code | Y | str | 标的代码 |

### 函数原型

```python
get_stock_info(cls,
                stock_code: str,
                field_list: List = []) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

fdc = tq.get_stock_info(stock_code='688318.SH', field_list=[])
print(fdc)
```

---

## tq.get_more_info - 获取股票更多信息

### 功能说明

获取指定股票更详细的信息。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 股票代码 |
| field_list | N | List[str] | 字段筛选，传空则返回全部 |

### 返回参数

| 参数 | 默认返回 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| MainBusiness | Y | str | 主营构成 |
| SafeValue | Y | str | 安全值 |
| ShineValue | Y | str | 亮点 |
| ShapeValue | Y | str | 形态：短期形态、中期形态、长期形态编号 |
| TPFlag | Y | str | 停牌标识 |
| ZTPrice | Y | str | 涨停价 |
| DTPrice | Y | str | 跌停价 |
| HqDate | Y | str | 行情日期 |
| fHSL | Y | str | 换手率 |
| fLianB | Y | str | 量比 |
| Wtb | Y | str | 委比 |
| Zsz | Y | str | 总市值 |
| Ltsz | Y | str | 流通市值 |
| vzangsu | Y | str | 量涨幅 |
| Fzhsl | Y | str | 分钟换手 |
| FzAmo | Y | str | 2分钟金额（万元） |
| VOpenZAF | Y | str | 抢筹涨幅 |
| ZAF | Y | str | 涨幅 |
| ZAFYesterday | Y | str | 昨日涨幅 |
| ZAFPre2D | Y | str | 前天涨幅 |
| ZAFPre5 | Y | str | 5日涨幅 |
| ZAFPre10 | Y | str | 10日涨幅 |
| ZAFPre20 | Y | str | 20日涨幅 |
| ZAFPre30 | Y | str | 30日涨幅 |
| ZAFPre60 | Y | str | 60日涨幅 |
| ZAFYear | Y | str | 年初至今涨幅 |
| ZAFPreMyMonth | Y | str | 涨幅（本月） |
| ZAFPreOneYear | Y | str | 涨幅（一年来） |
| Zjl | Y | str | 主力净流入（万元） |
| Zjl_HB | Y | str | 主力净流入（万元） |
| TotalBVol | Y | str | 总买量 |
| TotalSVol | Y | str | 总卖量 |
| BCancel | Y | str | 总撤买量 |
| SCancel | Y | str | 总撤卖量 |
| L2TicNum | Y | str | L2逐笔成交笔数 |
| L2OrderNum | Y | str | L2逐笔委托笔数 |
| FCAmo | Y | str | 封单金额（万元） |
| FCb | Y | str | 封成比 |
| OpenAmo | Y | str | 开盘金额（万元）（A股和板块指数有效） |
| OpenFDE | Y | str | 开盘封单额（万元） |
| OpenAmoPre1 | Y | str | 昨开盘金额（万元） |
| OpenVolPre1 | Y | str | 昨开盘量 |
| CJJEPre1 | Y | str | 昨成交额（万元） |
| CJJEPre3 | Y | str | 3日成交额（万元） |
| FDEPre1 | Y | str | 昨封单额（万元） |
| FDEPre2 | Y | str | 前封单额（万元） |
| ZTGPNum | Y | str | 板块指数的涨停家数 |
| LastStartZT | Y | str | 几天 |
| LastZTHzNum | Y | str | 几板 |
| EverZTCount | Y | str | 连板次数 |
| ConZAFDateNum | Y | str | 连涨天数 |
| YearZTDay | Y | str | 年涨停天数 |
| MA5Value | Y | str | 5日均线 |
| HisHigh | Y | str | 52周最高 |
| HisLow | Y | str | 52周最低 |
| IPO_Price | Y | str | 发行价 |
| More_YJL | Y | str | ETF,LOF 溢价率 |
| BetaValue | Y | str | 贝塔系数 |
| DynaPE | Y | str | 动态市盈率 |
| MorePE | Y | str | 市盈（港股、其他扩展） |
| StaticPE_TTM | Y | str | 市盈TTM |
| DYRatio | Y | str | 股息率 |
| PB_MRQ | Y | str | 市净MRQ |
| IsT0Fund | Y | str | 是否是T+0基金 |
| IsZCZGP | Y | str | 是否是注册制A股 |
| IsKzz | Y | str | 是否是可转债 |
| Kzz_HSCode | Y | str | 可转债对应的正股代码 |
| FreeLtgb | Y | str | 自由流通股 |
| Yield | Y | str | 应计利息(债券)、占款天数(回购) |
| KfEarnMoney | Y | str | 扣非净利润(万元) |
| RDInputFee | Y | str | 研发费用(万元) |
| CashZJ | Y | str | 货币资金(万元) |
| PreReceiveZJ | Y | str | 合同负债(万元) |
| OtherQYJzc | Y | str | 其它权益工具(万元) |
| StaffNum | Y | str | 员工人数 |
| RecentGGJYDate | Y | str | 最近北上大额交易日 |
| RecentHGDate | Y | str | 最近回购预案日 |
| RecentIncentDate | Y | str | 最近股权激励预案日 |
| NoticeDate_Recent | Y | str | 最近业绩预告日 |
| RecentReleaseDate | Y | str | 最近解禁日 |
| RecentDZDate | Y | str | 最近定增日 |
| ReportDate | Y | str | 最近财报公告日 |
| ZTDate_Recent | Y | str | 2年内最近涨停板日期 |
| DTDate_Recent | Y | str | 2年内最近跌停板日期 |
| TopDate_Recent | Y | str | 2年内最近龙虎榜日期 |
| StopJYDate_Recent | Y | str | 最近停牌日 |

> 注意：涨停跌停的判断：用 `get_more_info` 取 FCAmo 来判断涨停跌停，大于 0 是涨停，小于 0 是跌停

### 函数原型

```python
def get_more_info(stock_code: str = '',
                  field_list: List = []):
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

more_info = tq.get_more_info(stock_code='688318.SH', field_list=[])
print(more_info)
```

### 返回示例

```json
{
  'MainBusiness': '软件服务收入',
  'SafeValue': '98',
  'ShineValue': '3',
  'ShapeValue': '101308',
  'TPFlag': '0',
  'ZTPrice': '151.62',
  'DTPrice': '101.08',
  'HqDate': '20260227',
  'fHSL': '0.86',
  'fLianB': '0.89',
  'Wtb': '-0.66',
  'Zsz': '326.91',
  'Ltsz': '326.91',
  'vzangsu': '2.17',
  'Fzhsl': '0.12',
  'FzAmo': '514.92',
  'VOpenZAF': '0.00',
  'ZAF': '1.02',
  'ZAFYesterday': '-1.21',
  'ZAFPre2D': '1.99',
  'ZAFPre5': '-1.56',
  'ZAFPre10': '-3.44',
  'ZAFPre20': '-10.76',
  'ZAFPre30': '-10.13',
  'ZAFPre60': '-1.59',
  'ZAFYear': '-3.54',
  'ZAFPreMyMonth': '-5.23',
  'ZAFPreOneYear': '10.27',
  'Zjl': '0.00',
  'Zjl_HB': '0.00',
  'TotalBVol': '1295.00',
  'TotalSVol': '3555.00',
  'BCancel': '42606.00',
  'SCancel': '40266.00',
  'L2TicNum': '6880',
  'L2OrderNum': '29448',
  'FCAmo': '0.00',
  'FCb': '0.00',
  'OpenAmo': '1069400.00',
  'OpenFDE': '0.00',
  'OpenAmoPre1': '77.93',
  'OpenVolPre1': '61.00',
  'CJJEPre1': '26056.68',
  'CJJEPre3': '89751.03',
  'FDEPre1': '0.00',
  'FDEPre2': '0.00',
  'ZTGPNum': '0',
  'LastStartZT': '0',
  'LastZTHzNum': '0',
  'EverZTCount': '0',
  'ConZAFDateNum': '1',
  'YearZTDay': '0',
  'MA5Value': '126.56',
  'HisHigh': '180.86',
  'HisLow': '83.41',
  'IPO_Price': '107.41',
  'More_YJL': '0.00',
  'BetaValue': '2.31',
  'DynaPE': '133.10',
  'MorePE': '107.56',
  'StaticPE_TTM': '94.99',
  'DYRatio': '0.28',
  'PB_MRQ': '8.82',
  'IsT0Fund': '0',
  'IsZCZGP': '1',
  'IsKzz': '0',
  'Kzz_HSCode': '0',
  'FreeLtgb': '7935.14',
  'Yield': '106.94',
  'KfEarnMoney': '9778.22',
  'RDInputFee': '5894.58',
  'CashZJ': '60954.52',
  'PreReceiveZJ': '11281.48',
  'OtherQYJzc': '0.00',
  'StaffNum': '446',
  'RecentGGJYDate': '0',
  'RecentHGDate': '0',
  'RecentIncentDate': '0',
  'NoticeDate_Recent': '0',
  'RecentReleaseDate': '20230427',
  'RecentDZDate': '0',
  'ReportDate': '20251031',
  'ZTDate_Recent': '20241008',
  'DTDate_Recent': '0',
  'TopDate_Recent': '20250625',
  'StopJYDate_Recent': '0'
}
```

---

## 相关链接

- [初始化与连接管理](./01-initialization.md)
- [订阅与实时更新](./03-subscription.md)
- [返回主目录](../README.md)
