# 04. 网格离散：Singleton、Registry、Factory Method 和 Strategy

OCCT 的网格离散代码是设计模式组合的好例子。它不是“一个工厂类创建一个产品”这么简单，而是有全局默认工厂、算法注册表、可替换离散算法、上下文管线和多个策略对象。

## 关键源码

```text
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_DiscretFactory.hxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_DiscretFactory.cxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_DiscretAlgoFactory.hxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_DiscretAlgoFactory.cxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_IncrementalMeshFactory.hxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_IncrementalMeshFactory.cxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_DiscretRoot.hxx
src/ModelingAlgorithms/TKMesh/BRepMesh/BRepMesh_IncrementalMesh.hxx
src/ModelingAlgorithms/TKMesh/IMeshTools/IMeshTools_Context.hxx
```

## Factory 入口

`BRepMesh_DiscretFactory::Get()` 返回一个全局 factory 实例。它内部保存默认算法名，OCCT 8.0 中默认名是 `FastDiscret`。

核心流程可以概括为：

```text
BRepMesh_DiscretFactory::Get()
  -> DefaultName()
  -> BRepMesh_DiscretAlgoFactory::FindFactory(name)
  -> factory->CreateAlgorithm(shape, deflection, angle)
  -> Handle(BRepMesh_DiscretRoot)
```

这里同时出现了：

| 机制 | 模式 |
| --- | --- |
| `Get()` 返回静态全局实例 | Singleton |
| `FindFactory(name)` | Registry |
| `CreateAlgorithm(...)` 虚函数 | Factory Method |
| 返回 `BRepMesh_DiscretRoot` 基类句柄 | Polymorphic product |

## 自注册工厂

`BRepMesh_IncrementalMeshFactory` 在构造时以 `FastDiscret` 名称注册自己，并创建 `BRepMesh_IncrementalMesh` 算法对象。源码里还有一个静态初始化 helper，确保 factory 在启动阶段进入注册表。

这类自注册机制的好处是调用者不需要知道所有派生 factory：

```text
算法实现模块加载
  -> factory 自注册
    -> 调用者按名称请求算法
      -> 返回统一基类 BRepMesh_DiscretRoot
```

代价也很明显：注册顺序、动态库加载、默认名称、静态初始化时机都变成必须小心维护的隐式约束。

## Strategy：离散管线里的可替换步骤

`IMeshTools_Context` 更像 Strategy 的集合容器。它持有多个工具槽：

```text
myModelBuilder
myEdgeDiscret
myModelHealer
myPreProcessor
myFaceDiscret
myPostProcessor
```

每个槽都是某种 `IMeshTools_ModelAlgo` 或 builder。上下文负责按阶段调用它们，具体算法可以替换。这不是传统“一个 context 对一个 strategy”的小例子，而是一个多阶段 pipeline：

```text
BuildModel
  -> DiscretizeEdges
    -> HealModel
      -> PreProcessModel
        -> DiscretizeFaces
          -> PostProcessModel
            -> Clean
```

## 为什么这对 CAD 很重要

网格离散不是单个算法问题。不同场景会改变：

1. 线性 deflection 和角 deflection。
2. 是否并行。
3. 旧三角网格是否清理。
4. 边离散、面离散、修复、前后处理的算法组合。
5. 应用是否希望替换默认算法。

Factory 解决“创建哪一个离散算法”，Strategy 解决“算法内部每个阶段如何替换”，Singleton/Registry 解决“全局默认算法如何被找到”。

## 阅读提醒

读这一部分时要分清两类扩展点：

1. 产品级扩展：`BRepMesh_DiscretRoot` 的不同实现。
2. 阶段级扩展：`IMeshTools_Context` 中每个 tool slot 的不同实现。

如果你只看 `BRepMesh_DiscretFactory`，会觉得这是工厂模式。如果继续看 `IMeshTools_Context`，会发现它更像一个可配置算法管线。
