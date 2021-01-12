# VSCode Extension Development Basics

## Development Tools

VSCode natively offers an extensive set of tools for extension development, together with guides and samples that explain their usage:

- [VSCode API](https://code.visualstudio.com/api/references/vscode-api)
- [Guides & samples for VSCode's tools](https://code.visualstudio.com/api/extension-guides/overview)

Among many others, this extension for example uses the `window.withProgress` interface to asynchronously execute Infer in the background while showing a progress notification in the bottom right of the VSCode window.

## Important Files

VSCode extensions have a specific [extension anatomy](https://code.visualstudio.com/api/get-started/extension-anatomy) by default, with the following two important files representing its backbone.

### package.json

Every VSCode extension has to have an [extension manifest](https://code.visualstudio.com/api/references/extension-manifest) in the form of the `package.json` file. This manifest includes for example important metadata for the extension (name, author, etc.), dependencies, and all the contribution points the extension provides (commands, configuration properties, etc.).

When working on the extension and developing a new functionality that should be executable via a command (or any other type of contribution point), it is important that this command is also added to the extension manifest. Otherwise it won't be accessible when using the extension.

### extension.ts

This is the [extension entry file](https://code.visualstudio.com/api/get-started/extension-anatomy#extension-entry-file) which includes the important functions `activate` and `deactivate`. While the purpose of `deactivate` is simply to perform some clean up before the extension gets deactivated, which is not strictly necessary, the `activate` function is crucial for registering any commands, making the extension perform certain actions whenever a specific event occurs (e.g. a file gets saved), etc. This function is called as soon as one of the activation events specified in the extension manifest happens, which in the case of this extension is the execution of any of the provided commands.

The commands being registered here have to be included in the extension manifest in order to be accessible for the user. However, it is also a valid use case to register commands that are only internally called by the extension, in which case they should not be included in the extension manifest.

When registering a command, an object is returned that can be disposed to unregister/remove the command. In this extension, all the disposable commands are added to an array, and are disposed when the extension gets deactivated.
