# 07. 交互上下文：Facade、Mediator 和 State Holder

`AIS_InteractiveContext` 是 OCCT 可视化交互层的重要入口。它管理 interactive object 的显示、隐藏、选择、高亮、状态、过滤器和 viewer 更新。这个类很大，但正因为大，它很适合学习真实工程里的 Facade 和 Mediator。

## 关键源码

```text
src/Visualization/TKV3d/AIS/AIS_InteractiveContext.hxx
src/Visualization/TKV3d/AIS/AIS_InteractiveContext.cxx
src/Visualization/TKV3d/AIS/AIS_InteractiveObject.hxx
src/Visualization/TKV3d/AIS/AIS_GlobalStatus.hxx
src/Visualization/TKV3d/AIS/AIS_Selection.hxx
src/Visualization/TKV3d/PrsMgr/PrsMgr_PresentationManager.hxx
src/Visualization/TKV3d/SelectMgr/SelectMgr_SelectionManager.hxx
src/Visualization/TKV3d/SelectMgr/SelectMgr_ViewerSelector.hxx
```

## Facade：一个上下文隐藏多个子系统

应用层经常这样操作：

```text
context->Display(object, true)
context->Erase(object, true)
context->Select(true)
context->HilightWithColor(...)
```

但这些操作背后涉及：

1. `PrsMgr_PresentationManager`：显示和 presentation。
2. `SelectMgr_SelectionManager`：选择结构。
3. `StdSelect_ViewerSelector3d`：拾取结果。
4. `AIS_Selection`：当前选中对象集合。
5. `AIS_GlobalStatus`：每个对象的显示状态、选择模式、高亮状态。

`AIS_InteractiveContext` 把这些细节收束成应用可用 API，因此它是交互层 facade。

## Mediator：对象、选择器和 viewer 的协调者

如果没有 context，应用代码需要直接协调：

```text
interactive object
presentation manager
selection manager
viewer selector
filters
highlight style
viewer redraw
```

`AIS_InteractiveContext` 让这些对象不必彼此直接知道太多。它保存 object 到 status 的 map：

```text
NCollection_DataMap<Handle(AIS_InteractiveObject), Handle(AIS_GlobalStatus)> myObjects
```

同时保存当前选择：

```text
Handle(AIS_Selection) mySelection
NCollection_Sequence<int> myDetectedSeq
```

这就是 Mediator 的现实版本：不是为了抽象而抽象，而是为了让交互状态有一个统一协调点。

## State Holder：交互状态不是函数局部变量

显示系统的难点在于状态会跨帧存在：

1. 某个对象是否已显示。
2. 某个对象处于哪个 display mode。
3. 哪些 selection mode 被激活。
4. 当前鼠标检测到了哪些 owner。
5. 当前选中集合是什么。
6. 高亮样式和选择过滤器如何应用。

这些状态不适合塞进单个 `Display()` 或 `Select()` 的局部变量。`AIS_InteractiveContext` 把它们作为上下文长期维护。

## 与 MVC 的关系

不要把 `AIS_InteractiveContext` 简单叫 MVC controller。它确实有 controller 的味道，但 OCCT 的显示架构更偏底层库，类边界不是网页应用那种 MVC：

| 角色 | OCCT 对应 |
| --- | --- |
| Model | `AIS_InteractiveObject`、底层 `TopoDS_Shape` |
| View | `V3d_View`、presentation、Graphic3d structures |
| Controller/Mediator | `AIS_InteractiveContext`、selection manager |

更精确的说法是：`AIS_InteractiveContext` 是交互子系统的 facade 和 mediator，同时持有一部分 controller state。

## 为什么这章放在最后

交互层综合使用前面几章的基础设施：

1. 所有对象通过 `Handle` 管理生命周期。
2. 容器大量使用 `NCollection_DataMap`、`NCollection_Sequence`。
3. selection 结果需要 iterator 风格遍历。
4. 显示、选择、高亮是策略和状态组合。
5. 错误、dump、更新都要融入 OCCT 基础设施。

读 `AIS_InteractiveContext` 时，不要从第一行读到最后一行。先按功能入口读：

```text
Display
Erase
Remove
MoveTo
Select
AddSelect
ClearSelected
HilightWithColor
```

每读一个入口，就画出它修改了哪些状态，调用了哪些 manager。这样才能看清这个大类的架构价值。
