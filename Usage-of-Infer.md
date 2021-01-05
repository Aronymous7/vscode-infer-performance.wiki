# Usage of Infer

Infer is a static analysis tool that can detect all kinds of different potential bugs and issues in one's source code. For this extension however, we only have to focus on its cost analysis capability.

## Command Line Usage

The Infer command has to be prepended to the usual compilation command, since Infer has to capture the compilation process to derive its data that it can then analyze. To analyze a single file for example one can simply run:

`infer -- javac <file1>`

By default, this does not include cost analysis. To let Infer analyze the cost, we use an additional option:

`infer --cost -- javac <file1>`

In our case, we are exclusively interested in the cost analysis, and none of the others:

`infer --cost-only -- javac <file1>`

A custom folder for the Infer output can be specified as well:

`infer --cost-only -o <output-folder> -- javac <file1>`

Infer also works with many popular build tools, for example Maven:

`infer --cost-only -- mvn compile`

The time for compilation and analysis can be sped up by running Infer only on a subset of a project:

`infer --cost-only -- mvn compile -pl <module-name>`

Many other useful options are available for the infer command:

- `--keep-going` to force infer to keep going even if an error occurs somewhere during the analysis process, so that results are at least made available for the non-erroneous parts.
- `--reactive` can be used when most of the code base has already been analyzed before and changes are made afterwards, so that only the necessary subset is re-analyzed. Can be powerful in combination with build tools that support incremental compilation.
- `--continue` can be used together with `--reactive` to influence the granularity of the re-analysis, meaning that it will also re-analyze the code that has already been analyzed in the previous execution(s) of Infer.

More detailled explanations and use cases can be found in the [Infer documentation](https://fbinfer.com/docs/infer-workflow).

## Usage in the Extension

Already existing cost output by Infer can be loaded into the extension at any time. When enabling the extension, one has the option of loading the previously used cost data in case it has already been read before, reading it from the `infer-out` folder (default output folder for Infer results), or executing Infer to receive fresh performance data.

A command is also provided for reading the `infer-out` folder and loading its cost data into the extension at any point while using the extension, in case there is new data available from an analysis that was performed outside of the extension.

When executing Infer from within the extension, different commands are used depending on the specific situation:

### Single File Execution

For just analyzing a file in single file execution mode, the extension simply uses:

`infer --cost-only -o <output-folder> -- javac <file1>`

When trying to analyze a single file within a project, the user has to specify a folder where the class files of the dependencies are located. Additionally, some common classpaths are added and an output folder for the class file resulting from the compilation is specified:

`infer --cost-only -o infer-out-vscode/file-<file-name>-raw -- javac -cp infer-out-vscode/classes:<class-files-folder>:build/libs:$CLASSPATH -d infer-out-vscode/classes <file1>`

Note that this single file execution within a project is very hit-or-miss, and might not work in many projects. It should therefore generally be avoided, although it can be useful for quickly re-analyzing a single file in a project over and over after small changes.

### Project Execution

The command used for analyzing an entire project from within Infer is the following:

`infer -o infer-out-vscode/project-raw --cost-only --keep-going --reactive --continue -- <build-command>`

This requires the user to supply a custom build command, depending on the build tool, and potentially the subset of the project that should be analyzed. The currently supported build tools are Maven and Gradle.

Additionally, all the previously mentioned options are used. Using `--continue` with every execution is obviously not very efficient, but it is necessary since parts of the code base that are relevant for this analysis might otherwise be left out without the user noticing it, resulting in potentially erroneous cost data. Especially for very large projects where analysis might take a long time, it is therefore recommended to run infer manually on the command line with the appropriate options and arguments, and load the resulting data into the extension.
