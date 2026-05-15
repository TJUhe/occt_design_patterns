# 05. 布尔运算：Facade 和 Template Method 式算法骨架

布尔运算是 OCCT 里最能体现“API 简洁，内部复杂”的模块之一。应用层可能只写 `BRepAlgoAPI_Fuse(a, b).Shape()`，但内部要做参数检查、相交计算、pave filler、builder 初始化、结果构造、历史维护、错误报告和进度推进。

## 关键源码

```text
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BuilderAlgo.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BuilderAlgo.cxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BooleanOperation.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BooleanOperation.cxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Fuse.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Common.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Cut.hxx
src/ModelingAlgorithms/TKBO/BOPAlgo/BOPAlgo_BOP.hxx
src/ModelingAlgorithms/TKBO/BOPAlgo/BOPAlgo_Builder.hxx
src/ModelingAlgorithms/TKBO/BOPAlgo/BOPAlgo_PaveFiller.hxx
```

## Facade：把大算法收束成小入口

`BRepAlgoAPI_Fuse`、`BRepAlgoAPI_Common`、`BRepAlgoAPI_Cut` 是典型 facade。它们把复杂的 `BOPAlgo_*` 内核算法隐藏起来，给应用层一个稳定入口：

```text
设置 arguments 和 tools
设置 operation 类型
Build()
Shape()
Modified() / Generated() / IsDeleted()
```

使用者不必直接管理 `BOPAlgo_PaveFiller`、`BOPAlgo_BOP`、`BOPAlgo_Section` 等对象。

## Template Method 风格

`BRepAlgoAPI_BooleanOperation::Build()` 展示了模板方法风格的算法骨架：

```text
NotDone()
Clear()
检查 arguments/tools
检查 operation
设置 progress scope
必要时 IntersectShapes(...)
按 operation 创建具体 builder
BuildResult(...)
处理错误和调试 dump
```

这里不一定是教科书上“基类 final template method + 多个 protected hook”的纯形态，但思想很清楚：公共流程在基类中固定，具体差异由 operation、builder 类型、派生类构造函数和底层算法对象决定。

## 为什么 `Build()` 是模式入口

OCCT 中很多算法类都有 `Build()` 或 `Perform()`。它们通常承担三类职责：

1. 将用户输入转换成底层算法输入。
2. 管理状态、错误、进度和结果缓存。
3. 将底层算法结果转回统一 API，例如 `myShape` 和历史 map。

因此，读大型算法时可以先搜 `Build(` 和 `Perform(`，再看它调用了哪些内部阶段。

## 布尔 API 的层次

```text
BRepAlgoAPI_Fuse / Common / Cut
  -> BRepAlgoAPI_BooleanOperation
    -> BRepAlgoAPI_BuilderAlgo
      -> BOPAlgo_PaveFiller
      -> BOPAlgo_BOP / BOPAlgo_Section
        -> BOPAlgo_Builder
          -> images / origins / history
```

这一层次同时体现：

| 层 | 模式视角 | 责任 |
| --- | --- | --- |
| `BRepAlgoAPI_Fuse` 等 | Facade | 给应用层简洁入口 |
| `BRepAlgoAPI_BooleanOperation` | Template Method style | 固定布尔运算主流程 |
| `BOPAlgo_BOP` / `BOPAlgo_Section` | Strategy-like algorithm variant | 按 operation 类型执行不同组合 |
| `BOPAlgo_Builder` | Builder / history manager | 构建结果并维护来源关系 |

## 调试对象也是架构信号

`BRepAlgoAPI_BooleanOperation.cxx` 内部有一个 `BRepAlgoAPI_DumpOper` 辅助类，用环境变量控制把操作参数和结果 dump 成 DRAW 脚本。这说明 OCCT 的设计还考虑了“失败时如何复现”。对 CAD 内核来说，可复现比漂亮 API 更重要。

## 阅读路线

1. 从 `BRepAlgoAPI_Fuse.cxx` 看构造函数如何设置 operation。
2. 跳到 `BRepAlgoAPI_BooleanOperation::Build()`，画出主流程。
3. 看 `BRepAlgoAPI_BuilderAlgo::BuildResult()` 如何把底层 builder 结果转成 API 结果。
4. 继续追 `BOPAlgo_Builder` 的 `myImages`、`myOrigins`、`Modified()`、`Generated()`，理解历史追踪。

读完这一章，你会发现大型算法里的设计模式不是装饰品，而是把错误处理、进度、调试和结果历史都收束进一条可维护流程。
