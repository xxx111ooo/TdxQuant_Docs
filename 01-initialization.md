# 初始化与连接管理

本节介绍 TdxQuant 量化投研平台的初始化与连接管理相关 API。

## 目录

- [初始化与连接管理](#初始化与连接管理)
  - [目录](#目录)
  - [tq.initialize - 初始化TQ数据连接](#tqinitialize---初始化tq数据连接)
    - [功能说明](#功能说明)
    - [调用方法](#调用方法)
    - [使用示例](#使用示例)
    - [注意事项](#注意事项)
  - [tq.close - 手动关闭连接](#tqclose---手动关闭连接)
    - [功能说明](#功能说明-1)
    - [使用示例](#使用示例-1)
  - [相关链接](#相关链接)

---

## tq.initialize - 初始化TQ数据连接

### 功能说明

`initialize` 是所有策略连接通达信客户端都必须调用的函数进行初始化。该函数用于建立与通达信客户端的连接，获取行情数据。

### 调用方法

```python
initialize(__file__)  # 所有策略连接通达信客户端都必须调用此函数进行初始化
```

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)
```

### 注意事项

1. `initialize` 函数名不可修改
2. 该函数用于初始化，任何一个策略都必须有该函数

---

## tq.close - 手动关闭连接

### 功能说明

手动关闭与通达信客户端的连接。

### 使用示例

```python
from tqcenter import tq

tq.initialize(__file__)
# ... 使用各种 API ...
tq.close()  # 关闭连接
```

---

## 相关链接

- [行情数据获取](./02-market-data.md)
- [订阅与实时更新](./03-subscription.md)
- [返回主目录](../README.md)
