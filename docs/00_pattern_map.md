# 00. OCCT 设计模式总览图谱

OCCT 的设计模式不是孤立存在的。`Handle` 支撑对象生命周期，拓扑遍历支撑建模算法，Builder 产出 shape，Factory 和 Strategy 选择网格算法，Facade 收束布尔运算，Command、Message 和 Progress 让这些能力可测试、可调试、可嵌入，最后 AIS 交互层把显示和选择组织成应用可用接口。

## 总体依赖

```mermaid
flowchart TD
  A["Standard_Transient + Handle + Standard_Type"] --> B["TopoDS_Shape / TShape"]
  A --> C["Message_Messenger / Progress"]
  A --> D["AIS_InteractiveObject"]
  B --> E["TopoDS_Iterator / TopExp_Explorer"]
  B --> F["BRep_Builder / BRepBuilderAPI_MakeShape"]
  B --> G["BRepAlgoAPI_BooleanOperation"]
  B --> H["BRepMesh_DiscretRoot"]
  H --> I["BRepMesh_DiscretFactory / AlgoFactory"]
  I --> J["IMeshTools_Context strategies"]
  G --> K["BOPAlgo_Builder / PaveFiller"]
  C --> G
  C --> L["Draw_Interpretor commands"]
  D --> M["AIS_InteractiveContext"]
  M --> N["PrsMgr + SelectMgr"]
```

这张图可以帮助你避免把教程读成一堆模式名。真正重要的是依赖方向：基础对象系统向上支撑几何、算法、消息和交互。

## 模式密度最高的四个区域

| 区域 | 主要模式 | 为什么值得读 |
| --- | --- | --- |
| FoundationClasses/TKernel | Intrusive Smart Pointer, Type Object, Observer-like, RAII | OCCT 自己的对象和消息基础设施 |
| ModelingData/TKBRep | Composite-like, Iterator, Builder | CAD 拓扑模型的核心 |
| ModelingAlgorithms/TKMesh/TKBO | Factory Method, Registry, Strategy, Template Method, Facade | 大型算法如何被封装和扩展 |
| Visualization/TKV3d + Draw | Facade, Mediator, Command, State Holder | 应用层如何驱动、显示和调试内核 |

## 一条完整调用链

下面这条链把多个章节串起来：

```text
DRAW 命令 bop/fuse
  -> Draw_Interpretor callback
    -> BRepAlgoAPI_Fuse facade
      -> BRepAlgoAPI_BooleanOperation::Build()
        -> BOPAlgo_PaveFiller / BOPAlgo_BOP
          -> BOPAlgo_Builder 构建结果和历史
            -> TopoDS_Shape 结果
              -> AIS_InteractiveContext::Display()
```

期间可能穿插：

```text
Message_Messenger 发送警告和错误
Message_ProgressScope 汇报进度
Handle 管理跨层对象生命周期
TopExp_Explorer 遍历拓扑结果
```

这就是工业 C++ 库中的模式组合：模式不只是局部类关系，而是让跨模块协作保持可控。

## 如何识别一个模式

读源码时可以用下面的表快速判断：

| 看到的源码信号 | 优先怀疑的模式 |
| --- | --- |
| `static Get()` 返回全局实例 | Singleton 或全局服务入口 |
| `Register*`、`Find*`、字符串名称到对象 | Registry + Factory |
| 基类虚函数创建派生对象 | Factory Method |
| context 持有多个可替换 algorithm handle | Strategy |
| `Build()` 固定阶段并调用内部 hook | Template Method style |
| 一个 API 类包住多个底层 manager | Facade / Mediator |
| 对象保存 done/error/result | Command-like operation object |
| 析构函数推进状态或发送结果 | RAII |
| 遍历所有 subscriber/printer | Observer-like |
| `More()`、`Next()`、`Current()` | Iterator |

## 本教程的边界

本教程刻意不做两件事：

1. 不把每个类都强行归入 GoF 23 模式。OCCT 很多结构是工程演化出来的混合体。
2. 不复述完整源码。教程只给入口、关系和阅读路线，细节请回到源码确认。

你真正要带走的是一种读法：先找稳定角色，再看变化点在哪里，最后判断这种结构解决了什么维护问题。
