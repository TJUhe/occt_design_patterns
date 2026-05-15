# 02. 拓扑结构：Composite-like Shape 和 Iterator

OCCT 的拓扑模型非常适合用设计模式来读，但不要把它硬说成纯粹的 GoF Composite。`TopoDS_Shape` 是一个轻量壳，它引用底层 `TopoDS_TShape`，再叠加 `Location` 和 `Orientation`。真正的子形状关系存在于底层结构中，遍历由 `TopoDS_Iterator` 和 `TopExp_Explorer` 提供。

## 关键源码

```text
src/ModelingData/TKBRep/TopoDS/TopoDS_Shape.hxx
src/ModelingData/TKBRep/TopoDS/TopoDS_TShape.hxx
src/ModelingData/TKBRep/TopoDS/TopoDS_Iterator.hxx
src/ModelingData/TKBRep/TopoDS/TopoDS_Iterator.cxx
src/ModelingData/TKBRep/TopExp/TopExp_Explorer.hxx
src/ModelingData/TKBRep/TopExp/TopExp_Explorer.cxx
src/ModelingData/TKBRep/TopExp/TopExp.hxx
src/ModelingData/TKBRep/TopExp/TopExp.cxx
```

## Composite-like：拓扑不是简单树

从使用者视角看，一个 compound 包含 solid，solid 包含 shell，shell 包含 face，face 包含 wire，wire 包含 edge，edge 包含 vertex。这很像 Composite：

```text
TopoDS_Shape
  ├─ TopoDS_Shape
  │   ├─ TopoDS_Shape
  │   └─ TopoDS_Shape
  └─ TopoDS_Shape
```

但 OCCT 的真实语义更复杂：

1. 同一个底层 `TShape` 可以被多个 `TopoDS_Shape` 以不同位置和方向引用。
2. 子形状可能在拓扑图里被共享，不一定是普通所有权树。
3. `TopoDS_Shape` 的身份比较要考虑 `TShape`、`Location`、`Orientation` 的组合。

因此更准确的说法是：OCCT 使用 Composite-like 的拓扑接口，但底层是带共享和定位语义的拓扑图。

## Iterator：两层遍历接口

`TopoDS_Iterator` 只遍历一个 shape 的直接子形状。它负责把父 shape 的 orientation/location 累积到当前子 shape 上。

`TopExp_Explorer` 是更高级的 DFS 访问器。它接收：

```text
root shape
要查找的 shape 类型，例如 TopAbs_FACE
要避开的 shape 类型，例如 TopAbs_EDGE
```

然后用内部栈做深度优先搜索。源码里可以看到 `myStack`、`pushIterator()`、`popIterator()`、`Current()`、`Depth()` 这些典型迭代器状态。

## 典型用法

```cpp
TopExp_Explorer ex(shape, TopAbs_FACE);
for (; ex.More(); ex.Next())
{
  const TopoDS_Shape& face = ex.Current();
}
```

OCCT 8.0 的 `TopExp_Explorer` 还提供了 range-based for 兼容接口，所以它更接近现代 C++ 的迭代器习惯。

## 为什么不是 Visitor

第一次读源码时，很容易想把 `TopExp_Explorer` 看成 Visitor。它确实“访问”拓扑结构，但没有把操作封装成一个 visitor 对象，也没有双分派。它只是把遍历顺序和筛选规则封装起来，真正的业务处理仍然写在循环体中。

更准确的分类：

| 类 | 更接近的模式 | 原因 |
| --- | --- | --- |
| `TopoDS_Shape` / `TopoDS_TShape` | Composite-like | 提供统一 shape 接口和子形状关系 |
| `TopoDS_Iterator` | Iterator | 遍历直接子节点 |
| `TopExp_Explorer` | Iterator / Traversal object | 封装 DFS、筛选和 depth 状态 |
| `TopExp::MapShapes*` | Traversal + Index building | 把遍历结果写入 map 或 indexed map |

## 读 `TopExp.cxx` 的收益

`TopExp::MapShapes`、`MapShapesAndAncestors`、`MapShapesAndUniqueAncestors` 展示了一个常见 CAD 内核套路：

```text
遍历拓扑
  -> 过滤类型
    -> 建立 Map / IndexedMap / IndexedDataMap
      -> 后续算法用稳定编号或反向索引访问
```

这不是某个单一模式，而是 Iterator 与数据结构模式的组合。它也正好连接了已有的 `occt_data_structures` 教程。

## 阅读要点

建议按这个顺序读源码：

1. `TopoDS_Shape.hxx`：看 `TShape()`、`Location()`、`Orientation()`、`IsSame()`、`IsEqual()`。
2. `TopoDS_Iterator.hxx/.cxx`：看直接子形状如何被组合出当前 `TopoDS_Shape`。
3. `TopExp_Explorer.hxx/.cxx`：看 DFS 栈和 `ToFind/ToAvoid` 规则。
4. `TopExp.cxx`：看迭代器如何服务真实算法入口。
