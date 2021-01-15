# Getting Started

**Note that this extension currently only works on Unix systems!**

## First Steps

- Make sure you have [Infer](https://fbinfer.com/docs/getting-started), Git, and Node.js + NPM installed.
- Clone the repository to your local workspace: `git clone https://github.com/Aronymous7/vscode-infer-performance.git` (HTTPS) or `git clone git@github.com:Aronymous7/vscode-infer-performance.git` (SSH)
- Open the folder in VSCode and run `npm install`.

## Basic Development Workflow

You can manually test the extension any time while working on it by executing the VSCode command `Debug: Start Debugging` (default keybinding is `F5`), which launches a new VSCode instance with the extension enabled. There you can open any Java file or project and use the extension.

The debug console (`Ctrl+Shift+Y`) in your original VSCode window will show the output of your extension, i.e. from `console.log` etc. This way you can debug any piece of code of the extension.

Useful resources:

- [Your First Extension](https://code.visualstudio.com/api/get-started/your-first-extension)
- [Debugging Extensions](https://code.visualstudio.com/docs/editor/debugging)
- [Debugging in VSCode](https://vscode-docs.readthedocs.io/en/stable/extensions/debugging-extensions/)

## Using the Extension

### Basics

First, the extension needs to be enabled by opening the VSCode command palette (default `Ctrl+Shift+P`) and executing one of the commands for enabling the extension. All commands that belong to this extension are prepended with 'Infer: ...', so they can easily be found. There are two different modes in which the extension can be enabled and used:

- **Single-file mode:** This enables the capabilities of the extension only for the document that is currently open and active in VSCode. Simple `javac` is used for the compilation step of executing Infer, and therefore might not work on files with more complex dependencies, but it allows for fast (re-)execution when only working on a single file.
- **Project mode:** This enables the extension for an entire project by using a build tool for compilation, such as Maven or Gradle. Compilation and therefore (re-)execution of Infer will be slower, especially for larger projects, but all files that are part of the project will be annotated when opened. For this mode, a custom build command has to be entered by the user that will be used for compilation, and is saved in the VSCode settings.

When running one of the enable-commands, there are three options for how to retrieve the performance data by Infer:

- Load the most recent performance data that has been used for this file/project, in case it has already been loaded previously.
- Read it from the 'infer-out' folder in the project root.
- Execute Infer to receive fresh performance data.

Now the extension is enabled, and your code will be annotated with Infer's cost data. At any point while using the extension, it is possible to load new performance data from the 'infer-out' folder in the project root, or re-execute Infer directly via the extension to receive completely fresh data (see [[Usage of Infer|Usage of Infer]] for more details).

### Additional Functionalities

There is an option in the VSCode settings for automatic re-execution whenever a [[significant code change|Checking for Significant Code Changes]] has been detected. This can be useful for single-file execution or very small projects, but should not be used if compilation takes a considerable amount of time, since compilation is part of Infer's analysis process.

A custom whitelist can be given in the VSCode settings that includes names of methods that should not be detected as [[significant code changes|Checking for Significant Code Changes]] when called. By default, this list includes `print` and `println`.

When wanting to re-execute Infer on a single file within a project (see [[Usage of Infer|Usage of Infer]]), the path to the already compiled project files has to be given by the user, since the file will probably have dependencies within the project. In the case of Maven for example, this could be something like 'target/classes'.
