# Scala basic

[TOC]

## 值
不变量定义使用val

```scala
val immutableString = 'hello'
```

可变量定义使用var

```scala
var mutableString = 'world'
mutableString = 'change world'
```

## Partial application
部分应用函数：`使用'_'部分应用一个函数，结果将得到另一个函数`，'_'可以看作为一个通配符，表示不同上下文中的不同事物。