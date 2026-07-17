

  

> 本文通过 SICP 3.5 节中的经典例子：

> **“寻找 10000 ～ 1000000 区间内第二个素数”**

>

> 分析 Stream 如何通过以下机制，实现**“不提前计算全部数据”**：

>

> - **延迟求值**（Lazy Evaluation）

> - **流生成器**（Stream Generator）

> - **流过滤器**（Stream Filter）

> - **按需访问**（Demand-driven Computation）

  

---

  

## 1. 示例代码

  

SICP 中的经典代码：

  

```javascript

head(

  stream_tail(

    stream_filter(is_prime, stream_enumerate_interval(10000, 1000000))

  )

);

```

  

### 1.1 代码功能

  

**目标**：从 `10000 ~ 1000000` 这个整数区间中：

  

1. 生成整数流

2. 筛选素数

3. 跳过第一个素数

4. 获取第二个素数

  

**执行结果**：`10009`

  

---

  

## 2. 整体执行流程

  

整个程序可以看成一个**数据处理流水线**：

  

```mermaid

flowchart LR

A[stream_enumerate_interval<br/>生成整数流]

B[stream_filter<br/>过滤素数]

C[stream_tail<br/>跳过第一个结果]

D[head<br/>获取当前元素]

  

A --> B --> C --> D

```

  

实际的数据变化如同水流：

  

```mermaid

flowchart TD

A["整数流<br/><br/>10000<br/>10001<br/>10002<br/>10003<br/>..."]

B["过滤器<br/>is_prime"]

C["素数流<br/><br/>10007<br/>10009<br/>10037<br/>..."]

D["跳过第一个"]

E["返回结果<br/><br/>10009"]

  

A --> B --> C --> D --> E

```

  

---

  

## 3. 第一个核心结构：流生成器

  

### 3.1 `stream_enumerate_interval`

  

代码实现：

  

```javascript

function stream_enumerate_interval(low, high) {

  return low > high

    ? null

    : pair(low, () => stream_enumerate_interval(low + 1, high));

}

```

  

---

  

## 4. 普通列表和 Stream 的区别

  

### 📦 普通列表

  

如果生成的是数组：

  

```javascript

[10000, 10001, 10002, ...1000000];

```

  

**执行过程**：

  

```mermaid

flowchart LR

A[调用函数]

B[生成100万个数字]

C[保存到内存]

D[开始筛选]

  

A --> B --> C --> D

```

  

> **问题**：

>

> - 数据全部生成

> - 内存占用大

> - 即使只需要第二个素数，也生成全部数字

  

### 🌊 Stream

  

Stream **不保存**完整序列。它保存的是：`当前元素 + 下一步计算方法`

  

**结构**：

  

```mermaid

flowchart TD

A[Stream]

B[head]

C[tail]

  

B --> D[10000]

C --> E["()=>生成下一个元素"]

  

A --> B

A --> C

```

  

因此，下面这段代码：

  

```javascript

pair(10000, () => stream_enumerate_interval(10001, 1000000));

```

  

**实际表示**：

  

```mermaid

flowchart LR

A["当前元素<br>10000"]

B["未来计算<br>stream_enumerate_interval(10001,...)"]

A --> B

```

  

---

  

## 5. 为什么需要 `() =>` ?

  

> 这是 Stream 的核心。

  

### 🚨 情况 1：立即计算

  

代码：

  

```javascript

pair(10000, stream_enumerate_interval(10001, 1000000));

```

  

**执行逻辑**：

  

```mermaid

flowchart TD

A[创建pair]

B[计算10001]

C[计算10002]

D[计算10003]

E[一直计算到1000000]

  

A --> B --> C --> D --> E

```

  

**结果**：提前生成整个序列。

  

### ⏳ 情况 2：延迟计算

  

代码：

  

```javascript

pair(10000, () => stream_enumerate_interval(10001, 1000000));

```

  

**执行逻辑**：

  

```mermaid

flowchart TD

A[创建Stream]

B[保存10000]

C[保存计算函数]

D[等待需要时执行]

  

A --> B

A --> C

C --> D

```

  

---

  

## 6. 第二个核心结构：`stream_filter`

  

代码实现：

  

```javascript

function stream_filter(pred, stream) {

  return pred(head(stream))

    ? pair(head(stream), () => stream_filter(pred, stream_tail(stream)))

    : stream_filter(pred, stream_tail(stream));

}

```

  

**作用**：

  

- **输入**：`10000, 10001, 10002, 10003, ...`

- **输出**：`10007, 10009, 10037, ...`

  

---

  

## 7. 真实代码执行过程

  

执行以下命令：

  

```javascript

stream_filter(is_prime, stream_enumerate_interval(10000, 1000000));

```

  

### 🔍 第一次检查

  

- **当前**：`10000`

- **执行**：`is_prime(10000)`

- **结果**：`false`

  

```mermaid

flowchart LR

A[10000]

B[is_prime]

C[不是素数]

D[继续调用stream_tail]

  

A --> B --> C --> D

```

  

### 🔍 第二次检查

  

- **生成**：`10001`

- **判断**：`false`

- **动作**：继续。

  

### 🚀 不断推进

  

最终推导过程如下：

  

```text

10000  ×

10001  ×

10002  ×

...

10007  √

```

  

找到第一个素数！此时返回：

  

```mermaid

flowchart TD

A[Stream]

B[head = 10007]

C[tail = 一个函数<br/>继续寻找下一个素数]

  

A --> B

A --> C

```

  

> **注意**：此时 `10009`, `10037`, `10039` **都还没有计算**。

  

---

  

## 8. 第三个核心结构：`stream_tail`

  

代码实现：

  

```javascript

function stream_tail(stream) {

  return tail(stream)();

}

```

  

**作用**：执行之前保存的计算函数。

  

当前状态：

  

```text

10007

 |

 tail()

 |

 找下一个素数

```

  

调用 `stream_tail(stream)` 之后，继续推进：

  

```text

10008 ×

10009 √

```

  

**得到**：`10009`

  

**执行过程**：

  

```mermaid

sequenceDiagram

participant S as Stream

participant T as stream_tail

participant F as 计算函数

  

S->>T: 请求tail

T->>F: 执行延迟函数

F->>F: 搜索下一个素数

F-->>T: 返回10009

```

  

---

  

## 9. 第四个核心结构：`head`

  

代码实现：

  

```javascript

head(stream);

```

  

**作用**：获取当前元素。

  

此时 Stream 状态：

  

- **head** = `10009`

- **tail** = `下一次计算函数`

  

执行 `head(stream)`，返回：`10009`。

  

---

  

## 10. 四个结构如何组合？

  

整体关系图：

  

```mermaid

flowchart TD

A[stream_enumerate_interval<br/>数据生成]

B["延迟函数<br/>(()=>...)"]

C[stream_filter<br/>条件筛选]

D[stream_tail<br/>推进计算]

E[head<br/>获取结果]

  

A --> B

B --> C

C --> D

D --> E

```

  

---

  

## 11. Stream 的本质

  

不要把 Stream 理解成：

  

```javascript

[1, 2, 3, 4, 5, ...]

```

  

而应该理解成：

  

```mermaid

flowchart LR

A[当前数据]

B[下一步计算方法]

  

A --> B

```

  

即：

  

> **Stream = 数据 + 延迟计算**

  

---

  

## 12. Stream 与 List 对比

  

| 特性         | List (普通列表) | Stream (流)    |

| :----------- | :-------------- | :------------- |

| **数据生成** | 一次生成全部    | 按需生成       |

| **head**     | 已经存在        | 立即可取       |

| **tail**     | 已经计算        | 保存计算函数   |

| **空间**     | 保存全部数据    | 只保存需要部分 |

| **计算方式** | 立即计算        | 延迟计算       |

  

---

  

## 13. 最终理解

  

这个例子真正想表达的不是：

  

> “如何寻找第二个素数。”

  

而是：

  

> **“如何通过多个简单函数组合，构造一个按需计算的数据处理系统。”**

  

**核心结构**：

  

```mermaid

flowchart LR

A[数据生成]

B[延迟保存]

C[条件过滤]

D[按需推进]

E[结果获取]

  

A --> B --> C --> D --> E

```

  

**最终效果**：

  

> 只计算真正需要的数据。

  

**这就是 SICP Stream 的核心思想。**

  

```

  

```