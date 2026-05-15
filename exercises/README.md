# 练习：把模式读成源码能力

这些练习不要求你编译 OCCT。目标是训练“从入口函数追到模式结构”的能力。

## 练习 1：Handle 和 RTTI

打开：

```text
src/FoundationClasses/TKernel/Standard/Standard_Handle.hxx
src/FoundationClasses/TKernel/Standard/Standard_Type.hxx
```

回答：

1. `handle<T>` 何时增加引用计数，何时减少引用计数？
2. `DownCast` 依赖的是 C++ `dynamic_cast`，还是 OCCT 自己的 `IsKind()`？
3. 为什么 `Standard_Type` 自己也继承 `Standard_Transient`？

## 练习 2：拓扑遍历

打开：

```text
src/ModelingData/TKBRep/TopExp/TopExp_Explorer.cxx
```

画出 `Next()` 的状态机：

```text
栈为空
栈顶 iterator 有值
栈顶 iterator 到尾
找到目标类型
遇到需要 avoid 的类型
```

然后解释 `Depth()` 为什么等于 `myStackTop + 1`。

## 练习 3：MakeWire 的 Builder 状态

打开：

```text
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeWire.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeWire.cxx
```

回答：

1. 哪些构造函数会立即尝试构造 wire？
2. `Add(edge)` 失败后，`IsDone()` 和 `Error()` 如何体现状态？
3. 为什么 `Wire()` 可能返回“已经构造出的部分结果”？

## 练习 4：网格工厂调用链

打开：

```text
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_DiscretFactory.cxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_IncrementalMeshFactory.cxx
```

画出：

```text
BRepMesh_DiscretFactory::Get()
  -> SetDefaultName 或 DefaultName
  -> FindFactory
  -> CreateAlgorithm
  -> BRepMesh_IncrementalMesh
```

再回答：如果新增一个算法，最少需要提供哪些类或函数？

## 练习 5：布尔运算流程

打开：

```text
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BooleanOperation.cxx
```

把 `Build()` 分成 6 到 8 个阶段，并标出每个阶段对应的失败返回条件。

扩展问题：`BRepAlgoAPI_Fuse` 为什么适合作为 facade，而不是让用户直接创建 `BOPAlgo_BOP`？

## 练习 6：DRAW 命令

打开：

```text
src/Draw/TKDraw/Draw/Draw_Interpretor.hxx
src/Draw/TKDraw/Draw/Draw_Interpretor.cxx
```

回答：

1. 普通函数命令和对象方法命令分别由哪个 callback wrapper 保存？
2. `CommandCmd()` 除了调用业务回调，还做了哪些基础设施工作？
3. 如果命令回调抛出 `Standard_Failure`，结果如何返回给 Tcl？

## 练习 7：AIS 状态表

打开：

```text
src/Visualization/TKV3d/AIS/AIS_InteractiveContext.hxx
src/Visualization/TKV3d/AIS/AIS_InteractiveContext.cxx
```

追踪 `Display()`、`Erase()`、`Select()` 三个入口，分别记录：

1. 读写了哪些成员变量？
2. 调用了哪些 manager？
3. 哪一步会触发 viewer 更新？

最后尝试用一句话说明：为什么 `AIS_InteractiveContext` 更像 mediator，而不是普通 utility class？
