# Finding and Matching Methods

Each item of the cost data that Infer outputs contains, among much other information, the name and parameters of the method it belongs to. Since we want to annotate the source code in the editor with Infer's cost data, we have to find the corresponding method declarations and filter out their name and parameters, which is done via regular expressions.

Additionally, we need to know their exact position in the text in order to insert the code annotations ([[CodeLenses|CodeLenses]] and [[editor decorations|Editor Decorations]]) at the correct places. VSCode provides functions for that, which operate on the text parts found by the regular expressions.

## Finding

The `findMethodDeclarations` function in the [Java code handler](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/javaCodeHandler.ts) is responsible for finding and returning all the method declarations and their positions in the document given as an argument.

Because of the way that Infer deals with generics, we first have to look for all the generic type extensions that this class defines, so that all generic types that are used in method parameters can be replaced by the type they extend. For example, if the class defines `<A extends B>`, then every time `A` is used as a type in the parameters of a method declaration, it has to be internally replaced with `B` in order to be able to match the method to the corresponding Infer cost item, because that's how Infer handles it.

After that, we use our regular expression for finding method declarations to iterate through every match individually, whereas the name of the method also gets captured on its own by the regex. Using VSCode's built in functions for getting detailled information about the position of the regex match in the document, we extract the start and end positions of both the entire declaration and the method name alone. From the method declaration, we then extract the types of the method's parameters using our own function, which again uses a regex and the previously derived generic type extensions for that end. Finally, we add this method declaration to an array of method declarations, which is then returned at the end after iterating through all regex matches.

Each item in the method declarations array is a custom object that contains:

- `name` - The name of the method.
- `parameterTypes` - The types of all the parameters this method has, already having done generic type replacements.
- `declarationRange` - The position of the method declaration in the document, using VSCode's [Range](https://code.visualstudio.com/api/references/vscode-api#Range) object.
- `nameRange` - The position of the method declaration's name in the document.

## Matching

Having derived both name and parameters of every method declaration, we simply have to iterate through all the Infer cost items belonging to the current document, and find the one with the method name and parameters of the one we want to target.

The detail/history [[CodeLenses|CodeLenses]] for example already know which method declaration to target, and simply have to look through the current Infer cost items to find the corresponding cost data. For creating the editor decorations, we iterate through the current Infer cost items and all method declarations of the current document for each one, which is necessary since every method declaration receives an editor decoration, and again match them by method name and parameters.
