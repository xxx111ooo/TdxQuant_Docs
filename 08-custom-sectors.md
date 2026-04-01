# 自定义板块管理

本节介绍自定义板块的创建、删除、重命名、清空以及添加股票等管理操作 API。

## 目录

- [自定义板块管理](#自定义板块管理)
  - [目录](#目录)
  - [tq.send\_user\_block - 添加股票到自定义板块](#tqsend_user_block---添加股票到自定义板块)
    - [功能说明](#功能说明)
    - [输入参数](#输入参数)
    - [函数原型](#函数原型)
    - [使用示例](#使用示例)
    - [返回示例](#返回示例)
  - [tq.create\_sector - 创建自定义板块](#tqcreate_sector---创建自定义板块)
    - [功能说明](#功能说明-1)
    - [输入参数](#输入参数-1)
    - [函数原型](#函数原型-1)
    - [使用示例](#使用示例-1)
    - [返回示例](#返回示例-1)
  - [tq.delete\_sector - 删除自定义板块](#tqdelete_sector---删除自定义板块)
    - [功能说明](#功能说明-2)
    - [输入参数](#输入参数-2)
    - [函数原型](#函数原型-2)
    - [使用示例](#使用示例-2)
    - [返回示例](#返回示例-2)
  - [tq.rename\_sector - 重命名自定义板块](#tqrename_sector---重命名自定义板块)
    - [功能说明](#功能说明-3)
    - [输入参数](#输入参数-3)
    - [函数原型](#函数原型-3)
    - [使用示例](#使用示例-3)
    - [返回示例](#返回示例-3)
  - [tq.clear\_sector - 清空自定义板块](#tqclear_sector---清空自定义板块)
    - [功能说明](#功能说明-4)
    - [输入参数](#输入参数-4)
    - [函数原型](#函数原型-4)
    - [使用示例](#使用示例-4)
    - [返回示例](#返回示例-4)
  - [相关链接](#相关链接)

---

## tq.send_user_block - 添加股票到自定义板块

### 功能说明

往指定自定义板块中添加成份股。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| block_code | Y | str | 自定义板块简称 |
| stocks | Y | List[str] | 添加的证券代码列表 |
| show | N | bool | 客户端是否切换至对应板块界面 |

> 说明：
> - block_code 为客户端已有的自定义板块简称，如果不存在则无效果
> - block_code 为空则添加到临时条件股（TJG）
> - 自选股的 block_code 为 ZXG
> - block_code 存在，传入空列表则表示清空该板块所有股票，否则为添加新股票

### 函数原型

```python
send_user_block(block_code: str = '',
                stocks: List[str] = [],
                show: bool = False) -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 添加股票到自定义板块
zxg_result = tq.send_user_block(block_code='CSBK', stocks=['600000.SH', '600004.SH', '000001.SZ', '000002.SZ'])
print(zxg_result)
```

### 返回示例

```json
{'Error': 'Add User Block Completed', 'ErrorId': '0', 'run_id': '1'}
```

---

## tq.create_sector - 创建自定义板块

### 功能说明

在通达信客户端中创建自定义板块。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| block_code | Y | str | 自定义板块简称 |
| block_name | Y | str | 自定义板块名称 |

### 函数原型

```python
create_sector(block_code: str = '',
              block_name: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 创建自定义板块
create_ptr = tq.create_sector(block_code='CSBK2', block_name='测试板块2')
print(create_ptr)
```

### 返回示例

```json
{'Error': '创建CSBK2板块成功', 'ErrorId': '0', 'run_id': '1'}
```

---

## tq.delete_sector - 删除自定义板块

### 功能说明

删除通达信客户端中的自定义板块。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| block_code | Y | str | 自定义板块简称 |

### 函数原型

```python
delete_sector(block_code: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 删除自定义板块
delete_ptr = tq.delete_sector(block_code='CSBK')
print(delete_ptr)
```

### 返回示例

```json
{'Error': '删除CSBK板块成功', 'ErrorId': '0', 'run_id': '1'}
```

---

## tq.rename_sector - 重命名自定义板块

### 功能说明

重命名通达信客户端中的自定义板块。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| block_code | Y | str | 自定义板块简称 |
| block_name | Y | str | 重命名后的自定义板块名称 |

### 函数原型

```python
rename_sector(block_code: str = '',
              block_name: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 重命名自定义板块
rename_ptr = tq.rename_sector(block_code='CSBK', block_name='测试板块重命名')
print(rename_ptr)
```

### 返回示例

```json
{'Error': '重命名CSBK板块成功', 'ErrorId': '0', 'run_id': '1'}
```

---

## tq.clear_sector - 清空自定义板块

### 功能说明

清空指定通达信客户端自定义板块的成份股。

### 输入参数

| 参数 | 是否必填 | 参数类型 | 参数说明 |
|------|----------|----------|----------|
| block_code | Y | str | 自定义板块简称 |

### 函数原型

```python
clear_sector(block_code: str = '') -> Dict:
```

### 使用示例

```python
from tqcenter import tq
tq.initialize(__file__)

# 清空自定义板块
clear_ptr = tq.clear_sector(block_code='CSBK')
print(clear_ptr)
```

### 返回示例

```json
{'Error': '清空CSBK板块成功', 'ErrorId': '0', 'run_id': '1'}
```

---

## 相关链接

- [板块与股票列表](./04-sectors.md)
- [消息与预警](./07-messaging.md)
- [返回主目录](../README.md)
