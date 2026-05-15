# OCCTDesignPatternsGuide

这是一个面向 C++/CAD 内核学习者的 Open CASCADE Technology (OCCT) 设计模式源码教程。它不按 GoF 23 个模式机械套表，而是从 OCCT 的真实架构出发，观察设计模式如何服务几何建模、拓扑结构、网格离散、布尔运算、DRAW 调试命令、消息系统和交互选择。

参考源码仓库：

- GitHub: <https://github.com/Open-Cascade-SAS/OCCT>
- 本教程分析版本：`master` commit `d3056ef8`，提交时间 `2026-05-06 23:31:54 +0100`
- `adm/cmake/version.cmake` 对应 OCCT `8.0.0`
- 本地源码缓存：`D:\code\learn\.cache\OCCT`

## 你会学到什么

1. 为什么 OCCT 的设计模式首先建立在 `Standard_Transient`、`Handle` 和自定义 RTTI 之上。
2. `TopoDS_Shape`、`TopoDS_Iterator`、`TopExp_Explorer` 如何把拓扑组合结构包装成可遍历接口。
3. `BRep_Builder` 与 `BRepBuilderAPI_Make*` 为什么是 CAD 里更真实的 Builder。
4. 网格离散化如何同时使用 Singleton、Registry、Factory Method 和 Strategy。
5. 布尔运算 API 如何用 Facade 和 Template Method 隐藏复杂算法管线。
6. DRAW 解释器里的命令注册、回调对象和异常边界如何体现 Command。
7. `Message_Messenger`、`Message_ProgressScope` 如何用 Observer-like 分发和 RAII 管理跨层反馈。
8. `AIS_InteractiveContext` 为什么更像交互层的 Facade/Mediator/State 管理器，而不是一个普通工具类。

## 建议学习路线

1. 先读 [00_pattern_map.md](docs/00_pattern_map.md)，建立全局图谱。
2. 读 [01_object_model_handle_rtti.md](docs/01_object_model_handle_rtti.md)，理解 OCCT 对象系统的地基。
3. 读 [02_topology_iterator_composite.md](docs/02_topology_iterator_composite.md)，把拓扑结构、组合和迭代器连起来。
4. 读 [03_builder_make_shape.md](docs/03_builder_make_shape.md)，观察 Shape 构造 API 如何组织状态、错误和历史。
5. 读 [04_factory_strategy_meshing.md](docs/04_factory_strategy_meshing.md)，看网格离散扩展点如何解耦算法选择。
6. 读 [05_template_facade_boolean.md](docs/05_template_facade_boolean.md)，从布尔运算学习大型算法入口设计。
7. 读 [06_command_message_progress.md](docs/06_command_message_progress.md)，理解命令、消息和进度的协作方式。
8. 读 [07_interactive_context.md](docs/07_interactive_context.md)，把模式放到可视化交互层里复盘。
9. 最后用 [99_source_index.md](docs/99_source_index.md) 回到源码继续追踪。

## 目录结构

```text
occt_design_patterns/
├── README.md
├── docs/
│   ├── 00_pattern_map.md
│   ├── 01_object_model_handle_rtti.md
│   ├── 02_topology_iterator_composite.md
│   ├── 03_builder_make_shape.md
│   ├── 04_factory_strategy_meshing.md
│   ├── 05_template_facade_boolean.md
│   ├── 06_command_message_progress.md
│   ├── 07_interactive_context.md
│   └── 99_source_index.md
└── exercises/
    └── README.md
```

## 模式速查

| OCCT 机制 | 接近的设计模式 | 典型源码 |
| --- | --- | --- |
| `Standard_Transient` + `Handle` | Intrusive Smart Pointer, Type Object, RTTI support | `Standard_Handle.hxx`, `Standard_Transient.hxx`, `Standard_Type.hxx` |
| `TopoDS_Shape` + child list | Composite-like topology object | `TopoDS_Shape.hxx`, `TopoDS_TShape.hxx` |
| `TopoDS_Iterator`, `TopExp_Explorer` | Iterator | `TopoDS_Iterator.hxx`, `TopExp_Explorer.*` |
| `BRep_Builder` | Low-level Builder | `BRep_Builder.hxx`, `TopoDS_Builder.hxx` |
| `BRepBuilderAPI_Make*` | Builder + Command status | `BRepBuilderAPI_MakeShape.hxx`, `BRepBuilderAPI_MakeWire.hxx` |
| `BRepMesh_DiscretFactory` | Singleton + Registry + Factory Method | `BRepMesh_DiscretFactory.*`, `BRepMesh_DiscretAlgoFactory.*` |
| `IMeshTools_Context` tool slots | Strategy / Pipeline composition | `IMeshTools_Context.hxx` |
| `BRepAlgoAPI_Fuse/Common/Cut` | Facade over Boolean algorithm | `BRepAlgoAPI_BooleanOperation.*` |
| `Build()` workflow | Template Method style | `BRepAlgoAPI_BuilderAlgo.*`, `BRepAlgoAPI_BooleanOperation.cxx` |
| `Draw_Interpretor` | Command | `Draw_Interpretor.*` |
| `Message_Messenger` | Observer-like publish/subscribe | `Message_Messenger.*`, `Message_Printer.hxx` |
| `Message_ProgressScope` | RAII scope object | `Message_ProgressScope.hxx`, `Message_ProgressRange.hxx` |
| `AIS_InteractiveContext` | Facade + Mediator + State holder | `AIS_InteractiveContext.*` |

## 阅读提醒

读 OCCT 的设计模式不要先问“这是不是标准 GoF 某某模式”，先问四个更有用的问题：

1. 这个类把哪种变化隔离出去了？算法、对象类型、生命周期、状态，还是用户操作？
2. 哪些对象拥有状态？哪些对象只是 facade 或命令入口？
3. 创建对象的责任在哪里？构造函数、`New` 函数、工厂注册表，还是 Builder？
4. 调用者拿到的是“结果对象”、一个“可继续配置的构造过程”，还是一个“会回调/分发”的通道？

OCCT 的模式经常带着 30 年工业代码演化的痕迹：宏、句柄、历史兼容、工具包分层和算法状态混在一起。目标不是把它变成教科书图，而是学会在大型 C++ 系统里认出稳定结构。
