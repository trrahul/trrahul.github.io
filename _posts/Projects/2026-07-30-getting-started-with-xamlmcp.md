---
layout: post
title: "Getting started with XamlMcp: inspect a running XAML app with AI"
description: "Add XamlMcp to a WPF app, connect Claude Code or Codex, and inspect the running UI through MCP."
date: 2026-07-30 12:00:00 +05:30
categories: [Projects, Programming]
collection_id: xamlmcp
tags: [XamlMcp, XAML, MCP, WPF, dotnet]
toc: true
mermaid: true
---

Suppose you are working on a WPF application and notice that the Save button is disabled. If you ask a coding assistant to investigate, it will probably look at the XAML, find the command bound to the button and read its `CanExecute` implementation.

Depending on the application, that might be enough to find the problem. But the button could also be disabled because one of its parent controls is disabled. The command might have been bound to a different object than you intended. Both are easier to investigate if you can inspect the button while the application is running.

As developers, we can do this using tools such as Snoop or Visual Studio's Live Visual Tree. I wanted coding assistants to have a similar way of examining a running application, which is why I built [XamlMcp](https://github.com/trrahul/XamlMcp).

XamlMcp works with WPF, Avalonia, WinUI 3 and .NET MAUI. In this post, I'll use a WPF application and show how to connect to it from Claude Code or Codex.

## What you need

The examples in this post use XamlMcp `1.0.0-preview.2`. You will need:

- A WPF application targeting .NET 8 or later.
- The .NET 10 SDK to run the XamlMcp server.
- An MCP client such as Claude Code or Codex.

## Adding XamlMcp to the application

### Installing the NuGet package

Open a terminal in your WPF application project and run:

```bash
dotnet add package XamlMcp.Wpf --version 1.0.0-preview.2
```

### Initialising XamlMcp

Open `App.xaml.cs` and call `AttachXamlMcp()` from the application's `OnStartup` method:

```csharp
using System.Windows;
using XamlMcp.Wpf;

public partial class App : Application
{
    protected override void OnStartup(StartupEventArgs e)
    {
        this.AttachXamlMcp();
        base.OnStartup(e);
    }
}
```

The method is conditional on the `DEBUG` compilation symbol. When you build the application using the normal Release configuration, the compiler leaves out the call to `AttachXamlMcp()`. There is no need to put it inside an additional `#if DEBUG` block.

The agent uses the application's dispatcher. If your WPF application creates windows on separate UI threads, windows belonging to those threads will not be available through this session.

## Running the application

Start the application in Debug mode from your IDE or run the following command from the project directory:

```bash
dotnet run --configuration Debug
```

Leave the application running. XamlMcp can discover applications that have been started with the agent attached, but it does not launch the application itself.

## Connecting Claude Code or Codex

The coding assistant communicates with a separate program called `XamlMcp.Server`. It is distributed as a .NET tool, and the MCP client starts it when needed. You do not have to launch it yourself.

### Claude Code

```bash
claude mcp add --scope user xamlmcp -- dnx XamlMcp.Server@1.0.0-preview.2
```

### Codex

```bash
codex mcp add xamlmcp -- dnx XamlMcp.Server@1.0.0-preview.2
```

Both commands use `dnx`, which is included with the .NET 10 SDK and allows you to run a .NET tool without installing it globally.

Start a new Claude Code or Codex session after registering the server.

## Inspecting the application

### Checking the connection

Open the coding assistant in your application's repository and ask:

> Use XamlMcp to list the running applications, attach to my application, and show me its UI tree.

The assistant can use `list-apps` to find the running application, `attach` to connect to it, and `tree` to retrieve its UI hierarchy. These are MCP tools that the assistant calls, rather than commands you need to enter in a terminal.

When the assistant attaches to an application, it also receives a list of the operations available for that session. This is useful because not every operation is supported by every UI framework.

### Investigating a control

Returning to the disabled Save button from earlier, you could ask the assistant:

> Find the Save button and determine whether it is enabled. Examine its properties and the command associated with it.

If you are investigating a problem with a style instead, you might ask:

> Take a screenshot of the application, inspect the selected control's styles and resources, and explain where its background colour comes from.

The assistant can use the information it obtains from the running application to decide which parts of the source code to examine. If the background comes from a style, for example, it can look for the definition of that style in the repository rather than searching for every place where the background might have been set.

## How XamlMcp works

### The framework agent and the MCP server

The NuGet package we added earlier runs inside the WPF application. It has access to WPF's APIs and uses them to find controls, examine their properties and interact with them. There are corresponding packages for the other supported frameworks because each framework provides its own APIs for doing these things.

The MCP server runs in a separate process. When the assistant makes a tool call, the server sends a request to the agent inside the application and returns the result to the assistant.

```mermaid
flowchart TD
    subgraph Host["Development machine"]
        direction TB
        A["Claude Code / Codex"]
        B["XamlMcp.Server"]

        subgraph App["WPF application process"]
            C["XamlMcp.Wpf"]
            D["WPF controls and UI tree"]
            C <--> D
        end

        A <-->|MCP · stdio| B
        B <-->|Named pipe| C
    end

```

### Communication between processes

On desktop platforms, the agent and server communicate through a named pipe restricted to the current user. Each launch of the application has its own credentials, which are used to authenticate the connection.

Both processes run locally. XamlMcp does not send the application's UI state to a hosted XamlMcp service. The assistant receives the results of its tool calls, and how those results are handled depends on the MCP client you are using.

On Android, the application runs on a different device and the server connects to it using ADB. I'll cover that setup in a [separate post](/posts/inspect-a-maui-android-app-with-xamlmcp/).

## What the assistant can inspect

### The UI tree

The XAML in a WPF application does not necessarily describe all the controls that are present at a particular moment. For example, the controls defined in a data template may not be created until the application has some data to display. Depending on how a list is virtualised, some of its items may not have corresponding controls at all.

XamlMcp lets the assistant navigate and search the tree of elements that currently exist. It can find a control and examine its parents and children, which can be useful when a control is affected by the state of another element in the tree.

### Properties, styles and resources

Determining the value of a dependency property in WPF often involves more than looking at the XAML in which the control is declared.

Suppose a button has a red background, but there is no `Background` property set on the button in XAML. The colour could have come from a style elsewhere in the application, a trigger within that style or a binding. Some code might also have assigned a new value after the button was created.

The assistant can read the current value of the property and examine its value source. It can also inspect styles, triggers and resources associated with an element. This information can help it narrow down where to look in the source code.

The assistant can change supported property values or clear local values as well. For instance, it could remove a locally assigned background to see how the control looks when the value is supplied by its style.

### Interacting with controls

The assistant can send input, examine command bindings and invoke commands or automation actions supported by a control.

This is useful when investigating a problem that only occurs after a particular sequence of interactions. The assistant could navigate to a page, select an item from a list and examine the controls that are created as a result.

In WPF, input is sent through the framework's routed input system rather than as physical mouse or keyboard input at the operating system level.

Some operations that change the application also return information about what was observed after the operation. The assistant can use this information to check the result of an interaction.

### Screenshots

XamlMcp can capture screenshots of windows and individual controls. The screenshots are returned as images through MCP.

This is particularly useful for layout problems. The assistant can examine the dimensions and other properties of a control, but it can also look at how the control actually appears alongside the rest of the application.

### Packaged assets

The assistant can enumerate and open packaged application assets where the framework supports this operation.

## Working with native Windows dialogs

### Why a separate driver is needed

Not every window opened by a WPF application is itself a WPF window.

Consider an application that uses the standard Windows file picker. The button that opens it belongs to the WPF application, but the file picker is a native Windows dialog. Its controls do not appear in the WPF tree, and the WPF agent cannot interact with them using its usual input tools.

Without another way to interact with the dialog, an assistant could open the file picker but would not be able to select a file and continue with the operation it was performing.

XamlMcp has an optional Windows Driver for working with these windows. Unlike the framework agent, the driver runs inside the MCP server and works with windows at the operating system level.

### Available operations

The driver adds four MCP tools:

| Tool | What it does |
| --- | --- |
| `dialog-wait` | Waits for a native dialog opened by the attached application. |
| `dialog-act` | Selects a button, sets a file name, accepts or cancels a dialog. |
| `window-list` | Lists the top-level windows belonging to the application. |
| `window-act` | Activates, moves, resizes or closes one of those windows. |

### Enabling the driver

The driver is disabled by default. To enable it, add `--enable-driver` to the command that your MCP client uses to start the server:

```bash
dnx XamlMcp.Server@1.0.0-preview.2 --enable-driver
```

If you have already registered XamlMcp with your coding assistant, update the existing server configuration to include the argument.

### Which windows the driver can interact with

The driver only works with windows owned by the process of the application to which the assistant is attached. When waiting for a dialog, it only considers dialogs that appeared after the most recent XamlMcp call that changed the application. This helps prevent it from interacting with a dialog that was
