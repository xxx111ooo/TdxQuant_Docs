# 消息与预警

本节介绍发送消息、预警信息、文件以及回测数据到通达信客户端的相关 API。

## 目录

- [消息与预警](#消息与预警)
  - [目录](#目录)
  - [tq.send\_message - 发送消息到通达信客户端](#tqsend_message---发送消息到通达信客户端)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
  - [tq.send\_file - 发送文件路径到主程序](#tqsend_file---发送文件路径到主程序)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-1)
  - [tq.send\_warn - 发送预警信息到主程序](#tqsend_warn---发送预警信息到主程序)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [函数原型](#函数原型-2)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例)
  - [tq.send\_bt\_data - 发送回测数据到主程序](#tqsend_bt_data---发送回测数据到主程序)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [函数原型](#函数原型-3)
    - [使用示例](#使用示例-3)
    - [返回示例](#返回示例-1)
  - [相关链接](#相关链接)

---

## tq.send_message - 发送消息到通达信客户端

### 功能说明

发送消息给通达信客户端的 TQ 策略界面。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| msg_str | Y | str | 消息字符串 |

> 注意：传入的字符串使用 `|` 可以让客户端将其分为两条，用 `\n` 也可以分行显示

### 函数原型

```python
send_message(msg_str: str) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

msg_str = "这是第一行\n这是第二行"
tq.send_message(msg_str)
```

---

## tq.send_file - 发送文件路径到主程序

### 功能说明

往通达信客户端发送文件名，可由 TQ 策略数据浏览中打开。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| file | Y | str | 文件路径 |

> 注意：
> - 文件放于 `PYPlugins\file\` 文件夹中时，file 可仅传入文件名
> - 文件放于其他位置时，file 需要传入绝对路径
> - 目前支持的文件类型：txt, pdf, html

### 函数原型

```python
send_file(file: str) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

file = "test.txt"
tq.send_file(file)
```

---

## tq.send_warn - 发送预警信息到主程序

### 功能说明

发送预警信息到主程序。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_list | Y | List[str] | 证券代码列表 |
| time_list | Y | List[str] | 时间列表 |
| price_list | N | List[str] | 现价列表 |
| close_list | N | List[str] | 收盘价列表 |
| volum_list | N | List[str] | 成交额列表 |
| bs_flag_list | N | List[str] | 买卖标志：0 买入，1 卖出，2 未知 |
| warn_type_list | N | List[str] | 预警类型：0 常规预警（目前仅支持） |
| reason_list | N | List[str] | 预警原因 |
| count | N | int | 有效数据个数 |

> 注意：
> - price_list、close_list、volum_list、bs_flag_list、warn_type_list 均要求为纯数字字符串 List
> - bs_flag_list：0 买入，1 卖出，2 未知，长度小于 count 的会自动补为 2
> - reason_list 每个元素有效长度 25 个汉字（50 个英文）
> - count 限定入参中每个 list 中的有效数据个数，即每个 list 前 count 个数据会传给客户端
> - stock_list 与其他 list 的元素数据是一一对应的

### 函数原型

```python
send_warn(stock_list: List[str] = [],
          time_list: List[str] = [],
          price_list: List[str] = [],
          close_list: List[str] = [],
          volum_list: List[str] = [],
          bs_flag_list: List[str] = [],
          warn_type_list: List[str] = [],
          reason_list: List[str] = [],
          count: int = 1) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

warn_res = tq.send_warn(
    stock_list=['688318.SH', '688318.SH', '600519.SH'],
    time_list=['20251215141115', '20251215142100', '20251215143101'],
    price_list=['123.45', '133.45', '1823.45'],
    close_list=['122.50', '132.50', '1822.50'],
    volum_list=['1000', '2000', '15000'],
    bs_flag_list=['0'],
    warn_type_list=['0'],
    reason_list=['价格突破预警', '收盘价突破预警线', '成交量突破预警线'],
    count=3
)
print(warn_res)
```

### 返回示例

```json
{'Error': '发送预警信号成功', 'ErrorId': '0', 'run_id': '1'}
```

---

## tq.send_bt_data - 发送回测数据到主程序

### 功能说明

往客户端发送指定股票的回测数据。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| stock_code | Y | List[str] | 证券代码 |
| time_list | Y | List[str] | 时间列表 |
| data_list | N | List[List[str]] | 回测数据列表 |
| count | N | int | 有效数据个数 |

> 注意：
> - data_list 为二维 List，每个子元素对应 time_list 的一个元素时间点
> - 每个子元素最多有 16 个有效纯数字字符串，即 data_list 的每个子 List 的前 16 个数据为一个时间点的有效数据
> - count 限定入参中每个 list 中的有效数据个数，即每个 list 前 count 个数据会传给客户端

### 函数原型

```python
send_bt_data(stock_code: str = '',
             time_list: List[str] = [],
             data_list: List[List[str]] = [],
             count: int = 1) -> Dict:
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)

bt_data = tq.send_bt_data(
    stock_code='688318.SH',
    time_list=['20251215141115'],
    data_list=[['11']],
    count=1
)
print(bt_data)
```

### 返回示例

```json
{'Error': '发送回测结果成功', 'ErrorId': '0', 'run_id': '1'}
```

---

## 相关链接

- [订阅与实时更新](./03-subscription.md)
- [返回主目录](../README.md)
