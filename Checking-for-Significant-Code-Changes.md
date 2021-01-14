# Checking for Significant Code Changes

Whenever the extension is active and the currently open document gets saved, a check for significant changes to the code is performed. A code change is considered significant if it could have a considerable impact on the cost of the containing method, such as added/removed/changed loops or method calls.

If such a code change has been detected, the developer is informed in the CodeLens of the method that its cost might have changed, meaning that re-running Infer's performance analysis might be a good idea if fresh cost data is desired. Alternatively, the extension provides the option of re-executing Infer automatically in this case, which should however only ever be used on single files or projects where compilation is cheap.

## Implementation

The implementation of this functionality is located in the `significantCodeChangeCheck` function in the extension's [Java code handler](https://github.com/Aronymous7/vscode-infer-performance/blob/master/src/javaCodeHandler.ts). It is noteworthy that this function has quite a lot of side effects, and doesn't just return whether a significant code change has been detected or not. Also, an explanation on what the `getGenericTypeExtensions` function does can be found on the page on [[finding and matching methods|Finding and Matching Methods]], but it is not crucial to understand the significant code change check procedure.

First, we have to compare the text that has just been saved (given as an argument) with the text from the last execution of Infer on this document (saved every time Infer is (re-)executed), for which we use the NPM package 'diff'. This splits up the text into chunks that have not been changed, and ones that have been added or removed. We iterate through these chunks and only look at the ones that have been added or removed, so that we can search them for significant code additions/removals.

Method declarations that are contained in these chunks in which we look for code changes are filtered out and replaced with an empty string, since we are only interested in the content of the method. A regular expression is then used to find all significant code changes in the current chunk, which includes loops and method calls.

Before we iterate through the matches, we try to find the declaration of the method that contains this chunk of code, by going through previous code chunks and using our method declaration regex on them. When the method declaration that is closest (above) to the chunk of code has been found, we save it in the form `<method-name>(<method-parameter-types>)`.

When we then iterate through the matches, we again look for a method declaration within the current chunk before the current match, in case the containing method is located in here. If the match is a method call, we filter for its name, and only recognize it as a significant code change if both of these conditions are true:

- The method is not contained in the whitelist for methods that should not be detected as significant code changes when calls to them are added/removed. This is a custom list that can be edited by the user in the VSCode settings, and by default simply contains the methods `print` and `println`.
- The method does not have constant cost. We keep an internal list of non-constant methods, and the detected method has to be in this list to be considered significant.

If it is significant, we add it to the array of methods (`causeMethods`) that might lead to a change in cost for the containing method (`containingAndCauseMethods`), and set the `isSignificant` flag to true.

After having gone through all code chunks and matches, we edit the `inferCosts` and `inferCostHistories` data structures that are used internally, since the potential causes for cost changes should be reflected in them in order to show them in the [[CodeLenses|CodeLenses]] and [[webviews|Webviews]]. Finally, we fire the `significantCodeChange` event which triggers the CodeLenses to be re-created, and the boolean value for whether a significant code change has been detected is returned.

### Potential Issues

Performing this check with regular expressions on plain text instead of using a semantic approach leads to this implementation being quite complicated, and means that the result will not necessarily be accurate for every edge case. Here are some potential issues/complications:

- The extra parts for finding the containing method for a given code change leads to the algorithm being quite bloated, and the approach might also fail in a very specific edge case: When two new methods are added right after one another in the code, so that they are in the same code chunk when diffing the changed code pieces, and both contain a call to the same method with the exact same arguments, then the first of the two containing methods will always be detected as the containing one for both method calls.
- Methods that come from different sources but have the same name can lead to unwanted behaviour, since only the method name and arguments matter for the significant code change check. Two possible pitfalls come to mind in that regard:
  - The whitelist of methods that should not be regarded as being significant only contains method names, which means that it is not possible to whitelist a method from one source, while still regarding a method with the same name from another source as significant.
  - Keeping a list of non-constant methods has some benefits and some downsides. On the positive, when many methods have the same name and at least one of them is non-constant, then any call to a method with that name will be regarded as significant, which is arguably better than having it the other way around (list of constant methods, where one constant method with the same name as others is enough to make all of them insignificant, which would probably lead to more undesirable outcomes). On the negative, any method not included in this list, such as calls to methods of external libraries, will never be detected as being significant.
