# 财务数据获取

本节介绍获取财务数据、股票交易数据等相关 API。

## 目录

- [财务数据获取](#财务数据获取)
  - [目录](#目录)
  - [tq.get\_financial\_data - 获取财务数据](#tqget_financial_data---获取财务数据)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [输出参数](#输出参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
  - [tq.get\_financial\_data\_by\_date - 按日期获取财务数据](#tqget_financial_data_by_date---按日期获取财务数据)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [输出参数](#输出参数-1)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-1)
  - [tq.get\_gpjy\_value - 获取股票交易数据](#tqget_gpjy_value---获取股票交易数据)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [函数原型](#函数原型-2)
  - [tq.get\_gpjy\_value\_by\_date - 按日期获取股票交易数据](#tqget_gpjy_value_by_date---按日期获取股票交易数据)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [函数原型](#函数原型-3)
  - [tq.get\_bkjy\_value - 获取板块交易数据](#tqget_bkjy_value---获取板块交易数据)
    - [功能说明](#功能说明-4)
    - [输入参数](#输入参数-4)
    - [函数原型](#函数原型-4)
  - [tq.get\_bkjy\_value\_by\_date - 按日期获取板块交易数据](#tqget_bkjy_value_by_date---按日期获取板块交易数据)
    - [功能说明](#功能说明-5)
    - [输入参数](#输入参数-5)
    - [函数原型](#函数原型-5)
  - [tq.get\_scjy\_value - 获取市场交易数据](#tqget_scjy_value---获取市场交易数据)
    - [功能说明](#功能说明-6)
    - [输入参数](#输入参数-6)
    - [函数原型](#函数原型-6)
  - [tq.get\_scjy\_value\_by\_date - 按日期获取市场交易数据](#tqget_scjy_value_by_date---按日期获取市场交易数据)
    - [功能说明](#功能说明-7)
    - [输入参数](#输入参数-7)
    - [函数原型](#函数原型-7)
  - [tq.get\_gp\_one\_data - 获取股票单个数据](#tqget_gp_one_data---获取股票单个数据)
    - [功能说明](#功能说明-8)
    - [输入参数](#输入参数-8)
    - [使用示例](#使用示例-2)
  - [tq.get\_gb\_info - 获取股本数据](#tqget_gb_info---获取股本数据)
    - [功能说明](#功能说明-9)
    - [输入参数](#输入参数-9)
    - [输出参数](#输出参数-2)
    - [函数原型](#函数原型-8)
    - [使用示例](#使用示例-3)
    - [返回示例](#返回示例)
  - [相关链接](#相关链接)

---

## tq.get_financial_data - 获取财务数据

### 功能说明

根据股票，获取指定时间段内的专业财务数据。与基础财务数据不同，需要先在客户端中下载专业财务数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表，例如 ["600519.SH"] |
| field_list | Y | List[str] | 字段筛选，不能为空，字段名须与系统定义一致 |
| start_time | Y | str | 起始时间，格式 YYYYMMDD，如 '20250101' |
| end_time | N | str | 结束时间，格式 YYYYMMDD，为空表示无结束限制 |
| report_type | N | str | 按截止日期还是公告日期筛选，可选值：'announce_time'（按公告日期筛选），'tag_time'（按报告期筛选），默认 'report_time' |

### 输出参数

财务数据字段非常丰富，包含以下主要类别：

**每股指标**
| 字段 | 类型 | 说明 |
|------|------|------|
| FN1 | double | 基本每股收益 |
| FN2 | double | 扣除非经常性损益每股收益 |
| FN3 | double | 每股未分配利润 |
| FN4 | double | 每股净资产 |
| FN5 | double | 每股资本公积 |
| FN6 | double | 净资产收益率 |
| FN7 | double | 每股经营现金流量 |

**资产负债表**
| 字段 | 类型 | 说明 |
|------|------|------|
| FN8 | double | 货币资金 |
| FN9 | double | 交易性金融资产 |
| FN10 | double | 应收票据 |
| FN11 | double | 应收账款 |
| FN12 | double | 预付款项 |
| FN13 | double | 其他应收款 |
| FN14 | double | 应收关联公司款 |
| FN15 | double | 应收利息 |
| FN16 | double | 应收股利 |
| FN17 | double | 存货 |
| FN21 | double | 流动资产合计 |
| FN40 | double | 资产总计 |
| FN63 | double | 负债合计 |
| FN64 | double | 实收资本（或股本） |
| FN65 | double | 资本公积 |
| FN66 | double | 盈余公积 |
| FN68 | double | 未分配利润 |
| FN72 | double | 所有者权益（或股东权益）合计 |

**利润表**
| 字段 | 类型 | 说明 |
|------|------|------|
| FN134 | double | 净利润 |
| FN230 | double | 营业收入 |
| FN231 | double | 营业利润 |
| FN232 | double | 归属于母公司所有者的净利润 |
| FN233 | double | 扣除非经常性损益后的净利润 |
| FN304 | double | 研发费用 |

**现金流量表**
| 字段 | 类型 | 说明 |
|------|------|------|
| FN98 | double | 销售商品、提供劳务收到的现金 |
| FN107 | double | 经营活动产生的现金流量净额 |
| FN119 | double | 投资活动产生的现金流量净额 |
| FN128 | double | 筹资活动产生的现金流量净额 |

**财务指标**
| 字段 | 类型 | 说明 |
|------|------|------|
| FN159 | double | 流动比率(非金融类指标) |
| FN160 | double | 速动比率(非金融类指标) |
| FN175 | double | 总资产周转率(非金融类指标) |
| FN183 | double | 营业收入增长(%) |
| FN184 | double | 净利润增长(%) |
| FN185 | double | 净资产增长(%) |
| FN199 | double | 销售净利率(%) |
| FN200 | double | 总资产净利率 |
| FN202 | double | 销售毛利率(%)(非金融类指标) |
| FN210 | double | 资产负债率(%) |

### 函数原型

```python
get_financial_data(stock_list: List[str] = [],
                   field_list: List[str] = [],
                   start_time: str = '',
                   end_time: str = '',
                   report_type: str = 'report_time') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

fd = tq.get_financial_data(
    stock_list=['688318.SH'],
    field_list=['FN1', 'FN4', 'FN134', 'FN230'],
    start_time='20250101',
    end_time='20251231'
)
print(fd)
```

---

## tq.get_financial_data_by_date - 按日期获取财务数据

### 功能说明

根据股票，获取指定日期的专业财务数据。与 `get_financial_data` 不同的是，本接口按指定日期筛选数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表 |
| field_list | Y | List[str] | 字段筛选，不能为空 |
| year | Y | int | 指定年份 |
| mmdd | Y | int | 指定月日 |

> 注意：
> - 如果 year 和 mmdd 都为 0，表示最新的财报
> - 如果 year 为 0，mmdd 为小于 300 的数字，表示最近一期向前推 mmdd 期的数据；如果是 331、630、930、1231 这些值，表示最近一期的对应季报数据
> - 如果 mmdd 为 0，year 为一数字，表示最近一期向前推 year 年的同期数据
> - 季报分界点为：0331、0630、0930、1231
> - 需要先在客户端中下载财务数据包

### 输出参数

同 get_financial_data 一样

### 函数原型

```python
get_financial_data_by_date(stock_list: List[str] = [],
                            field_list: List[str] = [],
                            year: int = 0,
                            mmdd: int = 0) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

fd = tq.get_financial_data_by_date(
    stock_list=['688318.SH'],
    field_list=['FN193', 'FN194', 'FN195', 'FN196', 'FN197'],
    year=0,
    mmdd=0
)
print(fd)
```

---

## tq.get_gpjy_value - 获取股票交易数据

### 功能说明

根据股票，获取指定时间段内的股票交易数据。需要先在客户端中下载股票数据包。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表 |
| field_list | Y | List[str] | 字段筛选，不能为空 |
| start_time | N | str | 起始时间 |
| end_time | N | str | 结束时间 |

### 输出数据

| 名称 | 类型 | 说明 |
|------|------|------|
| GP01 | double | 股东人数（户） |
| GP02 | double | 龙虎榜买入总计/卖出总计（万元） |
| GP03 | double | 融资融券：融资余额（万元）、融券余量（股） |
| GP04 | double | 大宗交易：成交均价（元）、成交额（万元） |
| GP05 | double | 增减持：成交均价（元）、变动股数（股） |
| GP06 | double | 陆股通持股量：持股数量（股） |
| GP07 | double | 陆股通市场成交净额：陆股通市场净买入（万元） |
| GP08 | double | 龙虎榜机构（卖方）：卖方机构个数、机构卖出金额（万元） |
| GP09 | double | 龙虎榜机构（买方）：买方机构个数、机构买入金额（万元） |
| GP10 | double | 近3月机构调研：近3月机构调研次数、近3月调研机构数量 |
| GP11 | double | 融资融券2：融资买入额（万元）、融资偿还额（万元） |
| GP12 | double | 融资融券3：融券卖出量（股）、融券偿还量（股） |
| GP13 | double | 融资融券4：融资净买入（万元）、融券净卖出（股） |
| GP14 | double | 涨停数据：涨停金额（万元）、开板次数 |
| GP15 | double | 涨跌停：涨跌停状态、封单金额（万元）<br>涨停取2，曾涨停取1，跌停取-2，曾跌停取-1 |
| GP16 | double | 总市值：总市值（万元） |
| GP17 | double | 龙虎榜营业部数据：买入金额（万元）、卖出金额（万元） |
| GP18 | double | 龙虎榜沪深股通数据：买入金额（万元）、卖出金额（万元） |
| GP19 | double | 每周股票质押数量：无限售股份质押数（万）、有限售股份质押数（万） |
| GP20 | double | 每周股票质押比例：质押比例（%） |
| GP21 | double | 股息率：股息率（%） |
| GP22 | double | 涨跌停：封成比、封流比 |
| GP23 | double | 拟增减持：拟增持数量（万股）、拟减持数量（万股） |
| GP24 | double | 涨停：首次涨停时间、涨停最大封单额（万） |
| GP25 | double | 盘前盘后成交量：开盘成交量（手）、盘后固定成交量（手） |
| GP26 | double | 拟增减持金额：拟增持金额（万元）、拟减持金额（万元） |
| GP27 | double | 人气排名：市场人气排名、行业人气排名 |
| GP28 | double | 股票回购：回购均价（元）、回购数量（万股） |
| GP29 | double | 证券信息：是否复牌日、是否更名日 |
| GP30 | double | 分红送转：派息金额（万元）、送转数量（股） |
| GP31 | double | 转融券：期初余量（股）、期末余量（股） |
| GP32 | double | 转融券：融出数量（股）、融出市值（元） |
| GP33 | double | 跌停数据：跌停金额（万元）、开板次数 |
| GP34 | double | 跌停：首次跌停时间、跌停最大封单额（万） |
| GP35 | double | 增减持2：增持数量（股）、减持数量（股） |
| GP36 | double | 竞价涨停买：买入金额（万元） |
| GP37 | double | 龙虎榜2：上榜类型连续交易日（天） |
| GP38 | double | 涨停相关1：近1年涨停次数、近1年溢价5%次数 |
| GP39 | double | 涨停相关2：近1年首板封板率（%）、近1年次日红盘率（%） |
| GP40 | double | 涨停相关3：近1年连板率（%）、最后涨停时间 |
| GP41 | double | 股权登记日：配股股权登记日 |
| GP42 | double | 龙虎榜专业机构买卖净额：买方成交净额（万元）、卖方成交净额（万元） |
| GP43 | double | 配股实施：配股价格（元）、配股数量（万股） |
| GP44 | double | 股票评分：综合评分 |
| GP45 | double | 评级系数：评级系数 |
| GP46 | double | 拟询价转让：拟转让股数（万股）、拟转让占总股本（%） |

### 函数原型

```python
get_gpjy_value(stock_list: List[str] = [],
               field_list: List[str] = [],
               start_time: str = '',
               end_time: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

gp_val = tq.get_gpjy_value(
    stock_list=['688318.SH'],
    field_list=['GP1', 'GP2', 'GP3', 'GP4', 'GP5'],
    start_time='20250101',
    end_time='20250102'
)
print(gp_val)
```

### 返回示例

```python
{'688318.SH': {'GP3': [{'Date': '20250102', 'Value': ['141405.89', '11113.00']}]}}
```

---

## tq.get_gpjy_value_by_date - 按日期获取股票交易数据

### 功能说明

根据股票，获取指定日期的股票交易数据。需要先在客户端中下载股票数据包。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表 |
| field_list | Y | List[str] | 字段筛选，不能为空 |
| year | Y | int | 指定年份 |
| mmdd | Y | int | 指定月日 |

> 注意：
> - 如果 year 为 0，mmdd 为 0，表示最新数据
> - mmdd 为 1、2、3...，表示倒数第 2、3、4... 个数据
> - 需要先在客户端中下载股票数据包

### 输出参数

同 get_gpjy_value 一样

### 函数原型

```python
get_gpjy_value_by_date(stock_list: List[str] = [],
                       field_list: List[str] = [],
                       year: int = 0,
                       mmdd: int = 0) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

gp_one = tq.get_gpjy_value_by_date(
    stock_list=['688318.SH'],
    field_list=['GP1', 'GP2', 'GP3', 'GP4', 'GP5'],
    year=0, mmdd=0
)
print(gp_one)
```

### 返回示例

```python
{'688318.SH': {'GP1': ['24154.00', '0.00'], 'GP2': ['20574.12', '18728.85'], 'GP3': ['140464.83', '55043.00']}}
```

---

## tq.get_bkjy_value - 获取板块交易数据

### 功能说明

根据板块代码，获取指定时间段内的板块交易数据。需要先在客户端中下载股票数据包。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 板块代码列表 |
| field_list | Y | List[str] | 字段筛选，不能为空 |
| start_time | N | str | 起始时间 |
| end_time | N | str | 结束时间 |

### 输出数据

| 名称 | 类型 | 说明 |
|------|------|------|
| BK05 | double | 市盈率TTM：整体法、算术平均 |
| BK06 | double | 市净率MRQ：整体法、算术平均 |
| BK07 | double | 市销率TTM：整体法、算术平均 |
| BK08 | double | 市现率TTM：整体法、算术平均 |
| BK09 | double | 涨跌数：上涨家数、下跌家数 |
| BK10 | double | 板块总市值（亿元）：整体法、算术平均 |
| BK11 | double | 板块流通市值（亿元）：整体法、算术平均 |
| BK12 | double | 涨停数：涨停家数、曾涨停家数 |
| BK13 | double | 跌停数：跌停家数、曾跌停家数 |
| BK14 | double | 涨停数据：市场高度（不含ST股和未开板新股）、2板及以上涨停个数 |
| BK15 | double | 融资融券：沪深京融资余额（万元）、沪深京融券余额（万元） |
| BK16 | double | 陆股通资金流入：沪股通流入金额（亿元）、深股通流入金额（亿元） |
| BK17 | double | 开盘成交数：开盘成交额（万元）、开盘成交量（万股） |
| BK18 | double | 板块股息率（%）：算数平均、整体法 |
| BK19 | double | 板块自由流通市值（亿元）：整体法、算术平均 |

### 函数原型

```python
get_bkjy_value(stock_list: List[str] = [],
               field_list: List[str] = [],
               start_time: str = '',
               end_time: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

bk_data = tq.get_bkjy_value(
    stock_list=['880660.SH'],
    field_list=['BK5', 'BK6', 'BK7', 'BK8', 'BK9'],
    start_time='20250101',
    end_time='20250102'
)
print(bk_data)
```

### 返回示例

```python
{'880660.SH': {'BK5': [{'Date': '20250102', 'Value': ['55.28', '55.50']}],
'BK6': [{'Date': '20250102', 'Value': ['4.62', '3.79']}],
'BK9': [{'Date': '20250102', 'Value': ['0.00', '35.00']}]}}
```

---

## tq.get_bkjy_value_by_date - 按日期获取板块交易数据

### 功能说明

根据板块代码，获取指定日期的板块交易数据。需要先在客户端中下载股票数据包。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 板块代码列表 |
| field_list | Y | List[str] | 字段筛选，不能为空 |
| year | Y | int | 指定年份 |
| mmdd | Y | int | 指定月日 |

> 注意：
> - 如果 year 为 0，mmdd 为 0，表示最新数据
> - mmdd 为 1、2、3...，表示倒数第 2、3、4... 个数据
> - 需要先在客户端中下载股票数据包

### 输出参数

同 get_bkjy_value 一样

### 函数原型

```python
get_bkjy_value_by_date(stock_list: List[str] = [],
                       field_list: List[str] = [],
                       year: int = 0,
                       mmdd: int = 0) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

bk_one = tq.get_bkjy_value_by_date(
    stock_list=['880660.SH'],
    field_list=['BK9', 'BK10', 'BK11', 'BK12', 'BK13'],
    year=0, mmdd=0
)
print(bk_one)
```

### 返回示例

```python
{'880660.SH': {'BK10': ['6705.83', '191.60'], 'BK11': ['6183.65', '176.68'], 'BK9': ['3.00', '31.00']}}
```

---

## tq.get_scjy_value - 获取市场交易数据

### 功能说明

获取指定时间段内的市场交易数据。需要先在客户端中下载股票数据包。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| field_list | Y | List[str] | 字段筛选，不能为空 |
| start_time | N | str | 起始时间 |
| end_time | N | str | 结束时间 |

### 输出数据

| 名称 | 类型 | 说明 |
|------|------|------|
| SC01 | double | 融资融券：沪深京融资余额（万元）、沪深京融券余额（万元） |
| SC02 | double | 陆股通资金流入：沪股通流入金额（亿元）、深股通流入金额（亿元） |
| SC03 | double | 沪深京涨停股个数：涨停股个数、曾涨停股个数 |
| SC04 | double | 沪深京跌停股个数：跌停股个数、曾跌停股个数 |
| SC05 | double | 上证50股指期货：净持仓（手） |
| SC06 | double | 沪深300股指期货：净持仓（手） |
| SC07 | double | 中证500股指期货：净持仓（手） |
| SC08 | double | ETF基金规模份额数据：ETF基金规模（亿份）、ETF净申赎（亿份） |
| SC09 | double | 沪月新开A股账户：沪月新开A股账户（万户） |
| SC10 | double | 增减持统计：增持额（万元）、减持额（万元） |
| SC11 | double | 大宗交易：溢价的大宗交易额（万元）、折价的大宗交易额（万元） |
| SC12 | double | 限售解禁：限售解禁计划额（亿元）、限售解禁股份实际上市金额（亿元） |
| SC13 | double | 分红：市场总分红额（亿元） |
| SC14 | double | 募资：市场总募资额（亿元） |
| SC15 | double | 打板资金：封板成功资金（亿元）、封板失败资金（亿元） |
| SC16 | double | 龙虎榜：买入总金额（亿元）、卖出总金额（亿元） |
| SC17 | double | 龙虎榜机构数据：买入金额（亿元）、卖出金额（亿元） |
| SC18 | double | 龙虎榜营业部数据：买入金额（亿元）、卖出金额（亿元） |
| SC19 | double | 龙虎榜沪深股通数据：买入金额（亿元）、卖出金额（亿元） |
| SC20 | double | 陆股通净买入：沪股通净买入额（亿元）、深股通净买入额（亿元） |
| SC21 | double | 每周无限售质押率：深市质押率（%）、沪市质押率（%） |
| SC22 | double | 每周有限售质押率：深市质押率（%）、沪市质押率（%） |
| SC23 | double | 连板家数：连板股个数（包含ST和未开板新股）、连板股个数（不含ST股和未开板新股） |
| SC24 | double | 沪深京涨跌停股个数：涨停股个数（不含ST股和未开板新股）、跌停股个数（不含ST股） |
| SC25 | double | 融资融券：沪深京融资买入额（万元）、沪深京融券卖出量（万股） |
| SC26 | double | 每周市场质押比：每周市场质押比例（%） |
| SC27 | double | 央行公开市场净投放：央行公开市场净投放（亿元） |
| SC28 | double | 历史A股新高新低数：历史新高A股股票个数、历史新低A股股票个数 |
| SC29 | double | 120天A股新高新低数：120天新高A股股票个数、120天新低A股股票个数 |
| SC30 | double | 涨停数据：市场高度（不含ST股和未开板新股）、2板以上涨停个数 |
| SC31 | double | 涨跌家数：涨家数（剔除停牌）、跌家数（剔除停牌） |
| SC32 | double | 20天A股新高新低数：20天新高A股股票个数、20天新低A股股票个数 |
| SC33 | double | 市场总封单金额：涨停封单金额（亿元）、跌停封单金额（亿元） |
| SC34 | double | 涨跌股成交量：上涨股成交量（万手）、下跌股成交量（万手） |
| SC35 | double | 涨停数据：换手板家数、回封率（%） |
| SC36 | double | 曾涨跌停股个数：曾涨停股个数（剔除ST股和未开板新股）、曾跌停股个数（剔除ST股） |
| SC37 | double | 转融券：融出市值（亿元）、期末余额（亿元） |
| SC38 | double | ETF基金规模金额数据：ETF基金规模（亿元）、ETF净申赎（亿元） |
| SC39 | double | 涨跌5%家数：涨幅大于等于5%家数、跌幅大于等于5%家数 |
| SC40 | double | 陆股通成交：陆股通成交总额（亿元）、陆股通成交总笔（万笔） |
| SC41 | double | 中证1000股指期货：净持仓（手） |
| SC42 | double | 沪深股通成交金额：沪股通成交总额（亿元）、深股通成交总额（亿元） |

### 函数原型

```python
get_scjy_value(field_list: List[str] = [],
               start_time: str = '',
               end_time: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

sc_val = tq.get_scjy_value(
    field_list=['SC1', 'SC2', 'SC3', 'SC4', 'SC5'],
    start_time='20250101',
    end_time='20250102'
)
print(sc_val)
```

### 返回示例

```python
{'SC1': [{'Date': '20250102', 'Value': ['184712288.00', '999820.06']}],
'SC2': [{'Date': '20250102', 'Value': ['0.00', '0.00']}],
'SC3': [{'Date': '20250102', 'Value': ['67.00', '49.00']}],
'SC4': [{'Date': '20250102', 'Value': ['32.00', '30.00']}]}
```

---

## tq.get_scjy_value_by_date - 按日期获取市场交易数据

### 功能说明

获取指定日期的市场交易数据。需要先在客户端中下载股票数据包。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| field_list | Y | List[str] | 字段筛选，不能为空 |
| year | Y | int | 指定年份 |
| mmdd | Y | int | 指定月日 |

> 注意：
> - 如果 year 为 0，mmdd 为 0，表示最新数据
> - mmdd 为 1、2、3...，表示倒数第 2、3、4... 个数据
> - 需要先在客户端中下载股票数据包

### 输出参数

同 get_scjy_value 一样

### 函数原型

```python
get_scjy_value_by_date(field_list: List[str] = [],
                       year: int = 0,
                       mmdd: int = 0) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

sc_one = tq.get_scjy_value_by_date(
    field_list=['SC6', 'SC7', 'SC8', 'SC9', 'SC10'],
    year=0, mmdd=0
)
print(sc_one)
```

### 返回示例

```python
{'SC10': ['0.00', '181415.13'], 'SC6': ['-30479.00', '0.00'], 'SC7': ['-26449.00', '0.00']}
```

---

## tq.get_gp_one_data - 获取股票单个数据

### 功能说明

根据证券代码，获取股票的单个数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表 |
| field_list | Y | List[str] | 字段筛选，不能为空（如 GO47 表示最新业绩预告本期扣非净利润预计同比增减幅上限） |

### 输出数据

| 名称 | 类型 | 说明 |
|------|------|------|
| GO01 | double | 发行价（元） |
| GO02 | double | 总发行数量（万股） |
| GO03 | double | 一致预期目标价（元） |
| GO04 | double | 一致预期T年度 |
| GO05 | double | 一致预期T年每股收益 |
| GO06 | double | 一致预期T+1年每股收益 |
| GO07 | double | 一致预期T+2年每股收益 |
| GO08 | double | 一致预期T年净利润（万元） |
| GO09 | double | 一致预期T+1年净利润（万元） |
| GO10 | double | 一致预期T+2年净利润（万元） |
| GO11 | double | 一致预期T年营业收入（万元） |
| GO12 | double | 一致预期T+1年营业收入（万元） |
| GO13 | double | 一致预期T+2年营业收入（万元） |
| GO14 | double | 一致预期T年营业利润（万元） |
| GO15 | double | 一致预期T+1年营业利润（万元） |
| GO16 | double | 一致预期T+2年营业利润（万元） |
| GO17 | double | 一致预期T年每股净资产（元） |
| GO18 | double | 一致预期T+1年每股净资产（元） |
| GO19 | double | 一致预期T+2年每股净资产（元） |
| GO20 | double | 一致预期T年净资产收益率（%） |
| GO21 | double | 一致预期T+1年净资产收益率（%） |
| GO22 | double | 一致预期T+2年净资产收益率（%） |
| GO23 | double | 一致预期T年PE |
| GO24 | double | 一致预期T+1年PE |
| GO25 | double | 一致预期T+2年PE |
| GO26 | double | 最新解禁日（YYMMDD格式） |
| GO27 | double | 最新解禁数量（万股） |
| GO28 | double | 下一报告期的预约披露时间 |
| GO29 | double | 最新持股机构家数 |
| GO30 | double | 最新机构持股总量（万股） |
| GO31 | double | 最新持股基金家数 |
| GO32 | double | 最新基金持股量（万股） |
| GO33 | double | 最新总股本（万股） |
| GO34 | double | 最新实际流通A股（万股） |
| GO35 | double | 最新业绩预告：报告期（YYMMDD格式） |
| GO36 | double | 最新业绩预告：本期归母净利润下限（万元） |
| GO37 | double | 最新业绩预告：本期归母净利润上限（万元） |
| GO38 | double | 最新业绩预告：本期归母净利润预计同比增减幅下限（%） |
| GO39 | double | 最新业绩预告：本期归母净利润预计同比增减幅上限（%） |
| GO40 | double | 最新业绩快报：报告期 |
| GO41 | double | 最新业绩快报：归母净利润（万元） |
| GO42 | double | 分红募资：派现总额（万元） |
| GO43 | double | 分红募资：募资总额（万元） |
| GO44 | double | 最新业绩预告：本期扣非净利润下限（万元） |
| GO45 | double | 最新业绩预告：本期扣非净利润上限（万元） |
| GO46 | double | 最新业绩预告：本期扣非净利润预计同比增减幅下限（%） |
| GO47 | double | 最新业绩预告：本期扣非净利润预计同比增减幅上限（%） |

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

## tq.get_gb_info - 获取股本数据

### 功能说明

获取指定股票的股本数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 股票代码 |
| date_list | Y | List[str] | 日期数组 |
| count | Y | int | 日期有效个数 |

> 注意：
> - date_list 传入的日期须从小到大排序
> - date_list 有效数据个数须不小于 count，且不能小于 1

### 输出参数

| 名称 | 类型 | 数据说明 |
|------|------|----------|
| Date | double | 日期 |
| Zgb | double | 总股本 |
| Ltgb | double | 流通股 |

### 函数原型

```python
def get_gb_info(stock_code: str = '',
                date_list: List[str] = [],
                count: int = 1):
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

gb_info = tq.get_gb_info(stock_code='688318.SH', date_list=['20250101', '20250601'], count=2)
print(gb_info)
```

### 返回示例

```python
[{'Date': 20250101, 'Zgb': 182942480.0, 'Ltgb': 182942480.0},
 {'Date': 20250601, 'Zgb': 182942480.0, 'Ltgb': 182942480.0}]
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [板块与股票列表](./04-sectors.md)
- [返回主目录](../README.md)
