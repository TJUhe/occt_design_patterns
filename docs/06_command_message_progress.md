# 06. 命令、消息和进度：从 DRAW 到 Message

OCCT 不只是一个几何库，它还有 DRAW 测试解释器、消息系统、进度系统和错误报告机制。这些基础设施让算法可以被脚本驱动、被调试、被 GUI 或命令行监控。

## 关键源码

```text
src/Draw/TKDraw/Draw/Draw_Interpretor.hxx
src/Draw/TKDraw/Draw/Draw_Interpretor.cxx
src/Draw/TKDraw/Draw/Draw_VariableCommands.cxx
src/FoundationClasses/TKernel/Message/Message.hxx
src/FoundationClasses/TKernel/Message/Message_Messenger.hxx
src/FoundationClasses/TKernel/Message/Message_Messenger.cxx
src/FoundationClasses/TKernel/Message/Message_Printer.hxx
src/FoundationClasses/TKernel/Message/Message_ProgressIndicator.hxx
src/FoundationClasses/TKernel/Message/Message_ProgressScope.hxx
src/FoundationClasses/TKernel/Message/Message_ProgressRange.hxx
```

## DRAW 解释器里的 Command

`Draw_Interpretor` 封装 Tcl 解释器。它允许模块注册命令名、帮助文本和回调函数：

```text
theCommands.Add("commandName", "help", __FILE__, callback, "group")
```

内部的 `CallBackData` 把普通函数指针或对象方法包装成统一 `Invoke()` 接口。Tcl 调用命令时，`CommandCmd` 负责：

1. 取出 callback data。
2. 记录日志和 echo。
3. 捕获标准输出。
4. 调用 `Invoke()`。
5. 捕获 OCCT 异常和标准异常。
6. 把结果写回 Tcl。

这就是 Command 模式在工程里的样子：命令不是一个漂亮的小类，而是“名称、参数、回调、异常边界、日志和解释器结果”的组合。

## Message_Messenger：Observer-like 分发

`Message_Messenger` 保存一组 `Message_Printer`：

```text
myPrinters: Sequence<Handle(Message_Printer)>
```

调用 `Send()` 时，它遍历所有 printer，并把消息转发出去。这很接近 Observer 或 publish/subscribe：

```text
算法层 Message::SendWarning(...)
  -> 默认 messenger
    -> Message_PrinterOStream
    -> Message_PrinterSystemLog
    -> Message_PrinterToReport
    -> 应用自定义 printer
```

OCCT 没有把类命名为 Observer，但结构很清楚：消息生产者不知道消费者是谁，只知道 messenger 会分发。

## StreamBuffer：RAII 发送消息

`Message_Messenger::SendInfo()` 等方法返回一个 `StreamBuffer`，支持流式写法：

```cpp
Message::SendInfo() << "operation finished";
```

`StreamBuffer` 析构时会 flush 消息。这里的 RAII 用法很巧：临时对象的生命周期决定消息发送时机，调用者不需要显式 `Flush()`。

## Message_ProgressScope：层级进度的 RAII

复杂算法很难用一个线性百分比表示。`Message_ProgressScope` 把整体进度切成树状范围：

```text
root range
  -> outer scope: 100
      -> step 1: 20
      -> step 2: 50
          -> inner scope
      -> step 3: 30
```

`Next()` 返回一个 `Message_ProgressRange`，可以交给下一层算法。`Message_ProgressScope` 析构时会 `Close()`，把未完成的部分推进到范围末尾。这就是 RAII 在“资源”之外的用法：它管理的是进度责任。

## 三个系统如何协作

```text
DRAW command
  -> 调用 OCCT 算法
    -> 算法用 Message_ProgressScope 推进进度
    -> 算法用 Message_Messenger 发送警告/错误
  -> Draw_Interpretor 捕获异常并返回 Tcl 结果
```

这样，命令行、测试脚本、GUI 和底层算法可以共享同一套反馈机制。

## 阅读要点

1. 在 `Draw_Interpretor.hxx` 中看 `CallBackData`、`CallBackDataFunc`、`CallBackDataMethod`。
2. 在 `Draw_Interpretor.cxx` 中看 `CommandCmd`，它是命令执行边界。
3. 在 `Message_Messenger.cxx` 中看 `AddPrinter()`、`RemovePrinter()`、`Send()` 的遍历分发。
4. 在 `Message_ProgressScope.hxx` 中看 `Next()`、`Close()` 和析构函数。

这一章的重点不是记模式名，而是看到“基础设施模式”如何让大型库可测试、可调试、可嵌入。
