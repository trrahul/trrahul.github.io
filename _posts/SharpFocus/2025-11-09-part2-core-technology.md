---
layout: post
title: "SharpFocus Part 2: The Analysis Engine"
description: "How the Roslyn slicer computes dependencies."
date: 2025-11-09 11:00:00 +0530
categories: [SharpFocus]
collection_id: sharpfocus
tags: [csharp, roslyn, ide-extension]
---
In [Part 1](/posts/part1-getting-started/), we looked at a method from SharpFocus's own analysis engine. The method keeps a queue of blocks that need to be analysed. As it processes each block, it compares the new state with the previous one and decides whether other blocks need to be analysed again.

I left out quite a bit of detail about what these blocks contain, what is stored in the states, and why the same block might need to be processed more than once. In this post, I want to go through those parts of the implementation.

## Representing a C# method

### Syntax, symbols and operations

When analysing C# code, we need to know more about a variable than its name. Two methods can contain local variables with identical names, for instance, without there being any relationship between them. A member access such as `customer.Address` also requires us to know the type of `customer` and which member the name `Address` refers to.

Roslyn provides a semantic model that can answer these questions. Given a node in the syntax tree, we can obtain the symbol it refers to, its type and other information about how the compiler interprets it.

Roslyn also exposes an operation tree through the `IOperation` interface. This is particularly useful for an analysis like SharpFocus because different kinds of operations are represented by different interfaces. A simple assignment is an `ISimpleAssignmentOperation`, which gives us its target and the value being assigned. A compound assignment has its own interface, as do method calls, property references and increments.

I can use these interfaces to identify reads and writes without having to recognise each of the ways an operation might have been written in C#.

### The control flow graph

The operation tree still does not give us a convenient way to follow the different paths through a method. For that, SharpFocus uses Roslyn's `ControlFlowGraph` API.

A control flow graph consists of basic blocks connected by directed edges. The operations within a block run in sequence. At the end of the block, execution may continue to one of several successor blocks, depending on the outcome of a condition. A loop introduces an edge that leads back to an earlier part of the graph.

Consider a method that calculates the total for an order:

```csharp
decimal ComputeOrderTotal(Order order, IPricingService pricing)
{
    if (order.Items.Count == 0)
        return 0m;

    decimal subtotal = 0m;
    foreach (var item in order.Items)
    {
        decimal unit = pricing.LookupPrice(item.Sku);
        if (item.Quantity >= 10)
            unit *= 0.9m;
        subtotal += unit * item.Quantity;
    }

    return order.IsTaxExempt ? subtotal : subtotal * 1.08m;
}
```

There are two ways to return from this method. If the order is empty, none of the calculations in the loop will take place. If there are items, the method will return to the beginning of the loop after processing each one. Within the loop, the price is sometimes modified before it is used to calculate the subtotal.

{% include diagram.html name="sharpfocus-cfg-basic-blocks" alt="Simplified control flow graph for ComputeOrderTotal, showing the early return, loop, conditional discount and back edge" caption="A simplified representation of the control flow. The blocks are grouped for illustration rather than taken directly from Roslyn." %}

The back edge is of particular interest here. When we reach `subtotal += unit * item.Quantity`, the value of `subtotal` may have come from its initial assignment or from an earlier iteration of the loop. When analysing the loop, we need to take both possibilities into account.

The actual graph produced by Roslyn is more detailed than the one in the diagram. It contains entry and exit blocks, and it can introduce additional operations, captures and regions to represent constructs such as `foreach` and conditional expressions.

In [`ControlFlowGraphFactory.cs`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/ControlFlowGraphFactory.cs), SharpFocus obtains the operation associated with the method or constructor and passes it to Roslyn:

```csharp
private static ControlFlowGraph? BuildControlFlowGraph(
    IOperation? operation,
    CancellationToken cancellationToken)
{
    return operation switch
    {
        IMethodBodyOperation methodBody =>
            ControlFlowGraph.Create(methodBody, cancellationToken),
        IConstructorBodyOperation ctorBody =>
            ControlFlowGraph.Create(ctorBody, cancellationToken),
        IBlockOperation block =>
            ControlFlowGraph.Create(block, cancellationToken),
        _ => null
    };
}
```

SharpFocus does not construct its own graph from the C# syntax. It works with the graph returned by Roslyn and associates its own analysis information with the blocks and operations in it.

## What the analysis stores

### Places and program locations

There are two types in SharpFocus that appear throughout the implementation: `Place` and `ProgramLocation`.

A [`Place`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Models/Place.cs) represents something in the program that can be read or written. It contains a Roslyn symbol and an optional sequence of member accesses. For example, `customer.Address.City` can be represented using the symbol for `customer`, followed by the symbols for `Address` and `City`.

Storing the symbols rather than their names allows the analysis to distinguish two unrelated variables with the same name. The access path also allows it to distinguish different members of the same object, such as `customer.Name` and `customer.Address`. Whether two different places can refer to the same memory is a separate question, which I will come back to in Part 3.

A [`ProgramLocation`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Models/Location.cs) identifies an operation in the control flow graph. It contains the basic block and the index of the operation within that block. SharpFocus uses the index immediately after the last operation to represent a block's branch value, when it has one.

A program location refers to a position in the analysed code, not a particular occurrence of that operation at runtime. Executing a statement a thousand times inside a loop does not give us a thousand different program locations.

### Dependency sets

SharpFocus needs to keep track of the operations that have contributed to the value of each place. This information is stored in [`FlowDomain`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Models/FlowDomain.cs).

The main data structure in the class is a dictionary:

```csharp
private readonly Dictionary<Place, HashSet<ProgramLocation>> _dependencies =
    new(PlaceComparer.Instance);
```

Consider the following two statements in `DataflowEngine.Analyze`, which we looked at in Part 1:

```csharp
var inputState = MergePredecessorStates(block, exitStates);
var outputState = ProcessBlock(block, inputState, locationStates);
```

The second assignment reads `inputState`, so any dependencies already associated with `inputState` can also contribute to `outputState`. The call to `ProcessBlock` and its assignment introduce a new program location to the dependency set. We also have to account for the other arguments to the call.

The analysis does not need to know the actual contents of a `FlowDomain` object to record this relationship. It needs to know which operations might have contributed to the values being read.

## How dependencies move through the graph

### The transfer function

The transfer function describes how the information we have about a program changes when we encounter an operation.

If we encounter an assignment, we want to know what is being written and which values are being read. For a compound assignment such as `subtotal += unit * item.Quantity`, the result also depends on the previous value of `subtotal`.

SharpFocus identifies these operations using two pieces of information it collects before beginning the worklist algorithm: the places read at each program location and the mutations detected at that location.

In [`DataflowTransferFunction.cs`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Engine/DataflowTransferFunction.cs), the read collector handles simple and compound assignments differently:

```csharp
case ISimpleAssignmentOperation assignment:
    CollectReadPlacesCore(assignment.Value, result);
    break;
case ICompoundAssignmentOperation compoundAssignment:
    CollectReadPlacesCore(compoundAssignment.Target, result);
    CollectReadPlacesCore(compoundAssignment.Value, result);
    break;
```

The previous value of the target is relevant for a compound assignment. For a simple assignment, collecting reads from the target in the same way would introduce a dependency on a value that is being overwritten. This fragment does not, by itself, account for every possible dependency involved in evaluating a complex assignment target.

The transfer function then constructs a dependency set for each mutation. It starts with the location of the mutation, adds the locations of any controlling branches, and includes the dependencies already associated with the places being read and their known aliases.

The following is the relevant part of `Apply`, with the surrounding code omitted:

```csharp
var dependencies = new HashSet<ProgramLocation> { mutation.Location };
dependencies.UnionWith(controlLocations);

foreach (var read in readPlaces)
{
    var aliases = _aliasAnalyzer.GetAliases(read);
    foreach (var alias in aliases)
    {
        var existing = inputState.GetDependencies(alias);
        dependencies.UnionWith(existing);
    }
}
```

What happens next depends on whether the analysis has identified other places that might refer to the target of the mutation. When there is only one target in the alias set, SharpFocus replaces its existing dependencies. When there are several, it adds the new dependencies to each of their existing sets. I will discuss why these two cases need different treatment in Part 3.

### Joining states at a branch

So far, we have looked at how one operation changes the state. When several branches lead to the same block, we also need a way to combine the states from those branches.

A short example makes the dependency sets easier to follow:

```csharp
int x;
if (condition)     // L1
    x = 1;         // L2
else
    x = 2;         // L3

int y = x;         // L4
```

At the end of the first branch, `x` depends on L2 and on the condition at L1. At the end of the second branch, it depends on L3 and L1. We do not know which branch will be taken at runtime, so when the branches meet, we retain the dependencies from both.

{% include diagram.html name="sharpfocus-dep-lattice" alt="Illustration of dependency sets from two branches being combined before the assignment y = x" %}

After the join, `x` has the dependency set `{L1, L2, L3}`. Assigning it to `y` adds L4 to that set. These are the intended dependency sets for this example, rather than output captured from SharpFocus.

The `Join` method in `FlowDomain` implements this operation by creating a new domain and adding the dependencies from both input domains. The existing domains are not modified.

### Why a lattice is useful here

This representation gives us a mathematical way of describing the relationship between two analysis states. A state contains at least as much dependency information as another if, for every place, its set contains all the dependencies in the other state.

The empty domain is the bottom element. Joining two states gives us the smallest state that contains the information from both. In this case, the join is simply the union of the dependency sets for each place.

This is why the data structure is described as a lattice. It gives the engine a consistent way of combining information when multiple paths through the program arrive at the same block.

For a fixed, finite set of places and program locations, there are only finitely many possible dependency sets. If the transfer functions are monotonic with respect to this ordering, iteration from the bottom can reach a stable state.

Monotonicity does not mean that an assignment is prohibited from removing old dependencies. It means that providing a transfer function with more input information cannot produce less output information than providing it with less input information. An ordinary assignment can replace the previous dependencies of its target and still be monotonic.

## Running the analysis

### Processing the blocks

We can now return to the `Analyze` method from Part 1. The main loop in [`DataflowEngine.cs`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Engine/DataflowEngine.cs) is:

```csharp
while (worklist.Count > 0)
{
    var block = worklist.Dequeue();
    pending.Remove(block);
    var inputState = MergePredecessorStates(block, exitStates);
    var previousState = exitStates[block];
    var outputState = ProcessBlock(block, inputState, locationStates);

    if (!outputState.EquivalentTo(previousState))
    {
        exitStates[block] = outputState;
        EnqueueSuccessors(block, worklist, pending);
    }
}
```

Before entering the loop, the engine creates an empty `FlowDomain` for every block and puts all the blocks on the worklist. When a block is taken from the queue, `MergePredecessorStates` joins the exit states of the blocks that precede it. This gives the state with which to begin processing the block.

`ProcessBlock` goes through the operations in order, applying the transfer function to the state and recording the result at each location:

```csharp
for (var index = 0; index < block.Operations.Length; index++)
{
    var location = new ProgramLocation(block, index);
    state = _transferFunction.Apply(state, location);
    locationStates[location] = state;
}
```

The branch value is processed separately after the operations, when one is present.

Once the block has been processed, the engine compares its new exit state with the one from the previous visit. `EquivalentTo` compares the contents of the dependency sets, not the identities of the `FlowDomain` objects. If the sets differ, the successors are queued for further analysis. The `pending` set prevents a block from being added to the queue again while it is already waiting to be processed.

### Why a loop needs to be analysed more than once

Consider the following method from `DataflowEngine`, which combines the exit states of a block's predecessors:

```csharp
private static FlowDomain MergePredecessorStates(
    BasicBlock block,
    Dictionary<BasicBlock, FlowDomain> exitStates)
{
    FlowDomain? merged = null;

    foreach (var predecessor in block.Predecessors)
    {
        if (!exitStates.TryGetValue(predecessor.Source, out var predecessorState))
        {
            continue;
        }

        merged = merged == null
            ? predecessorState.Clone()
            : merged.Join(predecessorState);
    }

    return merged ?? new FlowDomain();
}
```

Suppose a block has several predecessors. The first time the loop reaches the assignment to `merged`, the value of `merged` may have come from its initialisation to `null`. On a later iteration, it can have come from an earlier execution of that same assignment.

An analysis that goes through the operations in source order only once would not account for the latter case when it first encounters the assignment. Once the information from the loop body has been carried back to the beginning of the loop, it needs to analyse the body again.

We can follow just this relationship in a simplified form. Call the initial assignment to `merged` A and the assignment inside the loop B. On the first visit to the loop body, the dependency set coming from the initialisation contains A. After processing B, the new state can contain both A and B. That information is passed back to the beginning of the loop. If another visit produces the same set, there is nothing further to discover about this particular relationship. The other places and control dependencies in the real method would also need to settle.

This is a fixpoint. The engine has reached a state where another application of the analysis does not change the information it has already obtained. Notice that this is quite different from executing the loop to see how many predecessors it actually processes. The analysis works with a finite set of operations in the graph, regardless of how many iterations the loop might perform at runtime.

## Accounting for control flow

In Part 1, we looked at the conditional call to `EnqueueSuccessors` in `Analyze`. The call does not read `outputState` directly, but whether it occurs depends on the comparison between `outputState` and `previousState`.

For a backward slice of a value written inside a branch, we would also like to retain the condition that determines whether the write occurs.

### Finding the controlling blocks

To work out which blocks depend on a particular branch, SharpFocus uses dominators and post-dominators in [`ControlFlowDependencyAnalyzer.cs`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Analyzers/ControlFlowDependencyAnalyzer.cs).

A block A dominates block B if every path from the entry of the graph to B passes through A. A post-dominator describes a related relationship in the other direction: A post-dominates B if every path from B to the exit passes through A.

Think of the two assignments to `x` in the earlier example. Whichever branch is taken, execution eventually arrives at `int y = x`. The block containing that assignment post-dominates the block containing the condition. The two branches meet there, so the condition determines which assignment to `x` is performed, but not whether `y` is assigned at all.

The control dependency analyser attempts to find the region of the graph affected by each branch by walking its successors until a calculated post-dominator is reached. It converts the controlling blocks to program locations, usually corresponding to their branch values. The transfer function adds these locations when calculating the dependencies of a mutation.

There is a detail in the current implementation worth noting. When choosing the immediate post-dominator, it sorts candidate blocks by the size of their post-dominator sets in ascending order. This can select a block farther towards the exit rather than the nearest common successor. Consequently, the region marked as control-dependent can be larger than intended. The explanation above describes the intended relationship, not a guarantee that the current implementation computes it exactly in every graph.

## Producing the slice

The worklist algorithm produces information about the dependencies of places at program locations. SharpFocus still needs to turn that information into something the editor can use.

{% include diagram.html name="sharpfocus-pipeline" alt="SharpFocus analysis pipeline from source code and control flow through alias and mutation analysis, fixpoint computation, slice extraction and editor highlighting" %}

### Backward and forward queries

The language server builds a [`FlowAnalysisCacheEntry`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/FlowAnalysisCacheEntry.cs) from the results. Besides the dependencies, it stores the locations at which each place is read, the detected aliases and the targets of mutations at each location.

An important detail is that the cache combines the dependency sets for a place from the states recorded throughout the method. The backward query therefore obtains a method-wide collection of dependencies for that place. It is not necessarily the set of reaching definitions for the precise occurrence of the variable under the cursor.

The [`BackwardSliceStrategy`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/Slicing/BackwardSliceStrategy.cs) retrieves these dependencies and maps the corresponding operations back to their positions in the source code.

The [`ForwardSliceStrategy`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/Slicing/ForwardSliceStrategy.cs) works differently. Starting with the selected place, it looks for reads of that place and its aliases. When a read is associated with an operation that writes to another place, it adds that target to a queue and looks for reads of it in turn. This is how the analysis can continue through intermediate variables. The current implementation is based on these recorded reads and mutation targets, rather than a complete, statement-sensitive forward slice of all data and control dependencies.

### Returning the results to the editor

Roslyn operations generally have an associated syntax node. Using that node, SharpFocus can obtain the range of characters in the original source file that corresponds to an operation. The language server returns these ranges, along with information about the relationships it found, to the extension.

Focus Mode combines the ranges from the backward and forward queries. The extension uses them to decide which parts of the method to highlight and which parts to fade. This is the behaviour we looked at in Part 1.

## A few things left to discuss

I have deliberately left out much of the detail about references and method calls. It is relatively straightforward to describe a dependency between two local integers. The same is not true when several variables can refer to one object, or when the operation that modifies an object is a call to a method whose body the analysis has not examined.

For example, in `DataflowEngine.Analyze`, `EnqueueSuccessors` modifies the queue and the pending set, but those changes are not explicit assignments at the call site. The mutation detector in the current implementation handles recognised assignments, increments, decrements and `ref` or `out` arguments. It does not automatically infer the effects of arbitrary calls such as `Queue<T>.Enqueue` or every call receiving a reference type. That is one of the limitations of the current analysis.

In [Part 3: Advanced Analysis Techniques](/posts/part3-advanced-concepts/), I will go into how SharpFocus deals with aliases, why the transfer function sometimes replaces a dependency set and sometimes retains its previous contents, and what information the extension can obtain about fields used across multiple methods.
