# MewUI Copilot Vibe Coding Starter

This repository is a workspace template for building MewUI desktop applications with GitHub Copilot.

It is intentionally light on source code. The main value of this repository is the prompt configuration and MCP setup that teach Copilot how to work with:

- `Aprillz.MewUI@0.15.0`
- .NET 10 and C# 14
- single-file, file-based apps
- cross-platform desktop startup
- real package/API inspection instead of guessing

In other words, this repo is designed for "vibe coding": you describe the app you want, and Copilot generates, checks, refines, and validates it inside the rules of this workspace.

## What is already configured

| File | Purpose |
| --- | --- |
| `.github/copilot-instructions.md` | The workspace rules for Copilot. It tells Copilot to use MewUI, stay compatible with .NET 10 file-based apps, prefer cross-platform startup, inspect NuGet APIs before using them, and validate changes carefully. |
| `.vscode/mcp.json` | MCP configuration for VS Code. |
| `.copilot/mcp-config.json` | MCP configuration for GitHub Copilot CLI. |
| `artifacts/` | Default output folder for published file-based apps. |

The configured MCP servers are:

- `HandMirrorMcp` for inspecting real NuGet packages and assemblies
- `MicrosoftLearn` for official .NET and C# documentation
- `Context7` for current library documentation and examples

That combination is what makes this repo useful for prompt-driven MewUI development: Copilot is guided by instructions and can verify APIs instead of hallucinating them.

## What you should install first

Install the following software before you start:

| Required | Software | Why you need it |
| --- | --- | --- |
| Yes | [Git](https://git-scm.com/downloads) | To clone the repository. |
| Yes | [Visual Studio Code](https://code.visualstudio.com/) | The easiest editor for this workflow. |
| Yes | [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) | The AI coding assistant used by this template. |
| Yes | A GitHub account with an active Copilot plan | Required to use Copilot in VS Code or the CLI. |
| Yes | [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) | Required for file-based apps, `dotnet`, and `dnx`. |
| Yes | [Node.js LTS](https://nodejs.org/) | Required because the `Context7` MCP server is launched with `npx`. |
| Optional | [GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli) | Use this if you also want a terminal-first Copilot workflow. |
| Optional, but recommended on Windows | [PowerShell 7+](https://learn.microsoft.com/powershell/) | Recommended for GitHub Copilot CLI on Windows. |

If you want the terminal workflow, install GitHub Copilot CLI with one of these methods:

```bash
# Windows
winget install GitHub.Copilot

# macOS or Linux
brew install copilot-cli

# Cross-platform alternative
npm install -g @github/copilot
```

After installation, verify your environment:

```bash
git --version
dotnet --version
dnx --help
node --version
npx --version
copilot --version
```

If `dnx` is missing, update to a current .NET 10 SDK.

## What this repository is for

This repository is **not** a finished MewUI sample app.

It is a **Copilot-ready workspace** that helps you generate your own MewUI app from natural-language prompts. Instead of starting from a hand-written template, you start from an empty or nearly empty workspace and let Copilot create the app that matches your idea.

That is the point of the setup:

1. you describe the product,
2. Copilot reads the workspace instructions,
3. Copilot uses MCP tools to verify MewUI APIs and .NET guidance,
4. Copilot creates or edits `app.cs`,
5. Copilot validates the result with `dotnet build` and `dotnet run`.

## Hands-on lab: build a MewUI app by prompting Copilot

### Step 1. Clone the repository and open it

Clone this repository, then open the folder in VS Code:

```bash
git clone <repo-url>
cd <repo-folder>
code .
```

When VS Code opens:

- sign in to GitHub,
- enable GitHub Copilot,
- trust the workspace if asked,
- allow workspace MCP servers if VS Code prompts you.

### Step 2. Let Copilot load the workspace rules

Open Copilot Chat or start an agent session in this folder.

Before asking it to write code, ask a short calibration prompt such as:

```text
Read the workspace instructions in this repository and summarize how you should build MewUI apps here.
```

This is a quick check that Copilot has picked up:

- the file-based app model,
- the MewUI version,
- the cross-platform startup preference,
- the requirement to inspect APIs before using them.

### Step 3. Ask for the first version of your app

Now start with a product prompt, not code.

For example:

```text
Create a new `app.cs` file-based desktop app with Aprillz.MewUI 0.15.0.
Make it a clean cross-platform starter app for a personal dashboard.
Stay in a single file unless multiple files are truly necessary.
Validate the result with `dotnet build app.cs` and `dotnet run app.cs`.
```

This is the core vibe-coding move in this repository: you describe the app at the product level, and Copilot fills in the implementation details using the workspace rules.

### Step 4. Iterate with follow-up prompts

Once Copilot creates the first version, keep iterating in natural language.

Good follow-up prompts look like this:

```text
Turn the app into a simple note-taking desktop app with a sidebar and editor area.
Keep the UX minimal and keyboard-friendly.
```

```text
Refine the layout and spacing so the window feels more polished.
Keep it cross-platform and preserve the file-based app model.
```

```text
Add save and open behavior, and re-check any MewUI APIs with HandMirrorMcp before editing.
```

```text
Review the current code, fix build issues, and keep the implementation aligned with the workspace instructions.
```

The important idea is to describe behavior, UX, and constraints, instead of trying to dictate exact MewUI APIs yourself. This repository is configured so Copilot can inspect those APIs for you.

### Step 5. Ask Copilot to validate after each milestone

After every meaningful change, ask Copilot to validate the app.

Use prompts like:

```text
Build the app and fix any errors.
Then run it once as a startup smoke test.
```

or:

```text
Validate this as a .NET 10 file-based app and keep the build and run steps sequential.
```

This matters because the workspace instructions specifically tell Copilot to:

- use `dotnet build <file>.cs` before `dotnet run <file>.cs`,
- avoid parallel validation for the same file-based app,
- keep the single-file model unless there is a real reason to split files.

### Step 6. Ask Copilot to publish when you are happy

When the prototype looks good, ask Copilot to publish it.

Example prompt:

```text
Publish this file-based app for Windows in Release with NativeAOT and use the default output location.
```

For file-based apps, the default publish output is typically placed under `artifacts/`, which is why this repository already ignores that folder.

## Optional: use GitHub Copilot CLI instead of the editor

If you prefer a terminal-first workflow, this repository also includes MCP config for GitHub Copilot CLI.

Start the CLI in this folder:

```bash
copilot
```

On first use:

```text
/login
```

Useful commands in this workflow:

```text
/mcp show
/model
/plan
/diff
/help
```

A good first CLI prompt is:

```text
Read the workspace instructions in this repository, create `app.cs` for a MewUI desktop app, and validate it with build and run steps.
```

If you want Copilot to think in stages before editing, use `/plan` first.

## Prompt recipes that work well in this repo

You do not need to write perfect prompts. But the prompts below usually work better than vague requests.

### Recipe 1. Bootstrap a new app

```text
Create a .NET 10 file-based MewUI desktop app in `app.cs`.
Use cross-platform startup and keep the implementation simple.
Validate with build and run commands.
```

### Recipe 2. Add a feature

```text
Extend the current app with [feature].
Preserve the existing structure, re-check MewUI APIs before using them, and keep the UX coherent.
```

### Recipe 3. Refine the experience

```text
Polish the layout, spacing, naming, and interaction flow.
Do not rewrite the app unnecessarily.
```

### Recipe 4. Fix mistakes

```text
Review the current implementation for MewUI API mismatches or file-based app issues.
Fix the problems and re-validate the result.
```

## Recommended prompting style

In this repository, the best results usually come from prompts that include four things:

1. the kind of app you want,
2. the user experience you want,
3. the constraints you care about,
4. the validation you expect Copilot to perform.

A strong prompt usually sounds like this:

```text
Build a cross-platform MewUI desktop app for [purpose].
Keep it as a single `app.cs` file unless there is a strong reason not to.
Use .NET 10 file-based app conventions.
After editing, build and run it to verify startup.
```

## Troubleshooting

### MCP servers do not start

Check these first:

- `dotnet --version`
- `dnx --help`
- `node --version`
- `npx --version`

Then restart VS Code or the Copilot CLI session and reload MCP.

### Copilot creates a `.csproj` even though you wanted a single-file app

Say this explicitly:

```text
Stay with the file-based app model in a single `app.cs` file unless multiple files are truly necessary.
```

### Copilot seems to guess MewUI APIs

Prompt it to verify first:

```text
Re-check the exact MewUI APIs with HandMirrorMcp before editing the code.
```

### Build or run steps are flaky

Remind Copilot that file-based app validation should be sequential:

```text
Run `dotnet build app.cs` first, then `dotnet run app.cs`. Do not run them in parallel.
```

### Copilot CLI is not available

Install it, then sign in:

```bash
copilot
```

```text
/login
```

## Why this setup works

Most AI coding sessions fail because the assistant is missing one of three things:

- project rules,
- reliable documentation,
- a way to inspect the real APIs being used.

This repository provides all three.

That means you can stay focused on product intent and iteration speed:

- describe the app,
- let Copilot generate it,
- ask for refinements,
- have Copilot validate the result,
- repeat until the prototype feels right.

If your goal is to build MewUI desktop apps quickly with GitHub Copilot, this repository gives you a clean starting point for exactly that workflow.
