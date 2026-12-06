---
layout: post
title: "Connect an AI coding assistant to a .NET MAUI Android app with XamlMcp"
description: "Connect XamlMcp to a debuggable .NET MAUI Android app through ADB and inspect its live logical UI from an AI coding assistant."
date: 2026-08-01 13:00:00 +05:30
categories: [Projects, Programming]
collection_id: xamlmcp
tags: [XamlMcp, XAML, MCP, MAUI, Android, dotnet]
toc: true
mermaid: true
---

In the [previous post](https://www.rahultr.dev/posts/getting-started-with-xamlmcp/), I explained how to add XamlMcp to a WPF application and inspect it using Claude Code or Codex.

With WPF, the application and the MCP server run on the same computer and can communicate through a named pipe. With Android, the application runs on a phone or an emulator, while the MCP server runs on your development machine. XamlMcp uses the Android Debug Bridge (ADB) to establish a connection between the two, without having to expose the application over the network.

## What you need

The examples in this post use XamlMcp `1.0.0-preview.2`. You will need:

- .NET MAUI 10.0.80.
- The .NET 10 SDK with the Android workload installed.
- Android SDK Platform Tools, which includes `adb`.
- An Android emulator or a physical device authorised for debugging.
- A debuggable application running on Android API 24 or later.

Taking screenshots requires API 26 or later. The MAUI package supports Windows and Android; iOS and Mac Catalyst are not supported in this preview.

## Adding XamlMcp to the application

### Installing the NuGet package

Open a terminal in your MAUI project and run:

```bash
dotnet add package XamlMcp.Maui --version 1.0.0-preview.2
```

If your project currently supports Android versions earlier than API 24, change the minimum supported version in your project file:

```xml
<SupportedOSPlatformVersion
    Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">
  24.0
</SupportedOSPlatformVersion>
```

### Initialising XamlMcp

Open `MauiProgram.cs` and call `UseXamlMcp()` before building the application:

```csharp
using XamlMcp.Maui;

public static MauiApp CreateMauiApp()
{
    var builder = MauiApp.CreateBuilder()
        .UseMauiApp<App>();

#if DEBUG
    builder.UseXamlMcp();
#endif

    return builder.Build();
}
```

Keep the call inside the `#if DEBUG` block. XamlMcp allows another process to inspect and interact with your application, so you generally only want to initialise it in builds used during development.

### Finding the Android package name

The MCP server needs to know which Android application to connect to. In a single-project MAUI application, you can normally find the package name in the project file under `ApplicationId`:

```xml
<ApplicationId>com.example.myapp</ApplicationId>
```

You will need this value when configuring Claude Code or Codex.

## Running the application

### Connecting a device

Start an Android emulator or connect your phone to the computer. You can check whether ADB has detected it by running:

```bash
adb devices
```

The device should appear in the list with the status `device`. If it appears as `unauthorized`, unlock the phone and accept the USB debugging prompt.

If several devices or emulators are connected, note the serial number of the one you want to use. An emulator might have a serial number such as `emulator-5554`.

### Building and launching the application

You can run the application from your IDE or use the following command from the project directory:

```bash
dotnet build -t:Run -f net10.0-android -c Debug
```

Leave the application running. The XamlMcp agent needs to initialise before the MCP server can discover it.

## Connecting Claude Code or Codex

As with WPF, the coding assistant starts the MCP server when it needs it. The difference here is that we also pass the Android package name to the server.

### Claude Code

```bash
claude mcp add --scope user xamlmcp-android -- dnx XamlMcp.Server@1.0.0-preview.2 --android-package com.example.myapp
```

### Codex

```bash
codex mcp add xamlmcp-android -- dnx XamlMcp.Server@1.0.0-preview.2 --android-package com.example.myapp
```

In either command, replace `com.example.myapp` with the package name of your application.

### Selecting a device

If you have more than one Android device connected to your machine, add the `--android-device` argument to whichever command you are using:

```bash
--android-device emulator-5554
```

Replace `emulator-5554` with the serial number you obtained from `adb devices`.

Once you have registered the server, start a new Claude Code or Codex session.

## Inspecting the application

### Checking the connection

With the Android application running, ask the assistant:

> Use XamlMcp to find my running Android application, attach to it, and show me its logical UI tree.

The assistant uses `list-apps` to discover the application, `attach` to connect to it, and `tree` to retrieve the hierarchy of MAUI elements. The result of `attach` also tells the assistant which operations are supported by the connected application.

If the assistant can retrieve the tree, you know that the connection between the server and the Android application is working.

### Investigating the UI

Suppose you are trying to find out why entering text into an `Entry` does not update another control on the page. You could ask the assistant to inspect the entry's bindable properties, enter some text, and examine which properties have changed.

You could also ask it to find the command associated with a button, check whether the command can execute, and invoke it if the control supports that operation.

For layout problems, it may be more useful to ask for a screenshot and have the assistant compare what is visible on the screen with the elements in the logical tree.

## How XamlMcp communicates with Android

### Finding the running application

When the XamlMcp agent starts inside the Android application, it begins listening on the device's loopback interface. It also writes a file to the application's private storage containing the information needed to connect to it, including a token generated for that particular launch.

Android normally prevents other applications from accessing these files. However, when an application is debuggable, ADB provides a command called `run-as` which allows us to execute commands under that application's identity.

For example, to list files in the private storage of a debuggable application, you can run:

```bash
adb shell run-as com.example.myapp ls
```

XamlMcp uses the same mechanism to read the file written by the agent. This is why the MCP server needs to know the Android package name.

### Establishing the connection

Since the agent is listening on the device's loopback interface, the MCP server cannot connect to it directly from your development machine. Instead, it asks ADB to forward a local port to the port on which the agent is listening inside Android.

The connection looks like this:

```mermaid
flowchart TD
    subgraph Host["Development machine"]
        direction TB
        A["Claude Code / Codex"]
        B["XamlMcp.Server"]
        A <-->|MCP · stdio| B
    end

    subgraph Device["Android device / emulator"]
        subgraph App["MAUI application process"]
            direction TB
            C["XamlMcp.Maui"]
            D["MAUI logical UI tree"]
            C <--> D
        end
    end

    B <-->|TCP over ADB port forwarding| C

```

Requests from the assistant go to the MCP server, which forwards them to the agent inside the application. When the connection ends, the server removes the port forward it created.

### Authentication and Debug builds

Before the server can send inspection requests, it authenticates using the token it read from the application's private storage. The token, private file paths, port numbers and raw ADB output are not passed on to the assistant through MCP.

If the installed application is not debuggable, `run-as` will not allow the server to read its private files. This is also why the Android connection does not work with a normal, non-debuggable Release build.

## What the assistant can inspect

### The logical tree

When you create a control in MAUI, such as a `Button` or an `Entry`, a handler creates and manages the corresponding native control. On Android, this is an Android view. The MAUI control and the Android view are separate objects, even though they represent what appears to the user as a single control.

XamlMcp exposes the MAUI elements rather than the native views behind them. This allows the assistant to inspect the same types of elements on Windows and Android. It can navigate the logical tree and search for elements by control type, name, text or style class.

If a custom handler creates a native Android view that has no corresponding MAUI element, that view will not appear in the tree returned to the assistant.

### Properties, styles and resources

Once the assistant finds an element, it can examine its bindable properties and observe changes to it while the application is running.

XamlMcp discovers bindable properties by looking for public static `BindableProperty` fields. This means the returned list may not include every property associated with a control.

The assistant can also inspect resources and examine the visual states of controls. The information available about styles is more limited than in WPF or Avalonia. For example, MAUI's visual states are reported rather than XAML pseudo-classes.

### Interacting with controls

The assistant can enter text, send input, and invoke commands or accessibility actions supported by a control. On Android, input is dispatched through the application's activity and view hierarchy rather than being injected at the operating system level.

The operations available for a particular element depend on the element itself and the accessibility behaviour of its native Android view.

### Screenshots

The assistant can take screenshots of the running application. This is useful when investigating problems with the appearance or layout of a page that are difficult to understand from the logical tree alone.

XamlMcp uses Android's `PixelCopy` API for screenshot capture, with a fallback to drawing ordinary views onto a canvas where available. Screenshots require API 26 or later. On API 24 and 25, you can still use the other inspection features.

### Packaged assets

The assistant can also enumerate and inspect files that have been included in the application as `MauiAsset` items.

## Troubleshooting

### The application does not appear

First, check that the application is running from a Debug build and that `UseXamlMcp()` was called during startup. Then check that the package name passed to `--android-package` matches the installed application.

Run `adb devices` to make sure your device is online and authorised. If several devices are connected, check that the correct serial number was passed through `--android-device`.

If ADB works in your terminal but XamlMcp cannot find it, check whether the Android SDK Platform Tools directory is in the `PATH` available to the process that starts the MCP server.

### ADB reports a `run-as` error

This usually means that the installed application is not debuggable or that the package name is incorrect. Check both before trying to connect again.

### Screenshots are unavailable

Check the Android version. If the assistant can retrieve the logical tree but cannot take screenshots on API 24 or 25, the connection itself is working. Screenshot capture requires API 26 or later.

### A visible control is missing from the tree

The control may be a native Android view without a corresponding MAUI element. XamlMcp returns the logical MAUI tree, so not every view visible on the screen will necessarily appear in it.

For more information, see the [XamlMcp documentation](https://www.rahultr.dev/xamlmcp/) and the [framework feature matrix](https://github.com/trrahul/XamlMcp/blob/master/docs/framework-feature-matrix.md), which describes the operations available for each supported framework.
