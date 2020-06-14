# Roadmap for Periscope and related projects

## Periscope

* simple visualizer for System.Random
* Rework functionality into base classes, because we're now using Periscope and Periscope.Debuggee as embedded source code instead of a separate DLL.

Additional wiki pages:

* How-to implement a new visualizer - see demo visualizer for results
* Reference
* Description of project structure
* Describe the lifecycle -- get assembly name, read assembly-specific config, create window, pass config into window, get back response, build datacontext from response; repeat

## ExpressionTreeVisualizer

* update wiki screenshots
* standalone app, using test objects library

## ANTLR visualizer

* reconstruct visualizer to use Periscope
* publish UI components to NuGet
* update screenshots
* split UI components from visualizer, for standalone app
* update ANTLR tools documentation

## Type hierarchy visualizer

## DateTime visualizer ([#9](https://github.com/zspitz/Periscope/issues/9))

## Roslyn SyntaxNode visualizer ([roslyn#1680](https://github.com/dotnet/roslyn/issues/1680))

<details>
<summary>(Some related links)</summary>

* SyntaxViewer [EULA](https://github.com/dotnet/roslyn-sdk/blob/master/src/VisualStudio.Roslyn.SDK/EULA.rtf) and [source](https://github.com/dotnet/roslyn-sdk/tree/master/src/VisualStudio.Roslyn.SDK/SyntaxVisualizer)
* [Wiki page](https://github.com/dotnet/roslyn/wiki/Syntax-Visualizer)

</details>
