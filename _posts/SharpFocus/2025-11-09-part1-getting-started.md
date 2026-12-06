---
layout: post
title: "SharpFocus Part 1: Understanding Code Through Data Flow"
description: "Reading code as data flow, not just text."
date: 2025-11-09 10:00:00 +0530
categories: [SharpFocus]
collection_id: sharpfocus
tags: [csharp, roslyn, ide-extension]
---
When I came across [Flowistry](https://github.com/willcrichton/flowistry), an extension for Visual Studio Code that performs information flow analysis on Rust programs, I was interested in the way it presented the results of its analysis. When you select a variable, the extension fades the parts of the surrounding code that are unrelated to it. You can continue reading the source code in the editor, but with considerably less information to pay attention to.

I wanted something similar for C#, which led me to build [SharpFocus](https://github.com/trrahul/SharpFocus). It is available for both Visual Studio Code and JetBrains Rider and uses Roslyn to analyse C# programs.

Before going into how the extension works, I want to explain the kind of information it tries to obtain from the source code and why that information can be useful when reading an unfamiliar piece of software.

## Understanding a piece of code

### An example from SharpFocus itself

The following method is from SharpFocus's own implementation. It belongs to a class called [`DataflowEngine`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Engine/DataflowEngine.cs), which is responsible for running the analysis over a control flow graph.

I will explain what a control flow graph is and how we obtain one from Roslyn in the next post. For now, it is enough to know that the graph represents the different paths through which a method can execute.

```csharp
public FlowAnalysisResults Analyze(ControlFlowGraph cfg)
{
    ArgumentNullException.ThrowIfNull(cfg);

    _transferFunction.Initialize(cfg);

    var exitStates = new Dictionary<BasicBlock, FlowDomain>();

    foreach (var block in cfg.Blocks)
    {
        exitStates[block] = new FlowDomain();
    }

    var locationStates =
        new Dictionary<ProgramLocation, FlowDomain>();

    var worklist = new Queue<BasicBlock>();
    var pending = new HashSet<BasicBlock>();

    foreach (var block in cfg.Blocks)
    {
        worklist.Enqueue(block);
        pending.Add(block);
    }

    while (worklist.Count > 0)
    {
        var block = worklist.Dequeue();
        pending.Remove(block);

        var inputState =
            MergePredecessorStates(block, exitStates);

        var previousState = exitStates[block];

        var outputState =
            ProcessBlock(block, inputState, locationStates);

        if (!outputState.EquivalentTo(previousState))
        {
            exitStates[block] = outputState;
            EnqueueSuccessors(block, worklist, pending);
        }
    }

    return new FlowAnalysisResults(locationStates);
}
```

The method maintains a collection of blocks that are waiting to be processed. Each time a block is processed, the engine obtains information from the blocks preceding it, uses that information to analyse the current block, and determines whether anything has changed since the last time the block was processed.

If something has changed, its successors are added to the queue so that they can be analysed again.

Suppose we are investigating why the engine keeps processing blocks when we expect the analysis to have finished. We would probably start by looking at the condition of the `while` loop.

```csharp
while (worklist.Count > 0)
```

There are two places in the method where blocks are added to the queue. The first is during initialisation, and the second is inside the loop, through the call to `EnqueueSuccessors`.

The second of these is particularly interesting because it depends on the outcome of the following comparison:

```csharp
if (!outputState.EquivalentTo(previousState))
```

To understand when this condition becomes true, we have to examine how both states are obtained.

```csharp
var inputState =
    MergePredecessorStates(block, exitStates);

var previousState = exitStates[block];

var outputState =
    ProcessBlock(block, inputState, locationStates);
```

Both `inputState` and `previousState` depend on the contents of `exitStates`. This dictionary is initialised before the loop and modified during each iteration in which a change is detected.

```csharp
exitStates[block] = outputState;
```

The value produced during one iteration can therefore influence what happens in a subsequent iteration, potentially causing more blocks to be added to the queue.

There are also details that we cannot understand without reading the other methods. For instance, we would need to examine `EnqueueSuccessors` to understand why `pending` is passed to it and how it prevents the same block from being queued repeatedly.

### Finding references to a variable

If we use Find All References on `worklist`, the editor can take us to its declaration, the places where it is modified and the places where it is read.

This is useful, but some of the statements we examined above do not refer to `worklist` at all. The comparison between `outputState` and `previousState`, for example, determines whether a method that modifies the queue will be called. Understanding the comparison requires following several other variables.

Finding references to those variables would give us more information, but we would have to repeat the process for each new variable we encountered.

What I wanted from SharpFocus was a way to perform some of this investigation automatically and present the results within the source file.

## Program slicing

The technique that SharpFocus uses is called program slicing. It was introduced by Mark Weiser in the early 1980s and has since been used in areas such as debugging, software maintenance and program analysis.

The idea is to identify the parts of a program that are relevant to a particular computation. We specify a variable or another location in memory that we are interested in, along with a location in the program. Together, these form what is known as the *slicing criterion*.

A program can be sliced in two directions, depending on what we want to find out.

### Backward slicing

A backward slice identifies statements that could have contributed to the value we are examining.

Consider `outputState` in the example from SharpFocus:

```csharp
var outputState =
    ProcessBlock(block, inputState, locationStates);
```

If we want to understand how this value is obtained, the first things we would look at are the arguments passed to `ProcessBlock`.

The current block comes from the queue:

```csharp
var block = worklist.Dequeue();
```

The input state comes from the states of other blocks:

```csharp
var inputState =
    MergePredecessorStates(block, exitStates);
```

These statements introduce further dependencies. The contents of the queue depend on where blocks were added to it, and the contents of `exitStates` depend on the initialisation of the dictionary and changes made during previous iterations.

This is the kind of relationship that a backward slice attempts to identify. Instead of stopping at references to `outputState`, the analysis follows the values involved in producing it.

There is an important distinction between identifying these dependencies and understanding exactly what happens inside `ProcessBlock`. If the analysis is restricted to the current method, it can identify the call and the arguments involved without necessarily being able to explain how the called method computes its result.

I will discuss this limitation in more detail later in the post.

### Forward slicing

A forward slice starts with a value and examines the statements that could depend on it.

Continuing with `outputState`, one of its immediate uses is the comparison with `previousState`.

```csharp
if (!outputState.EquivalentTo(previousState))
```

The result of this comparison determines whether the following two operations take place:

```csharp
exitStates[block] = outputState;
EnqueueSuccessors(block, worklist, pending);
```

The first operation stores the new state in the dictionary. The second can add more blocks to the queue.

On a subsequent iteration, the engine reads from the same dictionary when obtaining the input state for another block. A value produced during one iteration can therefore affect computations that take place later in the loop.

This is worth considering if we intend to change how `ProcessBlock` computes its result. The consequences of that change are not restricted to the immediate uses of `outputState`. They can extend to the number of times other blocks are processed and the information available to them during analysis.

These examples describe the dependencies we would want a slicer to identify. They are not a listing of the exact ranges returned by SharpFocus for this particular method.

## Different kinds of dependencies

So far, we have encountered two ways in which one statement can depend on another. The distinction between them is important when implementing a program slicer.

### Data dependencies

A data dependency exists when a computation uses a value produced elsewhere in the program.

The following two statements from `Analyze` are an example:

```csharp
var inputState =
    MergePredecessorStates(block, exitStates);

var outputState =
    ProcessBlock(block, inputState, locationStates);
```

The second statement uses the value produced by the first. If the value of `inputState` changes, the result of `ProcessBlock` could change as well.

The relationship can extend through several intermediate variables. A slicer follows these relationships so that the original source of a value can still be identified even when the value has been assigned to other variables along the way.

### Control dependencies

There are also relationships between statements that cannot be identified simply by examining the values being assigned.

Consider the conditional statement from the same method:

```csharp
if (!outputState.EquivalentTo(previousState))
{
    exitStates[block] = outputState;
    EnqueueSuccessors(block, worklist, pending);
}
```

The call to `EnqueueSuccessors` does not receive `previousState` or `outputState` as an argument. Nevertheless, both values are involved in determining whether the call takes place.

If the two states are equivalent, the method is not called. If they are different, it is called.

This is a control dependency. A statement can depend on the outcome of a condition even when it does not directly use any of the variables involved in evaluating that condition.

Without information about control dependencies, a slice could omit precisely the condition that explains why a particular operation occurs.

The challenge is identifying these relationships throughout a method, including situations involving nested conditions, early returns, loops and other constructs that affect the order in which statements can execute.

## How SharpFocus presents the analysis

### Focus mode

SharpFocus combines backward and forward slicing in a feature called Focus Mode. When you select a variable, the extension computes both slices and uses the resulting source ranges to determine which parts of the surrounding code should remain prominent.

The remaining code is faded rather than removed.

I prefer this approach because the surrounding code is still useful when trying to understand a particular statement. A method call might not be relevant to the value I am currently examining, but I might still want to read it to understand what the method is doing in a broader sense.

Fading the code also means that the statements remain in their original locations. The indentation, surrounding conditions and structure of the method are preserved.

### Display modes

SharpFocus has two display modes.

In Normal Mode, the emphasis is primarily on the code itself. Statements involved in the analysis remain visible while unrelated parts of the method are faded.

Advanced Mode presents additional information about the relationships between statements. It distinguishes locations that contribute to a value from those that use or transform it, and provides ways to navigate between them.

The following integration test from SharpFocus illustrates the kinds of relationships represented in the analysis:

```csharp
string Process(string input)
{
    var trimmed = input.Trim();
    var upper = trimmed.ToUpperInvariant();
    var message = $"Value: {upper}";

    Console.WriteLine(message);

    return message;
}
```

The test selects `upper` and examines the results of both slices.

It checks that `trimmed` appears among the sources in the backward slice. For the forward slice, it checks that the construction of `message` is identified as a transformation and that the call to `Console.WriteLine` appears as a sink.

A sink, in this context, is a location where the value is used without the analysis identifying a further assignment through which it propagates.

The test is deliberately simple. Its purpose is to verify that the extension receives the information it needs to distinguish these relationships when displaying a slice.

The complete test can be found in [`FocusModeAnalysisServiceIntegrationTests.cs`](https://github.com/trrahul/SharpFocus/blob/main/tests/SharpFocus.Integration.Tests/LanguageServer/FocusModeAnalysisServiceIntegrationTests.cs).

## What the analysis can and cannot tell us

### Static analysis and debugging

SharpFocus performs static analysis. It examines the source code without executing the application.

This means that the dependencies it identifies are relationships that could exist during an execution of the program. It does not know which path was actually taken during a particular execution or what values the variables held at the time.

Returning to the `DataflowEngine` example, a slice can help us understand the relationship between the contents of `exitStates` and the decision to add another block to the queue.

It cannot tell us which block kept being added to the queue during an actual execution, or which particular difference between the previous and current states caused the comparison to fail.

For that, we would still need to run the application and examine its state using a debugger, logging or another runtime diagnostic tool.

The slice can, however, help us decide which variables to examine and where to place the breakpoints.

### Following values across methods

The main analysis in SharpFocus operates within an individual method. It uses the control flow graph of that method to establish relationships between the operations it contains.

Method calls make this more difficult. A method can return a value, modify one of its arguments, change an object's internal state or perform operations that are not apparent from its signature.

For example:

```csharp
var outputState =
    ProcessBlock(block, inputState, locationStates);
```

If we examine the implementation of `ProcessBlock`, we discover that it modifies the `locationStates` dictionary as it processes the operations in the block.

Knowing this requires more information than the call site alone provides. A complete analysis would have to account for the behaviour of the called method and how its arguments relate to objects in the calling method.

The current implementation also has a separate mechanism for tracking fields across methods within the same class. It collects information about where a field is read or written and uses those locations when constructing its slices.

This is useful for investigating shared state in a class, but it is different from following every possible call through the application and determining how values propagate between methods.

### References and mutable objects

Another complication arises from the way C# handles reference types.

In the `DataflowEngine` example, the `exitStates` dictionary contains references to `FlowDomain` objects. Reading an entry from the dictionary gives us a reference to an object rather than necessarily creating an independent copy of it.

If that object is subsequently modified through another reference, the change may affect what is observed through the original reference.

For the analysis to account for this, it needs some way of representing memory locations and determining when two expressions might refer to the same object.

This is a subject known as alias analysis, which I will cover in the third part of this series.

## Using SharpFocus

### Visual Studio Code

SharpFocus is available from the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=RahulTR.sharpfocus).

You can also install it by entering the following command in the VS Code Quick Open panel (`Ctrl+P`):

```text
ext install RahulTR.sharpfocus
```

### JetBrains Rider

For Rider, open Settings, navigate to Plugins and search for SharpFocus.

The plugin is also available from the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/28984-sharpfocus).

### Examining a variable

Once installed, open a C# project and select a variable in the editor. Depending on the configured analysis mode, SharpFocus will either perform the analysis automatically or allow you to invoke it manually.

You can switch between Normal and Advanced display modes in the extension settings. The extension also provides navigation tools for moving between locations involved in a slice.

## The implementation

When I started looking into how to implement program slicing for C#, Roslyn was a natural starting point. It already provides information about the symbols, types and operations in a C# program, as well as APIs for obtaining control flow graphs.

What it does not provide directly is a program slice. SharpFocus has to work out which operations produce values, which operations consume them, how dependencies propagate through different paths in the graph, and how the results correspond to locations in the original source file.

The `Analyze` method we looked at earlier is responsible for part of this work. The reason it maintains a queue and repeatedly processes blocks is that information discovered while analysing one part of a method may change what we know about another part.

Loops are a particularly good example. Information obtained from analysing the body of a loop may need to be passed back to its beginning, which means the body has to be analysed again.

In [Part 2: The Analysis Engine](/posts/part2-core-technology/), I will go through this method in more detail, starting with how Roslyn represents a C# method as a control flow graph and how SharpFocus uses that graph to compute dependencies.
