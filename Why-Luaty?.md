Luaty is born out of love of Moonscript's indent based syntax. 
However, Moonscript's brevity also comes with some quirks which can only be [documented](https://moonscript.org/reference/#the-language/function-literals/considerations) but [not](https://github.com/leafo/moonscript/issues/354) [solved](https://github.com/leafo/moonscript/issues/186). 
With that in mind, Luaty is deliberately skim on features, to minimize accidental ambiguity in the language and maximize code similarity to Lua. Unlike Moonscript that stacks many powerful language constructs, Luaty values Lua's simplicity and functional roots.

Having a separate compilation phase for allows us to catch some mistakes that saves us debugging time. Luaty has a builtin linter not dissimilar to Moonscript [linter](http://moonscript.org/reference/command_line.html#command-line-tools/moonc/linter), but more comprehensive. The aim is that if it compiles in Luaty, it should run in Lua. 

