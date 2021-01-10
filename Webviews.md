# Webviews

These are simple HTML pages that can contain arbitrary content, and can be opened directly in VSCode. This way, [Webviews](https://code.visualstudio.com/api/extension-guides/webview) can provide additional detailled information to the developer that doesn't fit directly into the editor, without having to open a separate web page in a browser.

## Basic Usage

Creating a new webview simply requires a call to the VSCode API function `window.createWebviewPanel`, which has the following arguments:

- `viewType` - The type of webview panel (used internally, can be arbitrary string).
- `title` - The title of the webview that is displayed to the user when it is open.
- `showOptions` - This specifies in which view column the webview will show up when opened, and can also specify if the webview will take focus over the editor or not when opened.
- `options` - Optional argument with multiple potential fields, can for example be used to restrict the source for used resources to a specific path.

After creation, the `webview.html` field of the created webview can be populated with HTML markup in the form of a string.

## Usage in this Extension

We use webviews to provide more detailled and extensive information on method costs, in addition to what is shown directly in the editor. A detail/history webview opens when clicking on the CodeLens of a method that shows its cost in big-O notation, and an overview webview opens when clicking on the "Overview" CodeLens. For the creation and deletion of both, the [webview controller](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/webview/webviewController.ts) is responsible.

Both webviews open on the right column of the editor, allowing the user to look at the code (and work on it) and the webview simultaneously. Every time a webview is opened, it is made sure that the old one is disposed in case there is already an open one of the same type, so that a new one is always created with the most recent cost data. The same style sheet is used for both webviews, and the path to it is restricted for security reasons.

### Detail/History Webview

This webview is opened by clicking on the cost CodeLens, and additionally shows the exact cost of the respective method according to Infer, and a history of the previous costs of this method in case it has changed over multiple iterations of Infer's analysis. Additionally, the extension tries to figure out which changes in the code led or might lead to the changes in cost, and show them in between history entries as well as at the very top of the webview, in case changes to the code have been made that might lead to a significant change in cost when Infer gets re-executed. More on that on [[Checking for Significant Code Changes|Checking for Significant Code Changes]]. Infer also provides a trace for calculated method costs, giving an explanation on how Infer arrived at the calculated cost. This trace is also included in this webview for the most recent version of a function.

After creation of the initial webview panel, an HTML-string is constructed based on whether significant code changes have been detected, so that the respective warning together with the potential causes can be included in the webview. Then the string for the trace provided by Infer gets constructed, and the list of different versions of the method with their costs. Finally, everything is put together to create the complete HTML page.

### Overview Webview

This webview serves the simple purpose of providing an overview of all the methods in the current file and their costs (both big-O and exact). Additionally, the method on which the CodeLens has been clicked is highlighted.

The webview panel is created and the HTML-string for the list of methods with their costs is constructed, which is then included in the final HTML page.
