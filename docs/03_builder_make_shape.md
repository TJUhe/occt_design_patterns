# 03. Shape 构造：BRep_Builder 和 MakeShape 家族

CAD 内核里的 Builder 往往比教科书例子更实际：它不只是“分步骤组装对象”，还要处理几何容差、拓扑连通性、构造失败、历史追踪和部分结果。OCCT 的 `BRep_Builder` 与 `BRepBuilderAPI_Make*` 正好展示了两层 Builder。

## 关键源码

```text
src/ModelingData/TKBRep/TopoDS/TopoDS_Builder.hxx
src/ModelingData/TKBRep/BRep/BRep_Builder.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_Command.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeShape.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeWire.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeFace.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeSolid.hxx
```

## 两层 Builder

| 层次 | 代表类 | 面向对象 | 特点 |
| --- | --- | --- | --- |
| 低层 Builder | `TopoDS_Builder`, `BRep_Builder` | 内核实现者 | 直接创建和修改底层拓扑、曲线、曲面、三角网格、容差 |
| API Builder | `BRepBuilderAPI_MakeWire`, `BRepBuilderAPI_MakeFace` | 应用调用者 | 封装步骤、错误状态、结果 shape、修改历史 |

`BRep_Builder` 提供 `MakeFace`、`MakeEdge`、`UpdateFace`、`UpdateEdge` 等底层能力。它知道 BRep 细节，也承担容差规则。例如 vertex、edge、face 的容差关系不能随意收紧。

`BRepBuilderAPI_Make*` 则面向更高层的构造任务。以 `BRepBuilderAPI_MakeWire` 为例，调用者可以先创建空 wire maker，然后不断 `Add(edge)`，最后调用 `Wire()` 或 `Shape()` 取结果。

## Builder + Command 状态

`BRepBuilderAPI_Command` 是 `BRepBuilderAPI_MakeShape` 的父类，负责 `Done()`、`NotDone()`、`IsDone()`、`Check()`。这让每个构造器都像一个可执行命令：

```text
创建命令对象
  -> 输入参数或逐步 Add()
  -> 内部执行构造
  -> IsDone() / Error()
  -> Shape() / Wire() / Face()
```

这不是完整的 Command undo/redo 模式，但确实把“构造动作”和“动作状态”放进了对象。

## `BRepBuilderAPI_MakeShape` 的统一接口

`BRepBuilderAPI_MakeShape` 统一了几个重要能力：

1. `Build()`：真正执行构造，可被派生类覆盖。
2. `Shape()`：返回结果，失败时抛出 not-done 异常。
3. `Generated()` / `Modified()` / `IsDeleted()`：给后续算法追踪 shape 历史。

在 CAD 场景里，历史追踪非常重要。布尔运算、倒角、变换、缝合都可能把一个输入 edge 变成多个输出 edge，或者删除某个 face。MakeShape 家族把这种历史查询统一成 API。

## 以 MakeWire 为例

`BRepBuilderAPI_MakeWire` 的文档非常适合学习 Builder，因为 wire 构造有明显的步骤和约束：

```text
空 wire maker
  -> Add(edge1)
  -> Add(edge2)
  -> 如果 edge 可连接，更新内部 wire
  -> 如果 edge 不可连接，设置错误状态
  -> Wire() 返回完整或部分结果
```

`BRepBuilderAPI_MakeWire` 内部还委托给 `BRepLib_MakeWire`，这说明真实工程里的 Builder 常常不是单个类，而是一层更友好的 API 包装另一个更专门的构造器。

## 与普通 Builder 的区别

普通 Builder 教程常用：

```text
builder.setA()
builder.setB()
builder.build()
```

OCCT 的 Builder 多了四个工业级问题：

1. 输入可能几何上不合法，例如 wire 不连通。
2. 构造结果可能是部分成功。
3. 构造过程要维护输入到输出的历史。
4. 构造器需要兼容底层 BRep 表示和高层 API。

因此，读 OCCT Builder 时不要只盯着“链式调用”，更要看错误状态、结果缓存和历史接口。

## 阅读路线

1. 先读 `BRepBuilderAPI_Command.hxx`，理解 done/not-done 协议。
2. 再读 `BRepBuilderAPI_MakeShape.hxx`，看所有 Make 类共享的结果和历史接口。
3. 读 `BRepBuilderAPI_MakeWire.hxx/.cxx`，观察一个具体可追加构造器。
4. 回到 `BRep_Builder.hxx`，理解高层 Make API 最终依赖哪些底层操作。
