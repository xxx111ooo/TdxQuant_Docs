# 数据处理工具

本节介绍数据处理和导出的相关工具 API。

## 目录

- [数据处理工具](#数据处理工具)
  - [目录](#目录)
  - [tq.price\_df - 提取价格DataFrame](#tqprice_df---提取价格dataframe)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [返回参数](#返回参数)
    - [使用示例](#使用示例)
  - [tq.print\_to\_tdx - 导出因子数据到通达信](#tqprint_to_tdx---导出因子数据到通达信)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例-1)
  - [tq.filter\_dict\_by\_fields - 按字段筛选字典](#tqfilter_dict_by_fields---按字段筛选字典)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [返回参数](#返回参数-1)
    - [使用示例](#使用示例-2)
  - [tq.exec\_to\_tdx - 调用客户端功能](#tqexec_to_tdx---调用客户端功能)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-3)
    - [返回示例](#返回示例)
  - [tq.formula\_format\_data - 格式化K线数据](#tqformula_format_data---格式化k线数据)
    - [功能说明](#功能说明-4)
    - [输入参数](#输入参数-4)
    - [函数原型](#函数原型-2)
    - [使用示例](#使用示例-4)
    - [返回示例](#返回示例-1)
  - [tq.formula\_set\_data - 向通达信公式设置数据](#tqformula_set_data---向通达信公式设置数据)
    - [功能说明](#功能说明-5)
    - [输入参数](#输入参数-5)
    - [函数原型](#函数原型-3)
    - [使用示例](#使用示例-5)
    - [返回示例](#返回示例-2)
  - [tq.formula\_set\_data\_info - 向通达信公式设置数据信息](#tqformula_set_data_info---向通达信公式设置数据信息)
    - [功能说明](#功能说明-6)
    - [输入参数](#输入参数-6)
    - [函数原型](#函数原型-4)
    - [使用示例](#使用示例-6)
    - [返回示例](#返回示例-3)
  - [tq.formula\_get\_data - 获取公式中的设置数据](#tqformula_get_data---获取公式中的设置数据)
    - [功能说明](#功能说明-7)
    - [函数原型](#函数原型-5)
    - [使用示例](#使用示例-7)
    - [返回示例](#返回示例-4)
  - [tq.formula\_zb - 调用技术指标公式](#tqformula_zb---调用技术指标公式)
    - [功能说明](#功能说明-8)
    - [输入参数](#输入参数-7)
    - [函数原型](#函数原型-6)
    - [使用示例](#使用示例-8)
  - [tq.formula\_xg - 调用条件选股公式](#tqformula_xg---调用条件选股公式)
    - [功能说明](#功能说明-9)
    - [输入参数](#输入参数-8)
    - [函数原型](#函数原型-7)
    - [使用示例](#使用示例-9)
  - [tq.formula\_exp - 调用专家系统公式](#tqformula_exp---调用专家系统公式)
    - [功能说明](#功能说明-10)
    - [输入参数](#输入参数-9)
    - [函数原型](#函数原型-8)
    - [使用示例](#使用示例-10)
  - [tq.formula\_process\_mul\_xg - 批量调用选股公式](#tqformula_process_mul_xg---批量调用选股公式)
    - [功能说明](#功能说明-11)
    - [输入参数](#输入参数-10)
    - [函数原型](#函数原型-9)
    - [使用示例](#使用示例-11)
  - [tq.formula\_process\_mul\_zb - 批量调用指标公式](#tqformula_process_mul_zb---批量调用指标公式)
    - [功能说明](#功能说明-12)
    - [输入参数](#输入参数-11)
    - [函数原型](#函数原型-10)
    - [使用示例](#使用示例-12)
  - [相关链接](#相关链接)

---

## tq.price_df - 提取价格DataFrame

### 功能说明

从行情数据中提取价格 DataFrame。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| market_data | Y | dict | 市场数据字典 |
| price_type | N | str | 价格类型：'open' 开盘价，'close' 收盘价，'high' 最高价，'low' 最低价 |

### 返回参数

返回 pandas DataFrame

### 使用示例

```python
from tqcenter import tq
import pandas as pd

tq.initialize(__file__)

# 获取市场数据
market_data = tq.get_market_data(
    stock_list=['600519.SH', '000001.SZ'],
    period='1d',
    count=100
)

# 提取收盘价
close_df = tq.price_df(market_data, price_type='close')
print(close_df)
```

---

## tq.print_to_tdx - 导出因子数据到通达信

### 功能说明

将计算数据导出到通达信客户端展示。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| df_list | Y | list[pd.DataFrame] | 多组数据的 DataFrame 列表，每组对应 1 个 DataFrame |
| sp_name | N | str | 生成 .sp 文件的名称前缀，为空时默认生成 python.sp |
| xml_filename | N | str | 生成的 xml 文件名（需包含 .xml 后缀），建议必填 |
| jsn_filenames | Y | list[str] | 每组数据对应 jsn 文件名列表 |
| vertical | N | int | 纵向排列的 table 组数（≥1），与 horizontal 二选一 |
| horizontal | N | int | 横向排列的 table 组数（≥1），优先级高于 vertical |
| height | N | list[str \| float] | 自定义每组 gridctrl 高度列表 |
| table_names | N | list[str] | 每组展示面板的标题列表 |

> 注意：
> - 每个 DataFrame 第一列为日期（datetime64[ns] 或字符串类型），后续列为因子名称
> - df_list、jsn_filenames 长度必须与 vertical/horizontal 指定的组数完全一致
> - height 参数值为高度占比（如 0.3/"0.3"），表示该面板占整体展示区域的比例
> - 未指定 vertical/horizontal 时，默认 1 组纵向排列展示

### 函数原型

```python
print_to_tdx(df_list: list[pd.DataFrame] = [],
             sp_name: str = "",
             xml_filename: str = "",
             jsn_filenames: list[str] = None,
             vertical: int = None,
             horizontal: int = None,
             height: list[str | float] = None,
             table_names: list[str] = None) -> None:
```

### 使用示例

```python
import pandas as pd
from tqcenter import tq

tq.initialize(__file__)

# 创建示例 DataFrame
df1 = pd.DataFrame({
    'Date': ['2025-01-01', '2025-01-02', '2025-01-03'],
    'Factor1': [1.1, 1.2, 1.3],
    'Factor2': [2.1, 2.2, 2.3]
})

df2 = pd.DataFrame({
    'Date': ['2025-01-01', '2025-01-02', '2025-01-03'],
    'Factor3': [3.1, 3.2, 3.3],
    'Factor4': [4.1, 4.2, 4.3]
})

# 导出数据到通达信
tq.print_to_tdx(
    df_list=[df1, df2],
    sp_name="my_strategy",
    xml_filename="strategy_data.xml",
    jsn_filenames=["factor1.jsn", "factor2.jsn"],
    vertical=2,
    height=[0.4, 0.6],
    table_names=["因子数据1", "因子数据2"]
)
```

---

## tq.exec_to_tdx - 调用客户端功能

### 功能说明

调用通达信客户端的指定功能。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| url | Y | str | 功能调用串或网址 |

> 注意：若是功能串，请以 `http://www.treeid` 开头

### 函数原型

```python
def exec_to_tdx(url: str = ''):
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

exec_res1 = tq.exec_to_tdx(url='http://www.treeid/MAINQH')
exec_res2 = tq.exec_to_tdx(url='http://www.treeid/dlghttp://www.tdx.com.cn')
print(exec_res2)
```

### 返回示例

```json
{
  "ErrorId": "0",
  "Msg": "http://www.treeid/dlghttp://www.tdx.com.cn",
  "run_id": "1"
}
```

---

## tq.filter_dict_by_fields - 按字段筛选字典

### 功能说明

按指定字段筛选字典数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| data_dict | Y | dict | 原始数据字典 |
| fields | Y | List[str] | 要保留的字段列表 |

### 返回参数

返回筛选后的字典

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

# 原始数据
data = {
    'Name': '股票A',
    'Code': '600001.SH',
    'Price': 10.5,
    'Volume': 1000000,
    'Amount': 10500000
}

# 只保留指定字段
filtered = tq.filter_dict_by_fields(data, fields=['Name', 'Code', 'Price'])
print(filtered)
# 输出: {'Name': '股票A', 'Code': '600001.SH', 'Price': 10.5}
```

---

## tq.formula_format_data - 格式化K线数据

### 功能说明

格式化 `get_market_data` 获取的 K 线数据，使其可用于设置公式参数。

> 注意：`get_market_data` 获取的 K 线数据不能直接用于设置公式参数，须先调用 `formula_format_data` 进行格式化

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| data_dict | Y | Dict | get_market_data 获取格式的 K 线 Dict |

### 函数原型

```python
def formula_format_data(data_dict: Dict = {}):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

test_md = tq.get_market_data(stock_list=['688318.SH'], count=5, period='1d')
format_md = tq.formula_format_data(test_md)
print(format_md)
```

### 返回示例

```python
{'688318.SH': [
{'Date': '2026-01-20 00:00:00', 'Amount': 33930.29, 'Volume': 2345401.0, 'Close': 144.4, 'Open': 146.5, 'High': 146.98, 'Low': 142.65},
{'Date': '2026-01-21 00:00:00', 'Amount': 35841.09, 'Volume': 2472760.0, 'Close': 144.77, 'Open': 144.49, 'High': 146.5, 'Low': 143.1}]}
```

---

## tq.formula_set_data - 向通达信公式设置数据

### 功能说明

在调用公式前须先设置公式参数。此接口与 `formula_set_data_info` 作用一样，会互相覆盖。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 股票代码 |
| stock_period | Y | str | K 线周期 |
| stock_data | Y | List | 指定格式的 K 线数据 |
| count | Y | int | 选取的 K 线数量 |
| dividend_type | Y | int | 复权类型 |

> 说明：
> - 需要先在客户端下载对应的盘后数据
> - dividend_type 取值：0 不复权，1 前复权，2 后复权
> - count 为设定 stock_data 中生效的 K 线数据，即 stock_data 中有效数据不能小于 count
> - count 须大于 0，且最大不超过 24000
> - 设置的数据在断开连接前一直生效，后设置的数据会覆盖前面设置的数据

### 函数原型

```python
def formula_set_data(stock_code: str = '',
                    stock_period: str = '1d',
                    stock_data: List = [],
                    count: int = 1,
                    dividend_type: int = 0):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

test_md = tq.get_market_data(stock_list=['688318.SH'], count=5, period='1d')
format_md = tq.formula_format_data(test_md)
formula_set_k = tq.formula_set_data(stock_code='688318.SH', stock_period='1d',
    stock_data=format_md['688318.SH'], count=len(format_md['688318.SH']))
print(formula_set_k)
```

### 返回示例

```json
{'ErrorId': '0', 'Msg': '向通达信公式系统设置数据成功！', 'run_id': '1'}
```

---

## tq.formula_set_data_info - 向通达信公式设置数据信息

### 功能说明

在调用公式前须先设置公式参数。此接口与 `formula_set_data` 作用一样，会互相覆盖。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 股票代码 |
| stock_period | Y | str | K 线周期 |
| start_time | Y | str | 起始时间 |
| end_time | Y | str | 结束时间 |
| count | Y | int | 截取 K 线数量 |
| dividend_type | Y | int | 复权类型 |

> 说明：
> - 需要先在客户端下载对应的盘后数据
> - dividend_type 取值：0 不复权，1 前复权，2 后复权
> - count 为截取最新交易日开始往前的 n 条 K 线，当 count 参数不为 0 时，start_time 和 end_time 失效
> - count=-1 时，获取所有数据；count=-2 时，使用无序列数据
> - 当 count 为 0 时，start_time 和 end_time 生效，指定 K 线为对应时间段内
> - count 最大值为 24000，count 为 -1 时为获取对应股票全部 K 线
> - 设置的数据在断开连接前一直生效，后设置的数据会覆盖前面设置的数据

### 函数原型

```python
def formula_set_data_info(stock_code: str = '',
                    stock_period: str = '1d',
                    start_time: str = '',
                    end_time: str = '',
                    count: int = -1,
                    dividend_type: int = 0):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

formula_set_res = tq.formula_set_data_info(stock_code='688318.SH', stock_period='1d', count=100, dividend_type=1)
print(formula_set_res)
```

### 返回示例

```json
{'ErrorId': '0', 'Msg': '向通达信公式系统设置数据信息成功！', 'run_id': '1'}
```

---

## tq.formula_get_data - 获取公式中的设置数据

### 功能说明

获取目前公式设置中的 K 线数据。使用前须先调用 `formula_set_data` 或 `formula_set_data_info` 设置公式数据。

### 函数原型

```python
def formula_get_data(cls):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

formula_set_res = tq.formula_set_data_info(stock_code='688318.SH', stock_period='1d', count=5, dividend_type=1)
formula_kline = tq.formula_get_data()
print(formula_kline)
```

### 返回示例

```python
{'Code': '688318.SH', 'Data': [
{'Amount': 339302880.0, 'Close': 144.4, 'Date': '2026-01-20 00:00:00', 'High': 146.98, 'Low': 142.65, 'Open': 146.5, 'Volume': 2345401.0},
{'Amount': 358410880.0, 'Close': 144.77, 'Date': '2026-01-21 00:00:00', 'High': 146.5, 'Low': 143.1, 'Open': 144.49, 'Volume': 2472760.0}], 'ErrorId': '0'}
```

---

## tq.formula_zb - 调用技术指标公式

### 功能说明

调用技术指标公式（如 MACD、CCI 等）。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| formula_name | Y | str | 公式名称 |
| formula_arg | Y | str | 公式参数，格式为 "arg1,arg2,arg3,arg4,arg5"，最多支持 16 个参数 |
| xsflag | Y | int | 数据精度，xsflag 小于 0 时返回默认精度，最大可返回 8 位小数 |

> 注意：请确保完整下载对应的盘后数据（或使用 refresh_kline）

### 函数原型

```python
def formula_zb(formula_name: str = '',
               formula_arg: str = '',
               xsflag: int = -1):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

formula_set_res = tq.formula_set_data_info(stock_code='688318.SH', stock_period='1d', count=20, dividend_type=1)
formula_zb = tq.formula_zb(formula_name='MACD', formula_arg='12,26,9')
print(formula_zb)
```

---

## tq.formula_xg - 调用条件选股公式

### 功能说明

调用条件选股公式。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| formula_name | Y | str | 公式名称 |
| formula_arg | Y | str | 公式参数 |

### 函数原型

```python
def formula_xg(formula_name: str = '',
               formula_arg: str = ''):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

formula_xg = tq.formula_xg(formula_name='UPN', formula_arg='3')
print(formula_xg)
```

---

## tq.formula_exp - 调用专家系统公式

### 功能说明

调用专家系统公式。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| formula_name | Y | str | 公式名称 |
| formula_arg | Y | str | 公式参数 |

### 函数原型

```python
def formula_exp(formula_name: str = '',
                formula_arg: str = ''):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

formula_exp = tq.formula_exp(formula_name='CCI', formula_arg='12')
print(formula_exp)
```

---

## tq.formula_process_mul_xg - 批量调用选股公式

### 功能说明

批量调用选股公式。无需使用 `formula_set_data` 和 `formula_set_data_info` 提前设置。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| formula_name | Y | str | 公式名称 |
| formula_arg | Y | str | 公式参数 |
| return_count | Y | int | 设置每个返回值的返回数 |
| return_date | Y | bool | 设置是否返回日期 |
| stock_list | Y | List[str] | 股票代码列表 |
| stock_period | Y | str | K 线周期 |
| start_time | Y | str | 起始时间 |
| end_time | Y | str | 结束时间 |
| count | Y | int | 截取 K 线数量 |
| dividend_type | Y | int | 复权类型 |

> 说明：
> - dividend_type 取值：0 不复权，1 前复权，2 后复权
> - count 为截取最新交易日开始往前的 n 条 K 线，当 count 参数不为 0 时，start_time 和 end_time 失效
> - return_count 可以限制返回个数，正常每个返回值的数据个数应该与 count 相同
> - 对于选股场景，一般只需要返回最后一个数据进行判断股票是否选中，return_count 为 1 即可

### 函数原型

```python
def formula_process_mul_xg(formula_name: str = '',
                           formula_arg: str = '',
                           return_count: int = 1,
                           return_date: bool = False,
                           stock_list: List[str] = [],
                           stock_period: str = '1d',
                           start_time: str = '',
                           end_time: str = '',
                           count: int = 0,
                           dividend_type: int = 0):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

mul_xg_res = tq.formula_process_mul_xg(
    formula_name='UPN',
    formula_arg='3',
    return_count=3,
    return_date=True,
    stock_list=['688318.SH', '600519.SH', '000001.SZ'],
    stock_period='1d',
    count=5,
    dividend_type=1
)
print(mul_xg_res)
```

---

## tq.formula_process_mul_zb - 批量调用指标公式

### 功能说明

批量调用指标公式。无需使用 `formula_set_data` 和 `formula_set_data_info` 提前设置。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| formula_name | Y | str | 公式名称 |
| formula_arg | Y | str | 公式参数 |
| xsflag | Y | int | 数据精度 |
| return_count | Y | int | 设置每个返回值的返回数 |
| return_date | Y | bool | 设置是否返回日期 |
| stock_list | Y | List[str] | 股票代码列表 |
| stock_period | Y | str | K 线周期 |
| start_time | Y | str | 起始时间 |
| end_time | Y | str | 结束时间 |
| count | Y | int | 截取 K 线数量 |
| dividend_type | Y | int | 复权类型 |

### 函数原型

```python
def formula_process_mul_zb(formula_name: str = '',
                           formula_arg: str = '',
                           xsflag: int = -1,
                           return_count: int = 1,
                           return_date: bool = False,
                           stock_list: List[str] = [],
                           stock_period: str = '1d',
                           start_time: str = '',
                           end_time: str = '',
                           count: int = 0,
                           dividend_type: int = 0):
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

mul_zb_res = tq.formula_process_mul_zb(
    formula_name='CYX',
    formula_arg='12',
    return_count=3,
    return_date=True,
    stock_list=['688318.SH', '600519.SH', '000001.SZ'],
    stock_period='1d',
    count=5,
    dividend_type=1
)
print(mul_zb_res)
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [消息与预警](./07-messaging.md)
- [返回主目录](../README.md)
