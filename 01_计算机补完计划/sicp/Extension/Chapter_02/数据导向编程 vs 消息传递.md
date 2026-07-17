---
type: Extension
source: SICP
related: "[[2.4 抽象数据的多重表示]]"
tags: [reading/SICP]
created: 2026-05-23T16:39
status: false
---

在处理复杂系统时，我们经常需要应对“抽象数据的多重表示”。例如，复数既可以用直角坐标表示 $z = x + iy$，也可以用极坐标表示 $z = r e^{iA}$ 。为了让程序能同时处理这些表示，我们需要建立通用的接口。

  

---

  

## 1. 数据导向的程序设计 (Data-Directed Programming)

  

### 核心思想

  

数据导向编程将关注点放在**操作**上。它将系统逻辑看作一个二维表格：横轴是数据类型，纵轴是操作名 。

  

- **组织方式**：按“行”拆分表格。每个通用函数（如 `real_part`）根据数据的类型标签去查表 。

- **数据形态**：数据是“带标签的”，由标签和实际内容组成（如 `pair("rectangular", contents)`） 。

- **调度中心**：依靠 `apply_generic` 自动提取标签、剥离标签并调用对应的底层函数 。

  

### 代码逻辑

  

```javascript

// 在直角坐标包中注册

function install_rectangular_package() {

  function real_part(z) {

    return head(z);

  }

  // ... 将内部函数注册到全局表

  put("real_part", list("rectangular"), real_part);

}

  

// 通用分派器：查表并剥离标签

function apply_generic(op, args) {

  const type_tags = map(type_tag, args);

  const fun = get(op, type_tags);

  return !is_undefined(fun)

    ? apply_in_underlying_javascript(fun, map(contents, args))

    : error("No method for these types");

}

```

  

---

  

## 2. 消息传递 (Message Passing)

  

### 核心思想

  

消息传递将关注点放在**数据对象**本身 。

  

- **组织方式**：按“列”拆分表格。逻辑不再存储在全局表中，而是封装在对象内部 。

- **数据形态**：数据对象不再是静态的序对，而是一个接收“消息”（操作名）作为参数的**函数（闭包）** 。

- **分派机制**：将操作名作为消息发送给对象，由对象内部的分支逻辑（如 `dispatch`）决定返回什么 。

  

### 代码逻辑

  

```javascript

function make_from_real_imag(x, y) {

  function dispatch(op) {

    return op === "real_part"

      ? x

      : op === "imag_part"

      ? y

      : error(op, "Unknown op");

  }

  return dispatch; // 返回函数本身

}

  

// 调用方式：直接把消息送给对象

function apply_generic(op, arg) {

  return head(arg)(op);

}

```

  

---

  

## 3. 两种方式的对比总结

  

| 维度           | 数据导向编程 (按行拆解)                  | 消息传递 (按列拆解)                          |

| :------------- | :--------------------------------------- | :------------------------------------------- |

| **关注重点**   | **操作 (Operations)**                    | **数据对象 (Data Objects)**                  |

| **系统结构**   | 维护一个中央表格 (`get`/`put`)           | 逻辑分散在各个构造函数闭包中                 |

| **扩展新类型** | **优秀**：增加一个包并 `put` 进表即可    | **极佳**：写一个新的构造函数，完全不影响他人 |

| **扩展新操作** | **较好**：添加一个通用接口并在各包中注册 | **较差**：必须修改每个已有对象的 `dispatch`  |

  

### 最终结论

  

- **数据导向编程**最适合那些经常需要**增加新操作**的系统 。

- **消息传递**最适合那些经常需要**增加新类型**的系统，它是构造模拟程序（Modeling）的强力工具 。