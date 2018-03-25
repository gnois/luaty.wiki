Luaty is born out of love of Moonscript's indent based syntax. 
However, Moonscript's brevity also brings some quirks which can only be [documented](https://moonscript.org/reference/#the-language/function-literals/considerations) but not [solved](https://github.com/leafo/moonscript/issues/186). 
With that in mind, Luaty is deliberately skim on features. In fact, a Lua editor with syntax highlighting could work with Luaty file, by simply adding 'var' and 'enum' as keywords.

Being a transpiler allows Luaty to catch some coding mistakes during transpiling. Luaty has a builtin checker like [Moonscript linter](http://moonscript.org/reference/command_line.html#command-line-tools/moonc/linter), but more comprehensive. The aim is that if it compiles in Luaty, it should be runnable in Lua. 

