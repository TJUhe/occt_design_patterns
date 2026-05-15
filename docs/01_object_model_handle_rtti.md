# 01. 对象系统：Handle、Transient 和 Type Object

OCCT 的很多模式都从一个事实开始：大量对象不是用裸指针和 `std::shared_ptr` 管理，而是继承 `Standard_Transient`，再由 `opencascade::handle<T>` 持有。这个设计先于现代 C++ 智能指针广泛普及，它把引用计数、动态类型信息和跨模块对象生命周期放到同一个基础设施里。

## 关键源码

```text
src/FoundationClasses/TKernel/Standard/Standard_Handle.hxx
src/FoundationClasses/TKernel/Standard/Standard_Transient.hxx
src/FoundationClasses/TKernel/Standard/Standard_Transient.cxx
src/FoundationClasses/TKernel/Standard/Standard_Type.hxx
src/FoundationClasses/TKernel/Standard/Standard_Type.cxx
```

`Standard_Handle.hxx` 明确把 `handle` 定义为面向 `Standard_Transient` 派生类的侵入式智能指针。所谓侵入式，是指引用计数不在外部控制块里，而是由基类对象自己维护。结果是对象布局和生命周期模型被 OCCT 全局统一。

## 这里有哪些模式

| 机制 | 模式含义 | 在 OCCT 中解决的问题 |
| --- | --- | --- |
| `Standard_Transient` | 共享基类 | 让句柄、RTTI、引用计数有统一挂点 |
| `opencascade::handle<T>` | Intrusive Smart Pointer | 跨模块传递几何、拓扑、显示对象时自动管理生命周期 |
| `Standard_Type` | Type Object | 保存类名、大小、父类型等运行时类型描述 |
| `DEFINE_STANDARD_RTTIEXT` / `IMPLEMENT_STANDARD_RTTIEXT` | RTTI 注册宏 | 避免只依赖编译器 RTTI，保留 OCCT 自己的类型系统 |
| `DownCast` / `IsKind` | 类型安全辅助 | 在句柄体系里做动态类型判断和转换 |

## 一个阅读框架

在 OCCT 中看到下面这种继承时：

```cpp
class Some_Class : public Standard_Transient
{
  DEFINE_STANDARD_RTTIEXT(Some_Class, Standard_Transient)
};
```

它通常意味着三件事：

1. 这个对象应该通过 `Handle(Some_Class)` 或 `occ::handle<Some_Class>` 共享。
2. 这个对象会参与 OCCT 自定义 RTTI，可以被 `IsKind()`、`DynamicType()`、`DownCast()` 查询。
3. 它可能跨越模块边界，例如建模算法产生对象，显示模块继续持有对象。

## Type Object：为什么还需要 `Standard_Type`

`Standard_Type` 本身也继承 `Standard_Transient`，它描述其他类型。`Standard_Transient::DynamicType()` 返回 `Handle(Standard_Type)`，`IsKind()` 再沿类型链判断父子关系。这是 Type Object 的典型思想：把“类型”也建模成运行时对象。

这在 OCCT 中很实用，因为很多模块需要在不暴露具体类实现的情况下做类型判断。例如消息系统按 `Standard_Type` 删除某类 printer，显示系统按 interactive object 类型做过滤，插件边界也需要稳定的类型描述。

## Handle 不是普通 Proxy

`handle<T>` 有一点像 Proxy，因为调用者通过它间接访问真实对象。但教程里更建议把它理解为“生命周期协议”，而不是 GoF Proxy。它的核心价值不是替对象拦截行为，而是让对象图稳定存在：

```text
调用者
  -> handle<T>
      -> Standard_Transient 派生对象
          -> 引用计数和 OCCT RTTI
```

这也是为什么很多其他模式都依赖它：Factory 返回 handle，Messenger 保存 handle，AIS context 保存 handle，网格算法上下文也保存 handle。

## 源码阅读要点

读 `Standard_Handle.hxx` 时重点看：

```text
DownCast
Assign
entity
IncrementRefCounter
DecrementRefCounter
```

读 `Standard_Type.hxx` 时重点看：

```text
DEFINE_STANDARD_RTTIEXT
IMPLEMENT_STANDARD_RTTIEXT
SubType
Name
STANDARD_TYPE
```

读完这一章后，再看任何 `Handle(Geom_Curve)`、`Handle(AIS_InteractiveObject)`、`occ::handle<Message_Printer>`，你都应该先把它看成“对象系统中的节点”，而不只是一个智能指针语法。
