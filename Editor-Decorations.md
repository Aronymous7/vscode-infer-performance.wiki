# Editor Decorations

VSCode offers the ability to add styling to existing text in the currently open editor, or even add new text that is simply decorative and cannot be edited like normal text in the editor. The [VSCode API](https://code.visualstudio.com/api/references/vscode-api) contains all the necessary endpoints to use these editor decorations, and there is a [code sample](https://github.com/microsoft/vscode-extension-samples/tree/master/decorator-sample) available illustrating a potential use case.

## Basic Usage

To use editor decorations, the API function `window.activeTextEditor.setDecorations` has to be called with the following arguments:

- `decorationType` - A decoration can be created by calling `window.createTextEditorDecorationType`, which takes [DecorationRenderOptions](https://code.visualstudio.com/api/references/vscode-api#DecorationRenderOptions) as an argument that represent CSS-style properties (these are specific to VSCode, and don't correlate 1:1 with CSS properties). For example, the background color of some text can be changed with the property `backgroundColor`, etc.
- `rangesOrOptions` (we're going to focus on the `ranges` part) - Here you select the part of the text that the styling is for, by passing an array of [ranges](https://code.visualstudio.com/api/references/vscode-api#Range) (VSCode-specific object).

## Usage in this Extension

The extension uses editor decorations in two ways, with both being handled in the [editor decorator controller](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/editorDecoratorController.ts): coloring of method names based on cost complexity, and insertion of decorative text showing a significant change in cost from one execution of Infer to another. For both, we first detect all method declarations in the source code of the currently open file, and then perform different operations for both while iterating through the method declarations and finding the Infer cost item that belongs to each one.

### Cost Complexity Decoration

Method names of method declarations in the source code receive background colors based on their cost complexity, or degree as Infer calls it. Three different colors are used for that matter: green for methods with constant cost, yellow for linear, and red for quadratic or above. This can give the developer an immediate visual cue of what methods might be problematic in terms of cost, and which ones should be fine.

Given that the three different decoration types for method names have already been created in `initializeNameDecorationTypes`, we also create another two dimensional array of the same length in the first dimension for saving the positions of the methods with the respective cost complexity. For each method declaration, we get the position/range of its name and also its full cost that shows as a little pop up text when hovering over the method name. Each one of these objects then gets pushed into the two dimensional array at the appropriate position, depending on the method's cost degree. Finally, the editor decorations are created for all the saved method names, using their respective decoration type.

### Cost Change Decoration

Whenever Infer gets re-executed, and the big-O cost of a method has changed (e.g. O(1) -> O(n), or vice versa), decorative text is inserted after the parameters of the method to show that change in big-O cost. If the cost complexity/degree of the method increased (e.g. constant -> linear), then the text is colored red, otherwise green.

For each method declaration and corresponding Infer cost item, we call the function `significantCostChangeDecorationType` to create the required decoration type, in case the big-O cost has changed. We also retrieve the previous cost change decoration type for this method if it exists. If a new decoration type has been created, the potential old one is disposed and the new one is used together with the position/range of the method declaration to create the editor decoration. If an old one is available and no new one has been created, the old one is re-used.

It is necessary to create a separate decoration type for each method, since it contains the text to be inserted and its color. Editor decorators in VSCode are usually meant to be used for constructs in the source code that can potentially appear at multiple positions, for which same decoration type is then used. Since every method can have a unique cost however, we have to use editor decorators in this slightly awkward way.
