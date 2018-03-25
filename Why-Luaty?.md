Moonscript shows that indent based syntax works for Lua.
With that in mind, Luaty is deliberately skim on features. In fact, a Lua editor with syntax highlighting may work with Luaty file simply by adding 'var' as another keyword.

Being a transpiler allows Luaty to catch some coding mistakes during transpiling. Luaty has a builtin checker like [Moonscript linter](http://moonscript.org/reference/command_line.html#command-line-tools/moonc/linter), but more comprehensive. The aim is that if it compiles in Luaty, it should be runnable in Lua. 

