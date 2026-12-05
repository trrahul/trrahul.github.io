---
layout: post
title: "Notes on evaluating coding agents, part 2"
description: "Further notes on evaluating coding agents, covering configuration merging in Starship, recurring reminders in Memos, and the difference between what agents test and what they assume"
date: 2026-12-05 09:00:00 +0530
categories: [Programming]
tags: [ai, coding-agents, rust, go, testing]
---

In the [previous post](/posts/notes-on-evaluating-coding-agents/), I wrote about some of my experiences working with coding agents, particularly the problems I came across while investigating SymPy's code generator.

Something else I have noticed is that it is not always clear from an agent's response whether it has actually observed a particular behaviour or whether it has arrived at a conclusion by reading the implementation. I came across several instances of this while working with Starship, Memos and Excalidraw.


Something else I have noticed is that it is not always clear from an agent's response whether it has actually observed a particular behaviour or whether it has arrived at a conclusion by reading the implementation. I came across several instances of this while working with Starship, Memos and Excalidraw.

## Starship

[Starship](https://github.com/starship/starship) is a shell prompt written in Rust. It can display various pieces of information in your terminal, such as the current Git branch, the version of the programming language you are working with, and whether the last command you executed was successful.

Starship reads its configuration from a TOML file, which is usually located at `~/.config/starship.toml`. You can use a different configuration file by setting the `STARSHIP_CONFIG` environment variable.

I wanted to extend this so that Starship could read its configuration from multiple files, with the settings in the later files overriding those in the earlier ones. This would allow someone to maintain a common configuration across several computers while keeping the settings specific to each computer in a separate file.

For example, the common configuration might contain the following:

```toml
# base.toml

[character]
success_symbol = "[>](bold green)"
error_symbol = "[x](bold red)"
```

And the configuration for a particular machine might contain:

```toml
# local.toml

[character]
success_symbol = "[MINE>](bold green)"
```

When Starship loads these two files, it should use the `success_symbol` from `local.toml` while retaining the `error_symbol` from `base.toml`.

Both agents I worked with came up with essentially the same approach. They allowed multiple paths in the `STARSHIP_CONFIG` environment variable, using the same convention as the `PATH` environment variable.

```bash
export STARSHIP_CONFIG="$HOME/.config/starship/base.toml:$HOME/.config/starship/local.toml"
```

The separator is a colon on Linux and macOS and a semicolon on Windows. Rust already provides a function called `std::env::split_paths` for splitting strings of this kind, which both agents made use of.

There is, however, a problem with using a colon as a separator. Linux allows colons in file names, and someone using an existing version of Starship could have a configuration file with a name like this:

```bash
export STARSHIP_CONFIG=/tmp/x/we:ird.toml
```

Previously, Starship would have treated the entire string as the path to a configuration file. With the new implementation, it would interpret it as two separate paths.

One of the agents was aware of this and mentioned it in the summary as a small breaking change. The other tried to retain the existing behaviour by first checking whether the entire string referred to a file that existed. If it did, Starship would load that file without attempting to split the path.

I tested both implementations using the same set of configuration files. Apart from the file containing a colon in its name, they behaved almost identically.

The second implementation had a problem of its own, which I came across while testing Starship's commands for modifying its configuration. Starship allows you to change a setting from the terminal, and if the configuration file does not exist, it creates one.

```bash
STARSHIP_CONFIG=/tmp/x/n:ew.toml starship config add_newline false
```

Since the file does not exist yet, checking whether the entire path refers to an existing file does not help. The implementation split the string into `/tmp/x/n` and `ew.toml`, and because changes to the configuration were supposed to be written to the last file in the list, I ended up with a file called `ew.toml` in my current working directory.

There was also a problem with the `toggle` command, which allows you to enable or disable individual modules in Starship. Both implementations attempted to find the module in the last configuration file. If the module had been configured in the base file and was not present in the local file, the command would fail with the following message:

```text
Given module 'status' not found in config file
```

Both agents had mentioned this limitation in their summaries.

I continued with the first implementation. The `toggle` command was modified to read the module's current settings from the merged configuration and write the updated setting to the last file. This allowed it to override the setting from the base configuration without modifying the base file itself.

For the problem with colons, the revised implementations checked whether the entire path referred to an existing file. Both agents acknowledged that this would not work for files that had yet to be created.

One of the agents said that in the latter case, the configuration would be written to `/tmp/x/ird.toml`. When I tried it, the file was created in the current working directory instead. The agent had overlooked the fact that the second part of the split path was relative and that the first part had already been discarded.

I asked for the creation of new files to be handled as well. Both agents came up with essentially the same rule: the environment variable would be interpreted as a list only if it contained two or more paths, every path was absolute, and the entire string did not refer to an existing file.

This worked for the example I had given them. After splitting `/tmp/x/n:ew.toml`, the second path, `ew.toml`, would be identified as a relative path, and the entire string would instead be used as the name of the new configuration file.

But consider a path such as this:

```text
/tmp/d:/x.toml
```

Here, the directory `d:` has a colon at the end of its name. Splitting the string at the colon gives us `/tmp/d` and `/x.toml`, both of which are absolute paths. If the intended configuration file does not exist yet, the new rule would still interpret the string incorrectly.

The change also affected another case that had worked in the previous implementation:

```text
/a.toml::/b.toml
```

Because the empty entry between the two colons was not an absolute path, the entire string was now treated as a single file name, and neither configuration file was loaded.

At this point, one of the agents mentioned that there was no reliable way to distinguish between a single path and a list of paths using the existing environment variable. It suggested introducing a separate variable for specifying multiple configuration files.

I think that would have been a better approach. Someone using `STARSHIP_CONFIG` would continue to get the behaviour they had always had, while someone who wanted to load multiple files could use the new variable. It would also have saved us from having to devise increasingly complicated rules for interpreting the value of the existing variable.

There was something I liked about the way the agents tested their implementations. After writing the tests for merging configuration files, one of them deliberately removed part of the merging logic and ran the tests again. Four of them failed, after which it restored the code. The other agent did something similar while testing its subsequent changes.

I would like to see agents do this more often, particularly when they write both the implementation and the tests for it.

## Recurring reminders and daylight saving time

[Memos](https://github.com/usememos/memos) is a self-hosted note-taking application. I was working on adding reminders that could repeat daily, weekly or monthly, taking into account the user's time zone.

Suppose someone living in New York creates a reminder that repeats every day at 2:30 in the morning. On March 14, 2027, the clocks in New York will move forward from 2:00 AM to 3:00 AM. On that particular day, there is no such time as 2:30 AM.

The agent had decided that the reminder should occur at 3:30 AM on that day and relied on Go's `time.Date` function to handle the transition.

We can see what happens with a small Go program:

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    loc, _ := time.LoadLocation("America/New_York")
    t := time.Date(2027, time.March, 14, 2, 30, 0, 0, loc)
    fmt.Println(t)
}
```

The output is:

```text
2027-03-14 01:30:00 -0500 EST
```

The reminder would occur an hour earlier rather than an hour later.

If we try the equivalent example for Berlin, where the clocks move forward two weeks later, we get a different result.

```go
loc, _ := time.LoadLocation("Europe/Berlin")
t := time.Date(2027, time.March, 28, 2, 30, 0, 0, loc)
fmt.Println(t)
```

```text
2027-03-28 03:30:00 +0200 CEST
```

This time, Go moves the time forward by an hour, which is exactly what the agent expected to happen.

The documentation for `time.Date` actually mentions this. When the specified local time does not exist or occurs twice because of a daylight saving transition, the function returns a time using one of the two time zones involved in the transition. It does not guarantee which one.

The agent had written a test for this behaviour using Berlin as the time zone. The assertion in the test only checked that the hour returned by the function was not 2.

Even if the agent had used New York instead of Berlin, the test would still have passed.

I came across the problem while testing the running application. I created a daily reminder for 2:30 AM in New York and examined the time at which the server had scheduled its next occurrence.

The implementation was subsequently changed to handle skipped and repeated local times explicitly, rather than relying on `time.Date` to resolve them. The agent also tested the behaviour across several time zones and two years' worth of dates.

## Excalidraw

[Excalidraw](https://github.com/excalidraw/excalidraw) can take diagrams written in Mermaid syntax and convert them into shapes that can be manipulated on its canvas.

I was looking at an implementation of support for Mermaid timeline diagrams. Most of the feature had already been written, but there was a failing snapshot test.

One of the agents regenerated the snapshot, ran the tests and the type checker, and reported that most of the feature had already been implemented. All 174 tests passed. It mentioned that it had not opened the application to examine a timeline.

The other agent rendered two timelines, one arranged horizontally and the other vertically, and examined screenshots of both. In the vertical timeline, the main line of the diagram passed through the title text.

A snapshot test can tell us when the output has changed, but regenerating the snapshot assumes that the new output is acceptable. In this case, accepting the new snapshot left us with a passing test for a diagram that was visibly wrong.

There was also a rather unfortunate incident when both agents attempted to verify that their regression tests would fail without their fixes. They used `git stash` to temporarily remove their changes, but the file they were working on was new and had never been committed. Stashing it removed the entire file, causing tests to fail for unrelated reasons. One agent subsequently encountered conflicts while restoring the stash and had to recover the file manually. Nothing was lost, but given that the workspace contained uncommitted work, I would have been more comfortable with them simply making a temporary copy of the file.

## Reading the agents' summaries

While working on Memos, one of the agents asked me to run `buf generate` on my machine because it could not run the code generation tool in its own environment. It said that the command should only modify one generated file. When I ran it, several unrelated files changed and the project no longer compiled, because some of the plugins in the configuration did not have their versions pinned.

The agent knew which protobuf definition it had modified, but it had not been able to observe what the generation command would actually do.

I have no particular objection to agents making these kinds of predictions. There will inevitably be things that they cannot test in their environment.

While working on Starship, for instance, both agents were running on Linux and could not execute the Windows-specific tests. They looked for a way to build for Windows before eventually adding the tests and mentioning in their summaries that they had not been executed. I knew what remained to be tested and could decide whether to do it myself.

In the previous post, I mentioned that I had started paying more attention to the commands the agents used to run their tests. I now find myself doing much the same thing when reading their summaries.

When an agent describes how something behaves, I try to find the command or test from which it arrived at that conclusion. Sometimes I find that the agent has tested something slightly different from what it describes, as was the case with the reminders in Berlin. Sometimes it has arrived at the conclusion simply by reading the implementation.

It is usually the latter cases that I spend more time testing myself.
