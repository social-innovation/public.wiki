## 目的

行为传播网络用于对特定行为或特定表征在人群中传播的现象与规律进行建模，从而支持宏观上的量化分析。达到以下目的：

1. 探索行为传播随着时间推移，具有特定行为的节点在数量上的变化规律
2. 探索怎样的关系类型对数量变化的影响最大

研究方法主要是回归分析，数值预测，图论算法。


## 相关文档

传播网络构建分析工作推进摘要(2017-10-30)  
https://shimo.im/docs/XEtcl0HieoEGEhTA

传播网络可视化建模与实现建议  
https://shimo.im/docs/0IbipQY3lPwxlLas

传播网络可视化探索内容  
https://shimo.im/docs/7iTbu797tMAkK5or?r=GJ1P0E


## 可视化建模

以下数据结构建模针对数据可视化需要考虑，不完全等同于在其他场景下（数据持久化，算法）的数据结构。

为便于阅读，数据结构以 yaml 形式表示（等价于 json）

### 节点（人）

一般来说，传播网络中的节点就是具有特定行为的人。每个人会重复进行若干次特定行为。

```yaml
point:
  id: <string> # 字符串，节点唯一标识
  name: <string> # 字符串，节点的名称
  location:
    lng: <number> # 数值，经度
    lat: <number> # 数值，纬度
  action_times: [<datetime>] # 时间值数组，记录特定行为在此节点上先后发生的时间
```

### 关系类型

节点之间的关系具有不同的类型，每种关系类型具有不一样的权重。

```yaml
relation_type:
  name: <string> # 字符串，关系类型的名称
  weight: <number> # 数值，关系类型的权重
```

### 关系

节点之间的关系，两个节点之间有可能存在多个不同类型关系

```yaml
relation:
  from: <string> # 字符串，关系起点的节点 id，对应 point.id
  to: <strimg> # 字符串，关系终点的节点 id，对应 point.id
  type: <string> # 字符串，关系类型，对应 relation_type.name
```

### 圈子

具有某一类特定数学特征的节点形成圈子。圈子中所包括的节点**必须能够形成连通图**，在此基础上，圈子中的节点可以被“折叠”为一个节点。

```yaml
group:
  id: <string> # 字符串，圈子的唯一标识
  name: <string> # 字符串，圈子的名称
  points: [<string>] # 字符串数组，圈子中包含的节点 id，对应 points.id
```

