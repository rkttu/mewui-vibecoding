# MewUI Application Template — Copilot Workspace Instructions

These instructions govern how GitHub Copilot (agent mode and CLI) generates code and operates within this workspace.

---

## 1. Project Overview

- **Project type**: **Template repository** for building desktop applications with MewUI
- **UI framework**: [Aprillz.MewUI](https://github.com/aprillz/MewUI) — cross-platform (Win32/macOS/X11) NativeAOT-compatible GUI framework
- **Package version**: `Aprillz.MewUI@0.15.0` (metapackage: Core + all platforms/rendering backends)
- **Platform**: .NET 10 (C# 14)
- **Code model**: **File-based App** (single `.cs` file with `#:package` directives for dependency declarations, no `.csproj` required)
- **Build tool**: `dotnet run` (File-based App), `dotnet` CLI

---

## 2. File-based App Coding Rules

### 2.1 Basic Structure

This template uses the .NET 10 File-based App model, which composes an app from a single `.cs` file without a `.csproj`. NuGet dependencies are declared via `#:package` directives at the top of the file.

```csharp
#!/usr/bin/env dotnet
#:package Aprillz.MewUI@0.15.0

using Aprillz.MewUI;
using Aprillz.MewUI.Controls;

var app = Application.Create()
    .UseTheme(ThemeVariant.Light)
    .BuildMainWindow(() => new Window
    {
        Title = "My MewUI App",
        Content = new TextBlock { Text = "Hello, MewUI!" }
    });

app.Run();
```

### 2.2 File-based App Rules

- The first line of the file must always be the shebang line `#!/usr/bin/env dotnet`.
- Place `#:package` directives below the shebang line. They must appear above any `using` statements.
- Package reference format: `#:package Aprillz.MewUI@0.15.0`
- When additional packages are needed, add them as separate lines in the same format:
  ```csharp
  #!/usr/bin/env dotnet
  #:package Aprillz.MewUI@0.15.0
  #:package System.Text.Json@10.0.0
  ```
- Run: `dotnet run <filename>.cs`
- Validate file-based apps with `dotnet build <filename>.cs` first, then `dotnet run <filename>.cs`.
- Run file-based app validation commands sequentially. Do **not** run multiple `dotnet build`, `dotnet run`, or RID validation commands for the same `.cs` file in parallel, because the transient generated project and temp cache are not optimized for concurrent access.
- Do **not** target a generated `<filename>.csproj` path directly during validation. In this workspace, the generated project file is transient and not part of the repository.
- When the user asks for a desktop app without specifying an OS, default to a **cross-platform startup path** instead of hard-coding Windows-only initialization.
- On Unix systems (Linux/macOS), you can run the file directly after `chmod +x <filename>.cs` with `./<filename>.cs`.
- Only switch to a `.csproj`-based project when multiple files are required.
- In a single-file, top-level File-based App, prefer plain static helper functions such as `CreateApplicationBuilder()` over local extension-style helpers. C# extension methods must live in a non-generic static class, so a top-level helper like `static ApplicationBuilder UsePlatformForCurrentOs(this ApplicationBuilder builder)` will fail with `CS1106` / `CS1061`.
- In a single-file, top-level File-based App, top-level local functions are **not** visible from named type declarations in the same file. If a `Window` subclass or other declared type needs shared logic, move it into a `static` helper class or a method on that type; otherwise `CS8801` can occur.

### 2.3 Key MewUI Namespaces

| Namespace | Purpose |
|-----------|---------|
| `Aprillz.MewUI` | `Application`, `ApplicationBuilder`, `Window`, core types |
| `Aprillz.MewUI.Controls` | `Button`, `TextBlock`, `StackPanel`, `Grid`, and other UI controls |
| `Aprillz.MewUI.Animation` | Animations |
| `Aprillz.MewUI.Input` | Input handling |
| `Aprillz.MewUI.Rendering` | Rendering pipeline |
| `Aprillz.MewUI.Resources` | Resources/assets |

### 2.4 MewUI App Initialization Pattern

Follow the `Application.Create()` → `ApplicationBuilder` chaining → `.Run()` sequence:

```csharp
Application.Create()
    .UseTheme(ThemeVariant.Dark)
    .UseAccent(Accent.Blue)
    .BuildMainWindow(() => new MainWindow())
    .Run();
```

For **file-based apps in this workspace**, do **not** assume the metapackage will auto-register the runtime platform host/backend during startup. If startup throws `InvalidOperationException: No platform host registered`, explicitly register and select the platform/backend before `Application.Create()`.

If the user did **not** request an OS-specific app, prefer an OS-aware startup factory such as:

```csharp
using Aprillz.MewUI;

// Select the platform host and rendering backend for the current OS.
static ApplicationBuilder CreateApplicationBuilder()
{
    if (OperatingSystem.IsWindows())
    {
        Win32Platform.Register();
        Direct2DBackend.Register();
        return Application.Create()
            .UseWin32()
            .UseDirect2D();
    }

    if (OperatingSystem.IsLinux())
    {
        X11Platform.Register();
        MewVGX11Backend.Register();
        return Application.Create()
            .UseX11()
            .UseMewVGX11();
    }

    if (OperatingSystem.IsMacOS())
    {
        MacOSPlatform.Register();
        MewVGMacOSBackend.Register();
        return Application.Create()
            .UseMacOS()
            .UseMewVGMetal();
    }

    throw new PlatformNotSupportedException(
        "This app supports Windows, Linux (X11), and macOS.");
}

// Apply shared app configuration after the OS-specific builder is selected.
CreateApplicationBuilder()
    .UseTheme(ThemeVariant.Dark)
    .UseAccent(Accent.Blue)
    .BuildMainWindow(() => new MainWindow())
    .Run();
```

Notes:
- `Win32Platform` and `Direct2DBackend` are exposed from the root namespace `Aprillz.MewUI`, even though they come from platform/backend packages.
- The equivalent cross-platform helpers are also exposed from `Aprillz.MewUI`: `X11Platform`, `MacOSPlatform`, `MewVGX11Backend`, and `MewVGMacOSBackend`.
- Prefer `.UseWin32()` + `.UseDirect2D()` on Windows, `.UseX11()` + `.UseMewVGX11()` on Linux, and `.UseMacOS()` + `.UseMewVGMetal()` on macOS when building an OS-agnostic app.
- Only hard-code a single platform/backend when the user explicitly requests an OS-specific build.
- `WindowSize.Resizable(width, height, minWidth, minHeight, maxWidth, maxHeight)` requires `maxWidth` and `maxHeight` to be positive numbers. `0` is **not** treated as "unbounded" and will throw `ArgumentOutOfRangeException` during window construction.

`ApplicationBuilder` extension methods:
- `.UseTheme(ThemeVariant)` — Set the default theme mode
- `.UseAccent(Accent)` — Set the accent color
- `.UseSeed(ThemeSeed, ThemeSeed)` — Set light/dark seed palettes
- `.UseMetrics(ThemeMetrics)` — Override theme metrics
- `.BuildMainWindow(Func<Window>)` — Set the main window factory
- `.UseWin32()` — Select the Win32 platform host on Windows
- `.UseDirect2D()` — Select the Direct2D rendering backend on Windows
- `.UseX11()` — Select the X11 platform host on Linux
- `.UseMewVGX11()` — Select the MewVG X11 backend on Linux
- `.UseMacOS()` — Select the macOS platform host
- `.UseMewVGMetal()` — Select the MewVG Metal backend on macOS

### 2.5 Key Window Properties

Use `Title`, `Content`, `WindowState`, `StartupLocation`, `AllowsTransparency`, `CanClose`, `CanMaximize`, `CanMinimize`, `Topmost`, `ShowInTaskbar`, `Opacity`, `ExtendClientAreaTitleBarHeight`, etc.

---

## 3. .NET 10 / C# 14 Coding Rules

### 3.1 General Rules

- Actively leverage the latest C# 14 language features.
- Use nullable reference types correctly.
- Minimize reflection usage for NativeAOT compatibility (MewUI is a NativeAOT-compatible framework).

### 3.2 Key C# 14 Features

- **`field` keyword**: Use it to access the backing field of auto-properties directly.
  ```csharp
  public string Name
  {
      get => field;
      set => field = value?.Trim() ?? throw new ArgumentNullException(nameof(value));
  }
  ```
- **Extension types**: Use `extension` blocks.
  ```csharp
  public implicit extension StringExtensions for string
  {
      public bool IsNullOrEmpty => string.IsNullOrEmpty(this);
  }
  ```
- **Extended `params` collections**: Use `params ReadOnlySpan<T>`, `params IEnumerable<T>`, etc.
- **`Lock` type**: Use `System.Threading.Lock` with `lock` statements.
  ```csharp
  private readonly Lock _lock = new();
  ```

### 3.3 Coding Style

- Use file-scoped namespaces (`namespace X;`) when working with multiple files.
- Use primary constructors actively.
- Prefer pattern matching (`is`, `switch` expressions).
- Use `var` only when the type is obvious; use explicit types when unclear.
- Use collection expressions (`[1, 2, 3]`) actively.
- Use keyword types instead of BCL names: `string` over `String`, `""` over `string.Empty`.
- Suffix asynchronous methods with `Async` (e.g., `GetDataAsync`).

---

## 4. MCP Server Usage Guidelines

Use the following MCP servers in GitHub Copilot CLI and agent mode. Only these 3 are used.

Configuration file locations:
- **VS Code agent mode**: `.vscode/mcp.json`
- **Copilot CLI**: `.copilot/mcp-config.json`

Both files are included in this repository, so they work immediately after cloning without additional setup.

### 4.1 HandMirrorMcp (.NET Assembly/NuGet Inspection)

- **Run**: `dnx HandMirrorMcp@0.1.1 --yes`
- **Purpose**: NuGet package API verification, build error resolution, type/namespace exploration
- **Mandatory usage**:
  - Before using any API from `Aprillz.MewUI` or other NuGet packages
  - When encountering `CS0234`, `CS0246`, `CS1061`, or other namespace/type errors
  - When the exact API signature of a package needs to be confirmed
- **Workflow**:
  1. `inspect_nuget_package` → List namespaces/types in the package
  2. `search_nuget_types` → Search for specific types (e.g., `*Button*`, `*Panel*`)
  3. `inspect_nuget_package_type` → Get exact member signatures
- **Important**: Do not guess APIs from web documentation or training data. Always inspect the actual assembly via HandMirrorMcp for accurate API information.
- When using MewUI controls, properties, or events, always specify `Aprillz.MewUI.Core@0.15.0` as the inspection target.
- Do not infer namespaces from package names alone. Confirm the actual namespace via inspection. Example: `TextBase` is in `Aprillz.MewUI.Controls`, while Windows/backend registration helpers such as `Win32Platform` and `Direct2DBackend` are in `Aprillz.MewUI`.
- When implementing cross-platform startup, inspect the non-Windows helper types as well. In `0.15.0`, `MacOSPlatform`, `X11Platform`, `MewVGMacOSBackend`, and `MewVGX11Backend` are also exposed from `Aprillz.MewUI`.
- Before planning inheritance/custom overrides, confirm whether the target control is `sealed`. Example: `MultiLineTextBox` is `sealed` in `0.15.0`, so text-change tracking should use the inherited `TextBase.TextChanged` event or composition instead of subclassing.
- When inspecting startup helpers, target the concrete defining packages rather than only the metapackage. In practice, inspect `Aprillz.MewUI.Platform.Win32`, `Aprillz.MewUI.Backend.Direct2D`, `Aprillz.MewUI.Platform.X11`, `Aprillz.MewUI.Backend.MewVG.X11`, `Aprillz.MewUI.Platform.MacOS`, and `Aprillz.MewUI.Backend.MewVG.MacOS`. The runtime namespace is still `Aprillz.MewUI`, but metapackage searches may not surface those helper types reliably.
- For editor-like UIs, inspect `TextBase` as well as `MultiLineTextBox`. In `0.15.0`, undo/redo, clipboard actions, selection support, caret tracking, and `TextChanged` live on `TextBase`, not only on the derived control.
- MewUI often uses delegate properties and `Action` / `Action<T>` callbacks instead of `EventHandler`-style events. Verify whether a member should be assigned (`=`), subscribed (`+=`), or called directly. Example: `MenuItem.Click` is a settable `Action` property, not a CLR event.
- For menu shortcuts, inspect `MenuItem.Shortcut` and `KeyGesture` before adding manual key binding code. In `0.15.0`, setting `MenuItem.Shortcut` automatically integrates with `Window.KeyBindings`.
- Show/hide behavior is controlled with `UIElement.IsVisible` (a `bool`) rather than a WPF-style `Visibility` enum. Do not search for or invent `Visibility.Collapsed` / `Visibility.Hidden` patterns.

### 4.2 Microsoft Learn (Official .NET Documentation)

- **Purpose**: Official .NET 10 / C# 14 documentation, API references, and guides
- **When to use**:
  - Looking up .NET 10 BCL (Base Class Library) API usage
  - Consulting official C# 14 language feature specifications/examples
  - Referencing File-based App model documentation
  - Checking NativeAOT deployment guides

### 4.3 Context7 (Library Documentation Context)

- **Purpose**: Fetch the latest documentation and examples for open-source libraries as context
- **When to use**:
  - Looking up MewUI usage examples and patterns
  - Querying the latest documentation for third-party library integrations
  - Supplementary reference when usage patterns are unclear after confirming API signatures via HandMirrorMcp

---

## 5. Build and Run

### 5.1 File-based App

```bash
# Run directly
dotnet run app.cs

# Run directly on Unix using shebang
chmod +x app.cs
./app.cs

# Release run
dotnet run app.cs --configuration Release

# NativeAOT publish (Windows)
dotnet publish app.cs -r win-x64 -c Release /p:PublishAot=true

# NativeAOT publish (Linux)
dotnet publish app.cs -r linux-x64 -c Release /p:PublishAot=true

# NativeAOT publish (macOS)
dotnet publish app.cs -r osx-arm64 -c Release /p:PublishAot=true
```

### 5.2 Platform/Backend Selection

The MewUI metapackage includes all platforms and rendering backends. Filter at publish time using `RuntimeIdentifier` and `MewUIBackend`:
- Platforms: `Aprillz.MewUI.Platform.Win32`, `Aprillz.MewUI.Platform.MacOS`, `Aprillz.MewUI.Platform.X11`
- Backends: `Aprillz.MewUI.Backend.Direct2D`, `Aprillz.MewUI.Backend.Gdi`, `Aprillz.MewUI.Backend.MewVG.*`

### 5.3 Cross-platform Validation

- For OS-agnostic apps, validate more than the host OS build path.
- Run host and RID validation commands sequentially, not in parallel. File-based App build outputs and caches can conflict when multiple builds target the same source file at the same time.
- Minimum validation set for this workspace:
  ```bash
  # Default build on the current OS
  dotnet build app.cs -nologo

  # Cross-platform startup validation
  dotnet build app.cs -nologo -p:RuntimeIdentifier=linux-x64
  dotnet build app.cs -nologo -p:RuntimeIdentifier=osx-arm64
  ```
- RID-based builds are useful here even on Windows because they catch missing platform/backend registrations and namespace mistakes in cross-platform startup code.
- Successful RID builds do **not** guarantee runtime dialog availability on Linux. MewUI file dialogs and message boxes on Linux may require `zenity` or `kdialog` to be present in `PATH`.
- Do not stop at successful compilation. Launch `dotnet run <filename>.cs` at least once on the host OS as a startup smoke test so immediate runtime failures such as invalid `WindowSize` arguments or other constructor-time configuration errors can surface.
- For GUI-focused file-based apps, CLI-driven runtime verification is limited. A successful `dotnet run` does **not** prove that the window stayed open, rendered correctly, or behaved as expected after launch.
- After launching a GUI app for runtime validation, ask the user to confirm what appeared on screen and whether the expected interactions worked. Treat CLI launch as a startup check, not as complete runtime proof.
- When a GUI app produces little or no console output, do not infer full success from silence; rely on surfaced exceptions plus explicit user confirmation for visible behavior.

---

## 6. Security Guidelines

- Always keep the OWASP Top 10 in mind.
- Always validate user input.
- Never hardcode secrets (API keys, connection strings, etc.) in code. Use environment variables.
- Use the latest `System.Security.Cryptography` APIs and avoid deprecated algorithms (MD5, SHA1, etc.).

---

## 7. Performance Guidelines

- MewUI is NativeAOT-compatible, so avoid reflection and dynamic code generation.
- Minimize allocations using `Span<T>` and `Memory<T>`.
- Use `StringBuilder` or interpolated string handlers instead of string concatenation.
- Actively use pooling with `ArrayPool<T>`, `ObjectPool<T>`, etc.
- Use immutable optimized collections such as `FrozenSet<T>` and `FrozenDictionary<TKey, TValue>`.

---

## 8. Documentation and Communication

- Write code review comments, PR descriptions, and commit messages in **Korean**.
- Write in-code comments in **English** (for international compatibility).
- Write project documents such as README and CHANGELOG in **Korean**.
- Follow Conventional Commits format for commit messages: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

---

## 9. Error Handling

- Throw exceptions with the most specific type possible (`throw new ArgumentNullException(nameof(param))`).
- Avoid broad exception catches like `catch (Exception)`.
- Use the `Application.DispatcherUnhandledException` event to handle UI thread exceptions.
- In `Aprillz.MewUI@0.15.0`, `Application.DispatcherUnhandledException` is a static application-level event. Subscribe with `Application.DispatcherUnhandledException += ...`, not `Application.Current.DispatcherUnhandledException += ...`.
- If the exception has been surfaced to the user and the app should continue running, explicitly set `DispatcherUnhandledExceptionEventArgs.Handled = true`.

---

## 10. Copilot Usage Notes

- Do not guess MewUI APIs. Always inspect the `Aprillz.MewUI.Core@0.15.0` package via HandMirrorMcp to confirm exact types, namespaces, and signatures.
- Ensure generated code is compatible with .NET 10 / C# 14. Do not use legacy patterns.
- Default to the File-based App model (`#:package` directives). Do not create a `.csproj` first.
- For Windows startup issues, treat `No platform host registered` as a runtime registration/configuration problem first. Register/select Win32 + Direct2D explicitly before debugging unrelated UI code.
- When the user asks for a generic desktop app, do not silently narrow scope to Windows. Start with OS-aware platform/backend selection unless the request explicitly limits the target platform.
- For cross-platform file dialogs, remember that `OpenFileDialogOptions.Filter` and `SaveFileDialogOptions.Filter` are platform-specific. A Windows filter string like `Text files (*.txt)|*.txt|All files (*.*)|*.*` should not be assumed to be ideal for Linux/macOS.
- In practice, gate Windows-style file dialog filters to Windows only. On Linux/macOS, prefer leaving `Filter` unset unless a platform-appropriate format has been confirmed.
- On Linux, dialog failures may be environmental rather than code bugs. If file dialogs or message boxes fail there, check for `zenity`/`kdialog` availability before changing unrelated application logic.
- For editable text controls, check whether extension by inheritance is actually supported before creating subclasses. In this workspace, prefer event-driven composition when MewUI controls are `sealed`.
- `NativeMessageBox.Show(...)` with `YesNo` / `YesNoCancel` prompts returns `bool?`: `true` = affirmative, `false` = negative, `null` = cancel or dialog close. Treat `null` as cancel rather than collapsing it into `false`.
- When validating a File-based App, do not fan out multiple build or run commands in parallel for the same source file. Prefer one command at a time to avoid transient cache or file-lock errors from the generated project artifacts.
- For GUI runtime validation, prefer asking the user to verify the launched result on screen instead of claiming full runtime success from CLI output alone.
- Do not leave `// TODO` comments; provide a complete implementation whenever possible.
- Only use the three MCP servers: HandMirrorMcp, Microsoft Learn, and Context7.

---

## 11. Known Issues & Version-Specific Workarounds

> The issues listed in this section are tied to specific package versions. Before applying a workaround, check whether the issue has been resolved in a newer release. If you are using a version newer than the affected range, skip the workaround entirely.

### 11.1 `MultiLineTextBox.Wrap = true` crashes on macOS 26 (Tahoe)

- **Affected versions**: `Aprillz.MewUI` 0.15.0 – 0.15.1
- **Platform**: macOS 26 (Tahoe) — all minor versions tested up to 26.4
- **Symptom**: Setting `MultiLineTextBox.Wrap = true` causes an `NSInvalidArgumentException` crash (`-[__NSCFType initWithTypefaceInfo:key:renderingMode:]: unrecognized selector`) during `NSWindow` initialization, before the window is displayed.
- **Root cause**: The `Wrap` property setter triggers a font descriptor lookup via CoreText/UIFoundation. On macOS 26, this corrupts the internal `__NSFontTypefaceInfo` font cache. When AppKit subsequently creates window chrome buttons (close/minimize/maximize), `+[NSFont systemFontOfSize:width:]` hits the corrupted cache and crashes.
- **Workaround**: Do **not** set `Wrap = true` on `MultiLineTextBox` when targeting macOS 26. The text box will function normally without word-wrapping. All other `MultiLineTextBox` properties (`Placeholder`, `Height`, `Padding`, etc.) are safe to use.
  ```csharp
  // ❌ Crashes on macOS 26:
  new MultiLineTextBox { Wrap = true }

  // ✅ Safe on all platforms:
  new MultiLineTextBox { Placeholder = "Type here...", Height = 500 }
  ```
- **Tracking**: Reported to the MewUI project. Remove this workaround once a fixed version is released and update the affected version range above accordingly.
