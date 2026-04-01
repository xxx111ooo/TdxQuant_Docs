# TdxQuant 量化投研平台

## 目录

- [TdxQuant 量化投研平台](#tdxquant-量化投研平台)
  - [目录](#目录)
  - [API 参考文档](#api-参考文档)
  - [简介](#简介)
  - [运行环境要求](#运行环境要求)
  - [核心功能](#核心功能)
  - [应用场景](#应用场景)
  - [核心优势](#核心优势)
  - [安装 Python 及开发环境](#安装-python-及开发环境)
    - [1. 安装 Python 环境](#1-安装-python-环境)
    - [2. 安装 IDE](#2-安装-ide)
      - [2.1 安装 Python 插件](#21-安装-python-插件)
      - [2.2 选择 Python 解释器](#22-选择-python-解释器)
      - [2.3 常用库安装](#23-常用库安装)
      - [2.4 VSCode 调试配置](#24-vscode-调试配置)
  - [安装通达信终端并获取数据](#安装通达信终端并获取数据)
    - [用户 py 文件的位置](#用户-py-文件的位置)
    - [1. 安装通达信终端](#1-安装通达信终端)
    - [2. 使用VSCode集成环境](#2-使用vscode集成环境)
      - [2.1 使用VSCode运行py](#21-使用vscode运行py)
      - [2.2 使用VSCode编辑新文档](#22-使用vscode编辑新文档)
  - [快速开始：第一个策略](#快速开始第一个策略)
    - [策略说明](#策略说明)
    - [步骤分解](#步骤分解)

## API 参考文档

API 文档已拆分为多个独立文件，便于维护和阅读：

- [初始化与连接管理](docs/01-initialization.md)
- [行情数据获取](docs/02-market-data.md)
- [订阅与实时更新](docs/03-subscription.md)
- [板块与股票列表](docs/04-sectors.md)
- [财务数据获取](docs/05-financial.md)
- [交易日历](docs/06-calendar.md)
- [消息与预警](docs/07-messaging.md)
- [自定义板块管理](docs/08-custom-sectors.md)
- [缓存与数据刷新](docs/09-cache.md)
- [特殊信息获取](docs/10-special-info.md)
- [交易接口](docs/11-trading.md)
- [数据处理工具](docs/12-data-tools.md)
- [常量附录](docs/13-constants.md)
- [量化交易入门](docs/14-quantitative-trading.md)
- [策略示例](docs/15-examples.md)

## 简介

TdxQuant是由深圳市财富趋势科技股份有限公司研发的专业量化投研平台，专注于为国内量化投资者提供从策略研究到投资决策的全流程解决方案。

平台以高效、简洁为核心设计理念，致力于降低量化交易门槛，提升策略开发与执行的效率。
依托通达信近三十余年在金融科技领域的深厚积累，TdxQuant集成了完备的实时和历史行情数据、金融数据库及稳定的交易系统基础设施，为策略的研发、回测、验证和执行提供了坚实可靠的技术支持。

平台采用分层化、模块化的服务体系，可灵活适配从高校学生、独立研究者、个人投资者到专业机构等不同用户的需求，实现策略构思到交易落地的无缝衔接。

## 运行环境要求

运行 TdxQuant 程序前，需预先启动支持 TQ 策略功能的通达信金融终端（如专业研究版等）。

## 核心功能

TdxQuant 以 tqcenter 行情模块为核心，为量化交易者提供高效的数据服务：

- **行情数据**：实时与历史的快照、K线、分笔（Tick）数据
- **基本面数据**：除权除息、基本财务、专业财务、股票交易数据、市场数据等
- **新股和合约信息**：标的基础信息、可转债、新股申购等
- **分类数据**：市场类型、行业分类、自定义板块

## 应用场景

TdxQuant提供覆盖量化投研全流程的核心功能模块，主要应用场景包括：

1. **策略研发与历史回测**

   平台提供"即用型"标准化数据。所有历史与实时数据均在服务端完成清洗、对齐，并预加载至客户端。支持用户快速获取指定时间维度的历史数据，并进行策略信号计算与回测分析。既提供复权因子，也提供各种类型的复权后的数据。

2. **实时监控与信号预警**

   支持实时行情数据订阅，用户可基于自定义的指标与因子模型进行在线计算。当预设条件触发时，系统通过信号接口实时推送预警信息至客户端，助力研究者及时捕捉市场动态与交易机会。

3. **交易模拟与实盘执行**

   平台构建了完整的策略交易闭环，提供模拟交易、券商实盘等两种执行环境。
   - 模拟交易：在仿真市场环境中，使用实时行情数据对策略进行持续跟踪与验证，评估其实际表现，全程无资金风险。
   - 实盘交易：通过稳定的交易总线，安全对接券商报盘系统，实现策略信号的自动化、高可靠性下单与交易管理。

## 核心优势

TdxQuant是一款集金融数据与策略投研工具于一体的量化平台，结构清晰，简洁易上手，数据获取快捷，算法资源丰富。我们的目标是为投资者提供开箱即用的完整解决方案。

1. **全方位保障策略安全与自主**

   支持策略在本地IDE环境中开发与运行，保障代码安全与私密。分离式模块化架构，策略的编码和调试更加自由和灵活。

2. **大幅降低量化交易门槛**

   提供高质量、高精度、快速接入的金融元数据。支持多种策略类型的便捷编写、回测、模拟与实盘。

3. **助力构建专业量化成长路径**

   通达信量化平台通过"投资学院"系统学习量化交易相关知识体系，通过"宽客社区"交流心得、解答疑问。全程助力用户从入门到精通，成为专业的量化投资者。

## 安装 Python 及开发环境

TdxQuant 支持 64位 Python 3.7、3.8、3.9、3.10、3.11、3.12、3.13 等版本。

### 1. 安装 Python 环境

安装 Python：建议使用 Python 3.7 及以上版本
- 下载地址：Python 官网
- 特别提示：安装时候务必勾选 Add Python to PATH（将Python添加到环境变量）

### 2. 安装 IDE

建议使用 VSCode 或 PyCharm
- 下载地址：Visual Studio Code 官网

#### 2.1 安装 Python 插件

VSCode 安装好后，在 VSCode 终端-扩展-输入下文，分别添加相关扩展：
- 简体中文
- python

#### 2.2 选择 Python 解释器

使用 Ctrl+Shift+P 快捷键打开 command palette 窗口，输入关键 python select 并找 Python: Select Interpreter 一项， 点击该项并在随后弹出 Python 解释器列表中选择目标解释器

#### 2.3 常用库安装

在 VSCode 终端-扩展-分别输入下文，常用库建议安装：
```bash
pip install numpy -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install pandas -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install backtrader -i https://pypi.tuna.tsinghua.edu.cn/simple
pip install vectorbt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

#### 2.4 VSCode 调试配置

在 VSCode 中打开要调试的文件（如 tdxdemo.py），在代码行号左侧单击，出现红点即表示断点已设置。选择调试配置：点击左侧活动栏的"运行和调试"图标（或按 Ctrl+Shift+D），选择并启动调试配置（调试器类型选择 "Python Debugger"）。自动生成配置：完成以上步骤后，VSCode 会自动在项目根目录创建一个 .vscode 文件夹，并在里面生成 launch.json 文件。此时，调试下拉菜单就会出现，默认选中了"Python 文件"这个配置。启动调试：按 F5 或点击绿色的"开始调试"按钮。

## 安装通达信终端并获取数据

### 用户 py 文件的位置

在策略管理器界面，点击[文件位置]
- 用户的py文件一般在客户端PYPlugins下面的user目录下面
- py运行过程的生成的文件一般在PYPlugins下面的data和file目录下

### 1. 安装通达信终端

1.1 下载地址
- 内测版下载入口：通达信金融终端内测版
- 正式版下载入口：通达信金融终端64位版、通达信专业研究版

1.2 登录通达信金融终端

1.3 系统-盘后数据下载
- 进行日线和分钟线等数据下载

### 2. 使用VSCode集成环境

#### 2.1 使用VSCode运行py
- 2.1.1 打开py文件：VS Code 中点击打开一个本地文件夹，"文件>打开文件"
- 2.1.2 运行py文件

在VSCode中打开通达信终端目录../PYPlugins/user文件夹，运行tdxdata_test.py文件

注意：客户端安装目录下面../PYPlugins/user文件夹中的tqcenter.py是最主要的TQData支撑文件，请勿修改或删除，否则需要重新下载

#### 2.2 使用VSCode编辑新文档
- 2.2.1 新建py文件：在打开的文件夹中鼠标右键创建新.py文件，文件名例如tdxdemo.py
- 2.2.2 编辑py文件

## 快速开始：第一个策略

### 策略说明
如果运行时间点价格高出昨收5%, 则进入涨幅选股板块，否则清空该板块

### 步骤分解
1. 客户端新增自定义板块
2. 在VSCode里面运行以下python代码

```python
import pandas as pd
import numpy as np
from datetime import datetime
from tqcenter import tq

# 初始化tq
tq.initialize(__file__)

# 1. 基础配置
batch_codes = tq.get_stock_list_in_sector('通达8')  # 目标板块
start_time = "20251025"  # 数据起始日期
target_end = datetime.now().strftime("%Y%m%d")  # 数据结束日期（当前日期）
target_gain = 5.0  # 目标涨幅
target_block_name = 'ZFXG'  # 目标自定义板块名称

# 2. 获取并整理收盘价数据
df_real = tq.get_market_data(
    field_list=['Close'],
    stock_list=batch_codes,
    start_time=start_time,
    end_time=target_end,
    dividend_type='front',  # 前复权
    period='1d',  # 日线
    fill_data=True  # 填充缺失数据
)

# 转换为「日期×股票代码」的收盘价宽表
close_df = tq.price_df(df_real, 'Close', column_names=batch_codes)

# 3. 核心：计算当日相较于昨日的涨幅（%）
# 昨日收盘价（向下平移 1 行）
prev_close = close_df.shift(1)
# 计算涨幅：当日收盘-昨日收盘/昨日收盘×100%
daily_gain = (close_df - prev_close) / prev_close * 100

# 4. 筛选符合条件的股票（最新交易日涨幅超target_gain%）
latest_date = daily_gain.index[-1]  # 最新交易日
latest_daily_gain = daily_gain.loc[latest_date]  # 每只股票最新交易日的涨幅
# 筛选条件：涨幅 > target_gain%（排除NaN，避免数据异常）
target_stocks = latest_daily_gain[latest_daily_gain > target_gain].sort_values(ascending=False)
target_stocks_list = target_stocks.index.tolist()  # 提取符合条件的股票代码列表

# 5. 结果输出与自定义板块操作

print(f"\n=== 筛选结果（当日涨幅＞{target_gain}%）===")
if not target_stocks.empty:
    # ===================== 模块1：打印筛选结果 =====================
    print("【模块1：打印筛选结果】")
    print(f"符合条件的股票共 {len(target_stocks)} 只：")
    print(f"{'股票代码':<12} {'昨日收盘':<12} {'当日收盘':<12} {'当日涨幅':<10}")
    print("-" * 50)
    for stock_code, gain in target_stocks.items():
        prev_price = prev_close.loc[latest_date, stock_code]
        curr_price = close_df.loc[latest_date, stock_code]
        print(f"{stock_code:<12} {prev_price:<12.2f} {curr_price:<12.2f} {gain:<.2f}%")
    print("-" * 50)

    # ===================== 模块2：添加至自定义板块 =====================
    try:
        print("【模块2：自定义板块操作】")
        tq.send_user_block(block_code=target_block_name, stocks=target_stocks_list, show=True)
        print(f"已成功将股票添加至自定义板块「{target_block_name}」")
    except Exception as e:
        print(f"添加自定义板块失败：{e}")
    print("-" * 50)

else:
    # ===================== 模块1：打印空结果 =====================
    print("【模块1：打印筛选结果】")
    print(f"暂无当日涨幅＞{target_gain}%的股票")
    print("-" * 50)

    # ===================== 模块2：清空自定义板块 =====================
    try:
        print("【模块2：自定义板块操作】")
        tq.send_user_block(block_code=target_block_name, stocks=[], show=True)
        print(f"已清空自定义板块「{target_block_name}」")
    except Exception as e:
        print(f"清空自定义板块失败：{e}")
    print("-" * 50)
```
