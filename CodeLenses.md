# CodeLenses

The [CodeLens](https://code.visualstudio.com/blogs/2017/02/12/code-lens-roundup) feature that VSCode provides for extensions allows the insertion of text directly above any lines in the source code. This text is interactive, and can be programmed to perform arbitrary actions in VSCode when it is clicked.

## Basic Usage

In order to make use of CodeLenses for an extension, a provider class is necessary that implements the `CodeLensProvider` interface and implements the following two functions:

- `provideCodeLenses` - Initializes all the CodeLenses in the document that this provider class belongs to, by filling a class-internal array with all the CodeLenses that for now only include their respective positions in the document. This function is called by VSCode when the CodeLens provider is registered.
- `resolveCodeLens` - Populates a single CodeLens, that has previously been initialized, with text and an action that should be performed when clicked. This function is called automatically for the respective CodeLens when it is required, i.e. when the user scrolls to the part in the source code where the CodeLens is located, and therefore needs to be populated.

The provider can be registered using the VSCode API command `languages.registerCodeLensProvider` with two arguments: one for selecting the document this provider should belong to (`DocumentSelector`), and one for a new instance of the `CodeLensProvider` class that should be used.

## Usage in this Extension

The CodeLenses used in this extension are created, saved and disposed via the [CodeLens controller](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/codeLens/codelensController.ts). There are two different types of CodeLenses that are created for every Java method in the source code: [detail/history CodeLenses](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/codeLens/detailCodelensProvider.ts) and [overview CodeLenses](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/codeLens/overviewCodelensProvider.ts).

### Detail/History CodeLenses

These CodeLenses show the asymptotic cost of the respective function in big-O notation, as provided by Infer. In case a significant code change has been detected that might lead to a change in cost when Infer gets re-executed (see [[Checking for Significant Code Changes|Checking for Significant Code Changes]]), the CodeLens informs the developer of that. When clicked, a webview is opened showing additional information about the cost of the method and a history of previous costs (see [[Webviews|Webviews]]).

In the `provideCodeLenses` function, the source code of the currently open file is being scanned for all method declarations it contains (see [[Finding and Matching Methods|Finding and Matching Methods]]), and the CodeLenses are initialized with the positions of all found method declarations.

When an individual CodeLens is then being populated in `resolveCodeLens`, the method declarations of the file are being found again, so that the position of the method declaration that this CodeLens belongs to can be matched to the position that the method declaration currently has in the source code. This is necessary since the positions can change on the fly when the developer inserts or removes lines above that method declaration. Next, the array of Infer cost items (internal representation of the cost data from Infer) for the current file is searched for the cost data that belongs to this method declaration, by matching them by method name and parameters. Finally, the CodeLens receives the according title and action based on the cost data.

If either the matching of method declaration positions or finding of the Infer cost item fails, then this is reflected in the CodeLens in the form of having the title "No performance data available for this method.", and giving an error message when clicked.

### Overview CodeLenses

These CodeLenses simply have the title "Overview", and their only purpose is to open an overview of all methods in the currently open file and their costs in the form of a webview (see [[Webviews|Webviews]]).

The `provideCodeLens` function works the same as for the detail/history CodeLenses, and `resolveCodeLens` extracts the name and parameters of the method that the CodeLens belongs to, so that the method can be highlighted in the webview that opens when clicking the CodeLens.
