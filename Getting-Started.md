# Getting Started

**Note that this extension currently only works on Unix systems!**

## First Steps

- Make sure you have [Infer](https://fbinfer.com/docs/getting-started), Git, and Node.js + NPM installed.
- Clone the repository to your local workspace: `git clone https://github.com/Aronymous7/vscode-infer-performance.git` (HTTPS) or `git clone git@github.com:Aronymous7/vscode-infer-performance.git` (SSH)
- Open the folder in VSCode and run `npm install`.

## Basic Development Workflow

You can manually test the extension any time while working on it by executing the VSCode command `Debug: Start Debugging` (default keybinding is `F5`), which launches a new VSCode instance with the extension enabled. There you can open any Java file or project and use the extension as it would be used in production.

The debug console (`Ctrl+Shift+Y`) in your original VSCode window will show the output of your extension, i.e. from `console.log` etc. This way you can debug any piece of code of the extension.

Useful resources:

- [Your First Extension](https://code.visualstudio.com/api/get-started/your-first-extension)
- [Debugging Extensions](https://code.visualstudio.com/docs/editor/debugging)
- [Debugging in VSCode](https://vscode-docs.readthedocs.io/en/stable/extensions/debugging-extensions/)

---

Continue with: [[VSCode Extension Basics|VSCode Extension Basics]]
