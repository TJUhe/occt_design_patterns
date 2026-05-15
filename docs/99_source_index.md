# 99. 源码索引和继续阅读路线

这一页按设计模式主题整理 OCCT 源码入口。建议打开文件后先搜类名和关键成员，不要从第一行读到最后一行。

## 分析版本

```text
GitHub: https://github.com/Open-Cascade-SAS/OCCT
本地缓存: D:\code\learn\.cache\OCCT
commit: d3056ef80c9668f395da40f5fd7be186cae4501f
short commit: d3056ef8
commit date: 2026-05-06 23:31:54 +0100
version: 8.0.0
```

## 对象系统

```text
src/FoundationClasses/TKernel/Standard/Standard_Handle.hxx
src/FoundationClasses/TKernel/Standard/Standard_Transient.hxx
src/FoundationClasses/TKernel/Standard/Standard_Transient.cxx
src/FoundationClasses/TKernel/Standard/Standard_Type.hxx
src/FoundationClasses/TKernel/Standard/Standard_Type.cxx
```

推荐搜索：

```text
opencascade::handle
DEFINE_STANDARD_HANDLE
DEFINE_STANDARD_RTTIEXT
IMPLEMENT_STANDARD_RTTIEXT
DynamicType
IsKind
DownCast
IncrementRefCounter
DecrementRefCounter
```

## 拓扑组合与迭代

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

推荐搜索：

```text
myTShape
myLocation
myOrient
TopoDS_Iterator
TopExp_Explorer
myStack
Current
Depth
MapShapes
MapShapesAndAncestors
```

## Shape Builder

```text
src/ModelingData/TKBRep/TopoDS/TopoDS_Builder.hxx
src/ModelingData/TKBRep/BRep/BRep_Builder.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_Command.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_Command.cxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeShape.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeShape.cxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeWire.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeWire.cxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeFace.hxx
src/ModelingAlgorithms/TKTopAlgo/BRepBuilderAPI/BRepBuilderAPI_MakeSolid.hxx
```

推荐搜索：

```text
Done
NotDone
IsDone
Check
Build
Shape
Generated
Modified
IsDeleted
Add
Error
```

## 网格工厂和策略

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
src/ModelingAlgorithms/TKMesh/IMeshTools/IMeshTools_ModelAlgo.hxx
```

推荐搜索：

```text
Get
DefaultName
SetDefaultName
FindFactory
DefaultFactory
RegisterFactory
CreateAlgorithm
BuildModel
DiscretizeEdges
DiscretizeFaces
PostProcessModel
```

## 布尔运算 Facade 和算法骨架

```text
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BuilderAlgo.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BuilderAlgo.cxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BooleanOperation.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_BooleanOperation.cxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Fuse.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Fuse.cxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Common.hxx
src/ModelingAlgorithms/TKBO/BRepAlgoAPI/BRepAlgoAPI_Cut.hxx
src/ModelingAlgorithms/TKBO/BOPAlgo/BOPAlgo_BOP.hxx
src/ModelingAlgorithms/TKBO/BOPAlgo/BOPAlgo_Builder.hxx
src/ModelingAlgorithms/TKBO/BOPAlgo/BOPAlgo_PaveFiller.hxx
```

推荐搜索：

```text
Build
BuildResult
IntersectShapes
SetArguments
SetTools
SetOperation
myBuilder
myDSFiller
myImages
myOrigins
Modified
Generated
```

## DRAW 命令

```text
src/Draw/TKDraw/Draw/Draw_Interpretor.hxx
src/Draw/TKDraw/Draw/Draw_Interpretor.cxx
src/Draw/TKDraw/Draw/Draw_VariableCommands.cxx
src/Draw/TKDraw/Draw/Draw.cxx
src/Draw/TKXSDRAWSTEP/XSDRAWSTEP/XSDRAWSTEP.cxx
src/Draw/TKXSDRAWSTL/XSDRAWSTL/XSDRAWSTL.cxx
```

推荐搜索：

```text
CommandFunction
CallBackData
CallBackDataFunc
CallBackDataMethod
Invoke
CommandCmd
Add(
Remove
```

## 消息和进度

```text
src/FoundationClasses/TKernel/Message/Message.hxx
src/FoundationClasses/TKernel/Message/Message_Messenger.hxx
src/FoundationClasses/TKernel/Message/Message_Messenger.cxx
src/FoundationClasses/TKernel/Message/Message_Printer.hxx
src/FoundationClasses/TKernel/Message/Message_PrinterOStream.hxx
src/FoundationClasses/TKernel/Message/Message_PrinterSystemLog.hxx
src/FoundationClasses/TKernel/Message/Message_ProgressIndicator.hxx
src/FoundationClasses/TKernel/Message/Message_ProgressScope.hxx
src/FoundationClasses/TKernel/Message/Message_ProgressRange.hxx
```

推荐搜索：

```text
AddPrinter
RemovePrinter
Printers
Send
StreamBuffer
Flush
Start
Next
Close
UserBreak
Show
```

## 交互上下文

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

推荐搜索：

```text
myObjects
mySelection
myDetectedSeq
Display
Erase
Remove
MoveTo
Select
AddSelect
Hilight
Load
```

## 建议练习路径

1. 从 `BRepMesh_DiscretFactory::Discret()` 画出工厂调用链。
2. 从 `BRepAlgoAPI_BooleanOperation::Build()` 画出布尔运算流程图。
3. 从 `Draw_Interpretor::Add()` 追到 `CommandCmd()`，解释一个命令如何被执行。
4. 从 `AIS_InteractiveContext::Display()` 追踪它修改了哪些状态，调用了哪些 manager。
5. 任选一个 `BRepBuilderAPI_Make*` 类，列出它的输入、状态、错误和输出。
