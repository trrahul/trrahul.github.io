---
layout: post
title: "SharpFocus Part 3: Advanced Analysis Techniques"
description: "Following data flow across method and class boundaries."
date: 2025-11-09 12:00:00 +0530
categories: [SharpFocus]
collection_id: sharpfocus
tags: [csharp, roslyn, ide-extension]
---
In [Part 2](/posts/part2-core-technology/), we looked at how SharpFocus uses Roslyn's control flow graph to compute dependencies within a method. We also looked at the transfer function, which determines how those dependencies change as the analysis encounters assignments and other operations.

There were a few things I left out. We have not yet looked closely at what happens when two variables refer to the same object, or when the operation that changes an object is a call to another method. These are fairly common situations in C#, and they are some of the more difficult parts of implementing a program slicer.

I also want to explain how SharpFocus deals with fields that are used by several methods in a class, since that part of the extension works quite differently from the analysis we looked at in the previous post.

## Aliasing

### Copying a reference

Consider the `ProcessBlock` method from the [`DataflowEngine`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Engine/DataflowEngine.cs) class we looked at in Part 1:

```csharp
private FlowDomain ProcessBlock(
    BasicBlock block,
    FlowDomain inputState,
    Dictionary<ProgramLocation, FlowDomain> locationStates)
{
    var state = inputState;

    for (var index = 0; index < block.Operations.Length; index++)
    {
        var location = new ProgramLocation(block, index);
        state = _transferFunction.Apply(state, location);
        locationStates[location] = state;
    }

    if (block.BranchValue != null)
    {
        var branchLocation =
            new ProgramLocation(block, block.Operations.Length);
        state = _transferFunction.Apply(state, branchLocation);
        locationStates[branchLocation] = state;
    }

    return state;
}
```

The first statement assigns `inputState` to `state`. Since `FlowDomain` is a class, this assignment does not create another `FlowDomain`. Both variables initially refer to the same object.

The distinction matters because `FlowDomain` is mutable. If we were to call `state.Clear()` immediately after the assignment, we would also clear the domain that was passed in as `inputState`.

This is not what happens in the actual method. The `Apply` method returns a new domain, created by cloning the input domain and modifying the clone. After the first call to `Apply`, `state` refers to a different object. Reassigning `state` does not change the object to which `inputState` refers.

There are therefore two different situations to account for within this method. At its beginning, a mutation made through `state` could be observed through `inputState`. Later, after `state` has been reassigned, the same may no longer be true.

An analysis that treats the variables as unrelated will miss the first relationship. An analysis that treats them as aliases throughout the method will report dependencies that do not exist later in its execution.

### How SharpFocus finds aliases

The current implementation of [`BasicAliasAnalyzer`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Analyzers/BasicAliasAnalyzer.cs) walks the operations in a method's control flow graph before the dataflow analysis begins.

When it encounters an assignment, it tries to construct a `Place` for the target and the value being assigned. If the value is a reference type, or a parameter passed by reference, it records a relationship between the two places.

```csharp
private void AnalyzeAssignment(ISimpleAssignmentOperation assignment)
{
    var targetPlace = _placeExtractor.TryCreatePlace(assignment.Target);
    var valuePlace = _placeExtractor.TryCreatePlace(assignment.Value);

    if (targetPlace == null || valuePlace == null)
        return;

    if (IsReferenceTypeOrRefParameter(assignment.Value))
    {
        AddAlias(targetPlace, valuePlace);
    }
}
```

The relationship is stored in both directions. If `state` is recorded as an alias of `inputState`, looking up the aliases of either place will include the other.

The analyzer also examines `ref` and `out` arguments in method calls. It conservatively records possible alias relationships among arguments passed by reference. It does not enter the called method and follow the arguments into the parameters declared there.

### Where this approach loses precision

The alias map is built once for the method. It does not maintain a separate set of alias relationships at each location in the control flow graph. In the `ProcessBlock` example, the relationship established by `var state = inputState` remains in the map even after `state` is reassigned.

There is another limitation that becomes apparent when looking at the tests. One of the cases in [`BasicAliasAnalyzerTests`](https://github.com/trrahul/SharpFocus/blob/main/tests/SharpFocus.Core.Tests/Analyzers/BasicAliasAnalyzerTests.cs) contains the following assignments:

```csharp
object a = new object();
object b = a;
object c = b;
```

All three variables refer to the same object. However, the test currently checks only the relationships established by the individual assignments: `a` with `b`, and `b` with `c`. A lookup in the underlying alias map does not necessarily return the complete set of aliases reachable through several assignments.

These are two separate problems. In one case, the analyzer retains a relationship for longer than it should. In the other, it does not necessarily discover every relationship that exists. Simply retaining more aliases does not resolve the latter problem.

A more complete implementation would have to account for both the propagation of references through assignments and the changes to those relationships as execution moves through the method. This would involve integrating alias information into the dataflow state rather than relying entirely on a map constructed in advance.

## Updating dependency sets

### Strong updates

In Part 2, we saw that `FlowDomain` stores a set of contributing program locations for each place. When the transfer function encounters a write, it needs to decide what to do with the dependencies that were already associated with the target.

For an ordinary assignment to a local integer, the decision is straightforward:

```csharp
int count = 10;  // L1
count = 20;      // L2
```

After L2, the value of `count` no longer depends on L1. There is no reason to retain the first assignment in its dependency set at this point in the analysis. Replacing the set in this way is called a strong update.

A conditional assignment can also be a strong update. Consider a slightly different version:

```csharp
int count = 10;  // L1

if (reset)       // L2
    count = 20;  // L3

return count;
```

On the path through L3, the original value is overwritten. On the path that skips L3, the original value remains. It is when the two paths meet that the analysis needs to combine their dependency sets. The fact that the assignment is inside an `if` does not, by itself, make it a weak update.

### Weak updates

The situation is different when we cannot establish which object a write will affect. For example:

```csharp
var primary = new Settings { Timeout = 30 };
var fallback = new Settings { Timeout = 60 };

Settings selected = primary;
if (useFallback)
    selected = fallback;

selected.Timeout = 90;
return primary.Timeout;
```

Here `Settings` is assumed to be a class with a writable `Timeout` property. At the final assignment, `selected` could refer to either object. If it refers to `fallback`, the timeout of `primary` remains 30. Otherwise it becomes 90.

If an analysis represents both objects as possible targets of the write, it cannot discard the existing dependency sets for both of them. Doing so would suggest that both objects were definitely modified. Instead, it can retain their previous dependencies and add the new ones. This is a weak update.

The example illustrates the reason for weak updates. It is not a claim that SharpFocus currently computes a complete set of possible references for this code.

### The implementation

SharpFocus's [`DataflowTransferFunction`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Engine/DataflowTransferFunction.cs) makes the choice using the number of aliases it obtains for the target of a mutation:

```csharp
if (targetAliases.Count == 1)
{
    result.SetDependencies(targetAliases.First(), dependencies);
}
else
{
    foreach (var alias in targetAliases)
    {
        foreach (var dependency in dependencies)
        {
            result.AddDependency(alias, dependency);
        }
    }
}
```

`SetDependencies` replaces the set associated with a place, whereas `AddDependency` retains the previous contents and adds another location to it.

This is a relatively simple rule. If the analyzer reports only one target, the transfer function replaces its dependencies. Otherwise, it retains the existing dependencies for each of the reported aliases. The condition is not a proof that the write has exactly one concrete memory location as its target. It depends on how well the alias analyzer represents the references in the program.

In the `ProcessBlock` example, the alias between `state` and `inputState` may therefore cause old dependencies to be retained even after the two variables refer to different objects. Improving the alias analysis would allow the transfer function to make a better decision about which dependencies can be discarded.

## Operations that modify objects

### Writes that Roslyn exposes directly

The [`RoslynMutationDetector`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Analyzers/RoslynMutationDetector.cs) uses Roslyn's operation interfaces to recognise assignments, initialisers, increments and decrements. It also examines arguments passed using `ref` or `out`, since the called method can write to the storage provided by the caller.

Compound assignments are particularly worth distinguishing from simple assignments. When the analysis encounters `counter += amount`, it needs to retain the dependencies of the old value of `counter` as well as those of `amount`. The read collector in the transfer function therefore examines both the target and the right-hand side of a compound assignment. For a simple assignment, it examines the right-hand side.

### Writes inside method calls

Returning to the worklist in `DataflowEngine.Analyze`, consider these operations:

```csharp
var block = worklist.Dequeue();
pending.Remove(block);
```

Both calls change a collection. `Dequeue` removes an item from the queue while returning it, and `Remove` changes the set if the supplied item is present. Neither change is expressed as an assignment to `worklist` or `pending`.

The same issue appears later in the method:

```csharp
EnqueueSuccessors(block, worklist, pending);
```

The implementation of `EnqueueSuccessors` includes the following loop:

```csharp
foreach (var successor in GetSuccessorBlocks(block))
{
    if (pending.Add(successor))
    {
        worklist.Enqueue(successor);
    }
}
```

If we are interested in the contents of `worklist`, this is an important part of the code. The queue can be modified depending on the successors of `block` and the contents of `pending`.

The current mutation detector does not infer the side effects of arbitrary method calls, including these collection methods. The analysis can encounter reads of the receiver and arguments at the call site, but it does not necessarily record the corresponding writes to the collections. The call to `EnqueueSuccessors` is not followed into its body by the intra-method analysis either.

One way to improve this would be to describe the effects of commonly used methods. A summary for `Queue<T>.Enqueue`, for instance, could describe the change to the receiver and the contribution of the supplied argument to its contents. A summary for `Dequeue` would have to account for both the returned value and the change to the queue. Describing the two methods in terms of reads and writes alone would still lose information about the order of the elements, but it would allow the analysis to account for mutations that it currently misses.

For methods defined in the application itself, the alternative would be to analyse their bodies and construct summaries that can be used at the call site. I have not implemented general interprocedural effect analysis in SharpFocus.

### Properties and indexers

There is a related problem with properties. A property access can look like a field access while executing arbitrary code in a getter or setter. The current [`RoslynPlaceExtractor`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Core/Utilities/RoslynPlaceExtractor.cs) can represent a property as part of a place's access path. That lets it distinguish member accesses, but it does not automatically analyse the getter or setter at each use.

Array elements are represented more coarsely. For an array element reference, the extractor currently returns the place for the array itself rather than creating a distinct place for the index. Consequently, writes to `values[0]` and `values[1]` cannot in general be distinguished using that representation.

## Following fields across methods

### An example from the language server

The analysis we have discussed so far operates within a single method. This is useful for local variables, but a field may be initialised in one method, modified in another and read in several others.

The [`InMemoryFlowAnalysisCache`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/InMemoryFlowAnalysisCache.cs) class in the language server provides an example. It contains these two fields:

```csharp
private int _hitCount;
private int _missCount;
```

In `TryGet`, the counters are passed by reference to `Interlocked.Increment` depending on whether an entry was found:

```csharp
if (_entries.TryGetValue(documentPath, out var members) &&
    members.TryGetValue(memberId, out var stored))
{
    Interlocked.Increment(ref _hitCount);
    entry = stored;
    return true;
}

Interlocked.Increment(ref _missCount);
entry = null;
return false;
```

The counters are then read in a different method:

```csharp
public FlowAnalysisCacheStatistics GetStatistics()
{
    var entryCount = _entries.Sum(static pair => pair.Value.Count);
    var hits = Volatile.Read(ref _hitCount);
    var misses = Volatile.Read(ref _missCount);
    return new FlowAnalysisCacheStatistics(entryCount, hits, misses);
}
```

If we select `_hitCount`, it is useful to see its accesses in both methods. However, the control flow graph of `TryGet` does not contain the operations in `GetStatistics`, and vice versa.

### Building a summary of the class

SharpFocus handles fields using a separate analysis. The [`ClassSummaryBuilder`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.Analysis/Builders/ClassSummaryBuilder.cs) visits the operation trees of ordinary methods, constructors and property accessors in the containing type. It also records field initialisers. For each field reference it finds, it records the source location, the containing method and whether the field is being read, written or both.

Focus Mode uses the [`CrossMethodSliceComposer`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/CrossMethodSliceComposer.cs) to turn that information into a set of ranges to highlight. For the backward query, it selects the write and read-write accesses. For the forward query, it selects the read and read-write accesses.

This is not the same analysis as the one we ran over a method's control flow graph. It does not work out which call to `TryGet` contributed to a particular call to `GetStatistics`, or follow the resulting `hits` variable into the constructor of `FlowAnalysisCacheStatistics` across class boundaries. It collects field references from the methods it has examined.

There is also an interesting limitation in the example above. The builder treats arguments passed by `ref` or `out` as possible writes. Consequently, the reference in `Volatile.Read(ref _hitCount)` can be classified as a read-write access even though the method is used here to read the value. To distinguish it from `Interlocked.Increment`, the analysis would need to know something about the methods being called, rather than relying on their parameter declarations alone.

## Other parts of C#

### Async methods

An `await` introduces a situation in which another part of the application may execute before the current method resumes. In a UI application, for example, a user can interact with other controls while an event handler is awaiting an operation. The state observed after the `await` may be different from the state observed before it.

Roslyn provides an operation-based control flow graph for async methods, but it is not the compiler-generated state machine. SharpFocus does not model the possible interleavings with other asynchronous operations or threads. Analysing the local flow of values around an `await` is therefore different from establishing all the ways in which shared state can change during the suspension.

### Lambdas and LINQ

Consider the lambda in the cache's `GetStatistics` method:

```csharp
var entryCount = _entries.Sum(static pair => pair.Value.Count);
```

The `pair` variable is a parameter of the lambda. It is not a variable captured from the surrounding method. In fact, the lambda is declared `static`, which prevents it from capturing local variables or instance state.

A non-static lambda can also refer to variables declared outside its body. If that lambda is used in a deferred LINQ query, it may run well after the query was constructed. The captured variables may have been modified by then. To follow the dependencies precisely, an analyzer would need information about the body of the lambda, the values it captures and where the sequence is eventually enumerated.

The current engine does not provide a general analysis that connects all of these operations across their execution boundaries.

## Reusing the analysis

### Caching method results

When using Focus Mode, a developer may select several variables in the same method within a short period of time. Much of the analysis is identical for each selection. The control flow graph has not changed, and the reads, mutations and dependency sets are the same. Only the place for which we are requesting a slice has changed.

The language server stores its computed analysis in [`InMemoryFlowAnalysisCache`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/InMemoryFlowAnalysisCache.cs). Entries are identified by the document path and a member identifier. The cached information includes the dependencies of places, their read locations, the aliases discovered by the analysis and the targets of mutations.

When the next request arrives for the same member, the [`AnalysisCacheCoordinator`](https://github.com/trrahul/SharpFocus/blob/main/src/SharpFocus.LanguageServer/Services/AnalysisCacheCoordinator.cs) checks whether that information is already available before invoking the dataflow engine. The editor can then ask for a different slice using the same cached results.

The current code still constructs a control flow graph while building a member analysis context, even when the analysis itself can be retrieved from the cache. The cache is primarily a cache of analysis results, rather than a separate cache of control flow graphs.

### Changes to the document

Once the source code has changed, the cached locations and dependencies may no longer refer to the right operations. The language server invalidates the document's analysis entries so that subsequent requests can obtain fresh results. Class summaries also have document-version information which is checked when a summary is requested.

This approach is fairly coarse. An edit to one method can invalidate results for other methods in the same document. It would be possible to retain more of the previous work by identifying which parts of the graph had changed and updating the affected states. The current implementation does not perform that sort of incremental fixpoint computation.

## Soundness and precision

When discussing a static analyzer, soundness and precision have fairly specific meanings. For an analysis that reports possible dependencies, soundness would require it to report every actual dependency within the language and execution model it claims to support. Precision concerns how many additional relationships the analysis reports that cannot occur.

The examples in this post illustrate why it is difficult to claim both properties for an analysis of real C# programs. The alias map can retain relationships after references have been reassigned, so the analysis may highlight more code than is necessary. At the same time, a method call whose effects are not modelled can cause an important dependency to be missed altogether.

There is also a separate issue with the way the current slicer queries the analysis results. As mentioned in Part 2, the cache combines the dependencies associated with a place throughout a method. It can therefore include an assignment that influenced the variable earlier in the method but no longer influences its value at the particular occurrence we selected. Supporting a more precise slicing criterion would require retaining and querying the location-specific information instead of relying only on the aggregated dependency sets.

For the time being, I treat the highlighted code as an aid to reading and investigating a method. I would not use the absence of a highlighted statement as proof that it cannot affect the behaviour I am examining. That is particularly important when working with reflection, dynamic dispatch, unsafe code, shared mutable objects and calls into libraries whose implementation the analyzer has not examined.

## Further work

The worklist in `DataflowEngine` gave us a way of computing dependencies through the paths of a method. Much of the remaining work is in improving the information passed into that algorithm and the way its results are queried.

I would like to be able to distinguish aliases at different locations in a method, account for the effects of common collection operations and eventually follow data through method calls. The last of these also raises the question of how to handle a method that is called from several different places, where the arguments and their relationships may be different for each call.

A program slicer with full interprocedural analysis would be a considerably different undertaking from the class-wide field tracking in SharpFocus today. It would need to identify possible callees, represent their effects on the caller's state and deal with recursion and virtual dispatch. Those are subjects I would like to explore further.

The source code for SharpFocus, including its analysis engine and tests, is available on [GitHub](https://github.com/trrahul/SharpFocus).
