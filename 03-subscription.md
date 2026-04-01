# 订阅与实时更新

本节介绍订阅股票实时行情和获取订阅列表的相关 API。

## 目录

- [订阅与实时更新](#订阅与实时更新)
  - [目录](#目录)
  - [tq.subscribe\_hq - 订阅股票实时行情](#tqsubscribe_hq---订阅股票实时行情)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
    - [返回示例](#返回示例)
  - [tq.unsubscribe\_hq - 取消订阅](#tqunsubscribe_hq---取消订阅)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例-1)
  - [tq.get\_subscribe\_hq\_stock\_list - 获取当前订阅的股票列表](#tqget_subscribe_hq_stock_list---获取当前订阅的股票列表)
    - [功能说明](#功能说明-2)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例-2)
  - [tq.subscribe\_quote - 订阅单股行情数据回调](#tqsubscribe_quote---订阅单股行情数据回调)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-2)
    - [使用示例](#使用示例-3)
  - [相关链接](#相关链接)

---

## tq.subscribe_hq - 订阅股票实时行情

### 功能说明

订阅股票实时行情更新。传入回调函数，当订阅的股票有更新时，系统会调用回调函数。最多订阅100只股票。

回调函数格式定义为 `on_data(datas)`，datas 格式为 `{"Code":"XXXXXX.XX","ErrorId":"0"}`

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 订阅的证券代码 |
| callback | Y | str | 回调函数 |

### 函数原型

```python
subscribe_hq(stock_list: List[str] = [], callback = None):
```

### 使用示例

```python
from tqcenter import tq
import json

tq.initialize(__file__)

# 回调函数：收到更新后请求最新的report数据
def my_callback_func(data_str):
    print("Callback received data:", data_str)
    code_json = json.loads(data_str)
    print(f"codes = {code_json.get('Code')}")
    report_ptr = tq.get_report_data(code_json.get('Code'))
    print(report_ptr)
    return None

sub_hq = tq.subscribe_hq(stock_list=['688318.SH'], callback=my_callback_func)
print(sub_hq)

# 收到更新时策略需要正在运行
# while True:
#     time.sleep(1)
```

### 返回示例

```json
{
  "Error": "订阅688318.SH更新成功.",
  "ErrorId": "0",
  "run_id": "1"
}
```

---

## tq.unsubscribe_hq - 取消订阅

### 功能说明

取消股票实时行情订阅。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码 |

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

un_sub_ptr = tq.unsubscribe_hq(stock_list=['688318.SH'])
print(un_sub_ptr)
```

### 返回示例

```json
{
  "Error": "取消全部订阅更新失败.",
  "ErrorId": "0",
  "run_id": "1"
}
```

---

## tq.get_subscribe_hq_stock_list - 获取当前订阅的股票列表

### 功能说明

获得当前策略订阅的股票列表。

### 函数原型

```python
get_subscribe_hq_stock_list():
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

sub_list = tq.get_subscribe_hq_stock_list()
print(sub_list)
```

### 返回示例

```python
['600519.SH']
```

---

## tq.subscribe_quote - 订阅单股行情数据回调

### 功能说明

订阅单只股票的行情数据回调。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | str | 证券代码 |
| callback | Y | callable | 回调函数 |

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

def quote_callback(quote_data):
    print("Quote update:", quote_data)

tq.subscribe_quote(stock_code='600519.SH', callback=quote_callback)
```

---

## 相关链接

- [初始化与连接管理](./01-initialization.md)
- [行情数据获取](./02-market-data.md)
- [返回主目录](../README.md)
