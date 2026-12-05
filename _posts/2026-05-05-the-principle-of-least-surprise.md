---
layout: post
title: The principle of least surprise
description: "Why a system should behave the way its users already expect."
date: 2026-03-05 17:49:51 +05:30
categories: [Design]
tags: []
---

When we use a piece of software for the first time, we already have some expectations about how it should behave. These expectations come from our experience with other applications, our understanding of the task we are trying to accomplish, and sometimes from conventions that have existed for decades. We rarely give much thought to these expectations until we encounter something that behaves differently.

The principle of least surprise, also known as the principle of least astonishment, suggests that a system should behave in a way that is consistent with what its users reasonably expect. This does not necessarily mean that every operation should be immediately intuitive to someone who has never used the system before. It means that once a person has developed an understanding of how the system works, they should be able to apply that understanding to other parts of it without frequently encountering exceptions.

## Expectations and conventions

A simple example of this is the use of `Ctrl+Z` to undo a change. Someone opening an unfamiliar text editor for the first time can reasonably expect this keyboard shortcut to undo their last edit. They do not need to read the documentation or examine the application's menus because they have already learned this behaviour from using other editors.

There are similar expectations surrounding the way applications handle unsaved changes. When I close a document, I generally intend to stop working on it, not necessarily to discard the changes I have made. An editor that asks whether I want to save those changes recognises the distinction between the two intentions. An editor that immediately discards them interprets my request more literally, but in doing so makes an assumption that could result in the loss of several hours of work.

I have encountered a similar problem with web applications. Sometimes, after spending a considerable amount of time writing something into a text field, I accidentally navigate away from the page. When I return, the contents of the field are gone. Although the browser has correctly performed the navigation I requested, I did not expect navigation to result in the loss of what I had written. Preserving a draft or warning me before leaving the page would have been more consistent with that expectation.

Another example is a form that clears all its fields when the server rejects a submission because one of them contains an invalid value. From the perspective of the implementation, the submission has failed and the server has returned a new form. From the perspective of the person filling it out, however, there was only one mistake to correct. There is no apparent reason to enter all the other information again.

In each of these cases, the surprising behaviour arises partly because the system interprets an operation in terms of its own implementation rather than what the person performing the operation is trying to accomplish.

## Differences between systems

An interesting example of this principle can be found in the way Unix and Windows handle open files.

On Unix-like systems, if a program has a file open and another program removes its directory entry, the first program can continue reading from and writing to the file. This is possible because the name of a file and the file itself are distinct. Removing the name does not immediately remove the underlying file while a process still holds an open reference to it. Once the remaining references are released, and provided there are no other links to the file, its storage can be reclaimed.

On Windows, attempting to delete an open file can fail, depending on how the other application opened it and which sharing permissions it specified. This sometimes leads to situations where a person trying to delete a file must first find out which application is using it, even though that application may not have any visible indication that it still has the file open.

I find the Unix behaviour more convenient in this particular situation because the two operations can proceed independently. The program using the file can finish its work, while the person removing it no longer has to concern themselves with which processes might be using it.

There are reasonable arguments for the Windows behaviour as well. Someone might prefer to be prevented from deleting a file that is still being modified by another program. This illustrates one of the difficulties with applying the principle of least surprise: people who have developed different expectations about the same operation may find different behaviours surprising.

Another example I like from Unix is the `-p` option of `mkdir`.

```bash
mkdir -p logs/2026/may
```

This command creates any missing directories along the specified path. If some or all of those directories already exist, it does not report an error merely because they exist. This is useful because, in many situations, what we want is for a particular directory to exist by the time the command finishes. Whether it was created during this invocation or was already present is of little concern to us. We can describe the result we want without having to inspect the filesystem and determine which individual directories need to be created.

## Programming languages

The principle applies to programming language design as well. When we learn the behaviour of an operator or a language construct, we tend to form a general understanding of it and apply that understanding when reading other pieces of code.

Consider the following expressions in JavaScript:

```javascript
2 + 2       // 4
"2" + 2     // "22"
"2" - 2     // 0
```

All three results follow the rules of JavaScript. The addition operator performs string concatenation when one of its operands is a string, whereas the subtraction operator attempts to convert its operands to numeric values.

What makes this behaviour potentially surprising is that the language applies different rules to the same pair of operand types depending on which arithmetic operator is used. A programmer who knows how the second expression behaves might reasonably expect a similar conversion to take place in the third, but that is not what happens.

A language can be internally consistent while still being difficult to predict for someone whose expectations come from another language or from a more general understanding of arithmetic. Consistency with the specification is important, but it is not the only kind of consistency that matters when designing a programming language.

This does not mean that implicit conversions or operator overloading are necessarily undesirable. Both can make programs easier to write and understand. Their usefulness depends partly on whether a programmer can establish a reasonably accurate understanding of when they occur and what they do.

## Why it matters

When software behaves unexpectedly, we have to spend some time understanding what happened before we can return to what we were doing. In isolation, this may only take a few seconds. The more significant problem is that repeated experiences of this kind can change the way we interact with the software.

If an editor has lost my work on several occasions, I may develop a habit of manually saving the document before doing anything that could potentially close it. If a web application has previously cleared a form I was filling out, I may copy its contents somewhere else before submitting it. These precautions are not particularly difficult, but they are additional work that would have been unnecessary if I could reasonably rely on the application to behave as expected.

The same thing happens when working with a programming language or a library. If similar operations have subtly different semantics, I may have to consult the documentation each time I encounter one of them instead of relying on what I have already learned. My understanding of one part of the system becomes less useful when working with another.

I think this is one of the more important aspects of the principle of least surprise. A well-designed system allows us to accumulate knowledge about how it works and gradually become more comfortable using it. Once we understand a few of its conventions, we can often work out how an unfamiliar part of the system behaves without having to learn it independently.

The less attention we need to devote to understanding the behaviour of the tool, the more attention we can devote to the work for which we are using it.
