---
layout: post
title: Communicating Sequential Processes
description: "How CSP models concurrency as processes talking over channels."
date: 2026-05-07 15:48:02 +05:30
categories: [Programming]
tags: [csharp, go]
---

One of the difficulties in writing concurrent programs is managing access to shared data. When several threads need to read and modify the same data, we usually introduce some form of synchronisation to ensure that an operation performed by one thread does not interfere with an operation being performed by another. Although individual synchronisation mechanisms such as mutexes are relatively simple to understand, reasoning about their use across an entire application can become quite difficult.

Communicating Sequential Processes (CSP) is a model of concurrency introduced by Tony Hoare in a [paper published in 1978](https://dl.acm.org/doi/10.1145/359576.359585). It describes a way of organising concurrent programs as a collection of processes that communicate with one another. If you have worked with goroutines and channels in Go, you have already used a form of this model. Go inherited much of its approach to concurrency from languages developed at Bell Labs, including Newsqueak, Alef and Limbo. Russ Cox has written an interesting account of this history in [Bell Labs and CSP Threads](https://swtch.com/~rsc/thread/).

## Shared memory and communication

Consider an application in which two threads need to access two resources, each protected by a separate lock. One thread acquires the first lock and then attempts to acquire the second, while the other thread acquires the locks in the opposite order. If both threads acquire their first lock before attempting to acquire the second, neither will be able to proceed. We can prevent this particular situation by establishing an order in which the locks must be acquired, but maintaining that order becomes more difficult as the application grows. The code responsible for acquiring the locks may reside in different components, and a developer modifying one of those components may not be aware of the assumptions made by the others.

There is also the question of how much data should be protected by each lock. Using a single lock to protect a large portion of the application's state makes it easier to reason about access to that state, but it also prevents threads from performing operations that could otherwise have executed independently. Using several smaller locks allows more operations to proceed concurrently, at the cost of having to understand the relationships between those locks. Neither approach is inherently wrong, and the appropriate choice depends on how the application uses the data.

An alternative is to organise the application so that a particular piece of data is accessed by only one process. Suppose we have a collection that several threads need to modify. Rather than allowing each thread to access the collection directly, we could have a single process responsible for maintaining it. The other processes would send messages describing the operations they want to perform, and the process responsible for the collection would handle those messages sequentially. Since the collection is no longer being modified from several places, we do not need to synchronise access to it in the same way.

This is the idea behind one of Rob Pike's better-known [Go proverbs](https://go-proverbs.github.io/):

> Do not communicate by sharing memory; instead, share memory by communicating.

In Go, communication between goroutines is commonly performed using channels. The following example creates a goroutine that performs a computation and sends its result to another goroutine.

```go
ch := make(chan int)

go func() {
    ch <- compute()
}()

result := <-ch
```

The goroutine performing the computation does not need to know anything about the goroutine that will eventually use the result. It only needs a reference to the channel through which the result will be communicated. Similarly, the receiving goroutine does not need to know how the result was computed or which goroutine computed it. If the result is not yet available, the receiving goroutine waits until a value is sent through the channel.

C# provides a similar mechanism through `System.Threading.Channels`, which can be used to communicate between asynchronous operations.

```csharp
var channel = Channel.CreateUnbounded<WorkItem>();

_ = Task.Run(async () =>
{
    await channel.Writer.WriteAsync(new WorkItem(payload));
    channel.Writer.Complete();
});

await foreach (var item in channel.Reader.ReadAllAsync())
{
    await ProcessAsync(item);
}
```

In this example, one task writes an item to the channel and another reads and processes it. The writer calls `Complete()` to indicate that it will not produce any further items, allowing the reader to terminate its loop once the remaining items have been consumed.

It is worth noting that sending an object through a channel does not necessarily prevent it from being accessed by the sender. In C#, for instance, if we send a reference to a mutable object, both the sender and the receiver will have references to the same object. The same problem exists in Go when sending pointers or values that contain references to mutable data. If we want to use channels as a means of transferring responsibility for a piece of data, we have to ensure that the sender stops modifying it once it has been sent. Alternatively, we can communicate using immutable values or copies of the data.

## Synchronous communication and buffering

In Hoare's original formulation of CSP, communication between two processes is synchronous. A process attempting to send a message waits until another process is ready to receive it, and a process attempting to receive a message waits until another process is ready to send one. This is also how an unbuffered channel behaves in Go.

```go
ch := make(chan int)
```

Sometimes it is useful to allow the sending process to continue without waiting for the receiving process on every operation. Go supports this through buffered channels, which can hold a specified number of values before the sender needs to wait.

```go
ch := make(chan int, 100)
```

Consider an application that receives records from a network connection and processes them individually. Some records may take longer to process than others, and during that time, several additional records may arrive. A buffered channel allows the process receiving the records to continue its work even while the other process is occupied. As long as the processing rate is sufficient to keep up with the average rate at which records arrive, the buffer can accommodate temporary differences between the two.

If the records consistently arrive faster than they can be processed, however, the buffer will eventually become full. At that point, sending another record to the channel requires waiting until the receiving process has removed an existing one. This is a form of backpressure, where the rate at which one part of the application produces work is constrained by the rate at which another part can consume it.

Suppose a producer generates 1,000 items per second and a consumer can process only 800. If we use an unbounded queue between them, the number of pending items increases by approximately 200 every second. Increasing the capacity of a bounded channel would allow the producer to continue for longer before it has to wait, but it would not address the difference in their processing rates. This distinction is important when deciding how much buffering to introduce into an application. A buffer is useful for accommodating variations in the rate at which work arrives, but it cannot compensate indefinitely for insufficient processing capacity.

## Communication through multiple channels

A process may need to communicate through several channels, and it may not know beforehand which of them will have a value available. For example, a goroutine responsible for processing incoming jobs may also need to listen for a signal indicating that the application is shutting down. Waiting exclusively on the job channel would prevent it from responding to the shutdown signal until another job arrived.

Go provides the `select` statement for situations like this.

```go
select {
case msg := <-jobCh:
    process(msg)

case <-done:
    return
}
```

The goroutine waits until one of the channel operations can proceed. If a job becomes available, it processes the job, whereas receiving a value from the `done` channel causes it to return. If both operations can proceed, Go selects one of them pseudo-randomly. The order in which the cases are written does not establish a priority between them.

C# does not have a direct equivalent of `select`, although similar behaviour can be achieved using `Task.WhenAny` and asynchronous channel operations. For the particular case of cancellation, it is usually simpler to pass a `CancellationToken` to the channel reader.

```csharp
await foreach (
    var item in channel.Reader.ReadAllAsync(cancellationToken))
{
    await ProcessAsync(item);
}
```

When using `Task.WhenAny` to wait on multiple channels, we also need to account for the operations that remain pending after one of them completes. This makes implementing the equivalent of a Go `select` somewhat more involved than it might initially appear.

## CSP and the Actor model

The Actor model is another approach to concurrency based on communication between independent computational entities. It is used in languages such as Erlang and in frameworks such as Akka. Although it shares several similarities with CSP, there is a useful distinction in how communication is organised.

In the Actor model, an actor has an identity through which other actors can communicate with it. An actor receives messages through its mailbox and processes them according to its implementation. When we want to send a message to a particular actor, we generally need a reference to that actor. In the channel-based form of CSP used in Go, communication is instead performed through channels that exist independently of the goroutines using them.

Suppose we have an application that retrieves records from a database and validates them. Using channels, the goroutine retrieving the records only needs to know which channel it should send them to. Initially, we might have a single goroutine receiving and validating those records. If validation becomes expensive, we could introduce several goroutines that read from the same channel and perform the work concurrently. The producer would not need to change because it was never concerned with which goroutine received a particular record.

There are other situations where the identity of the recipient is important. If we are modelling an application with several active network connections, for example, it might be useful to represent each connection as an actor. Other components can then send messages to the actor responsible for a particular connection without needing to know how that connection is maintained internally.

These are differences in how the two models encourage us to organise applications rather than things that one model can do and the other cannot. Actor-based systems can distribute work among several actors through routers, and a goroutine can have a dedicated channel through which other goroutines communicate with it. The choice becomes more meaningful when considering whether the application is primarily concerned with processing data through a sequence of operations or with maintaining independent entities that have their own identities and state.

## Composing processes

One of the things I like about working with channels is how naturally they allow us to construct processing pipelines. Suppose we have an application that reads data from a source, parses it into records, validates those records and eventually stores them somewhere. Each of these operations can be implemented as a separate stage that reads from one channel and writes to another.

The parsing stage, for example, could be implemented as follows:

```go
func parse(raw <-chan []byte) <-chan Record {
    out := make(chan Record)

    go func() {
        for data := range raw {
            out <- parseRecord(data)
        }

        close(out)
    }()

    return out
}
```

The function creates an output channel and starts a goroutine that reads from the input channel. Each item is parsed and sent through the output channel. When the input channel is closed and its remaining items have been consumed, the loop terminates and the goroutine closes its output channel. The calling function receives the output channel immediately, without having to wait for the parsing operation to complete.

The validation stage can be implemented in much the same way.

```go
func validate(records <-chan Record) <-chan Record {
    out := make(chan Record)

    go func() {
        for r := range records {
            if r.Valid() {
                out <- r
            }
        }

        close(out)
    }()

    return out
}
```

Since each function receives a channel and returns another, we can connect the two operations without either having any knowledge of the other.

```go
raw := ingest(source)
parsed := parse(raw)
valid := validate(parsed)
```

The parsing stage does not know whether the data it receives was read from a file, retrieved from a database or received over a network connection. It is equally unaware of what happens to a record after it has been parsed. This makes it possible to test the parser independently by supplying a channel containing known input and examining the records it produces. It also allows us to replace individual stages or introduce additional ones without modifying the implementations of the surrounding stages.

This is quite similar to the way Unix programs can be composed using pipes.

```bash
ingest | parse | validate
```

Each program reads from its standard input and writes to its standard output. The shell establishes the connections between them, and the programs themselves do not need to know which other programs are involved in the pipeline.

The examples above omit error handling and cancellation, both of which become important when implementing a pipeline in an actual application. Consider what would happen if the validation stage stopped consuming records because it encountered an error. The parsing stage might remain blocked indefinitely while attempting to send the next record, and the ingestion stage could eventually become blocked for the same reason. The stages therefore need some means of being notified when the pipeline can no longer continue, even if they do not communicate with one another directly.

## Limitations

Organising a concurrent program around communication does not eliminate deadlocks. If two goroutines need to exchange values and both attempt to receive before sending, neither can proceed. More complicated dependencies can arise when several processes communicate through a series of channels. Although we may have removed the need to reason about the order in which locks are acquired, we still need to understand the order in which communication can occur and whether any of the processes might end up waiting indefinitely.

There are also plenty of situations where shared memory is the simpler approach. Consider a small collection that is read frequently and modified occasionally. We could have a goroutine that owns the collection and require every other goroutine to send it a message whenever it needs to retrieve a value. This would mean that even a simple read operation involves sending a request and waiting for a response. Protecting the collection with a mutex or using an appropriate concurrent data structure may be both simpler and more efficient.

Communication itself has a cost. Sending a value through a channel requires coordination between the sender and the receiver, and a blocked goroutine may need to be suspended and scheduled again when the operation can proceed. If an application processes large numbers of very small items, it may be more efficient to send several items together rather than communicate each one individually. Whether this is worthwhile depends on the workload, particularly because accumulating items into batches can increase the time each individual item spends waiting to be processed.

What I find most useful about CSP is the way it encourages us to consider which part of an application should be responsible for a particular piece of data. In an application where several threads can modify the same data directly, understanding the possible changes to that data requires examining all the places from which it can be accessed. If we can arrange for one process to maintain the data and receive requests from the other processes, much of that behaviour can be understood by examining the implementation of a single process. This does not necessarily make the entire concurrent program simpler, but for applications that lend themselves to this kind of separation, I find it an easier way to reason about changes to their state.
