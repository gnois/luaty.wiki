
1. Why is `:` not supported? Explicitly specifying `@` or `self` is ugly.
2. Why is `function f(x)` statement not supported?

Both `:` and function statement are [syntactic sugar](https://www.lua.org/manual/5.1/manual.html#2.5.9) in Lua.
Consider:

```
-- Declaration
local t = {
  num = 10
  , e = function(self, n)              -- neither function statement nor `:` can be used
    return self.num - n
}

-- function t:['long-name'](...) end   -- not valid

-- Invocation
t['long-name'](t, n)                   -- cannot use `:`, t need to be specified explicitly
```

They are not applicable in all situation. But in Luaty, using `@` for invocation *just works*.
```
t['long-name'](@, n)
```
In the Lua output, `t` will be evaluated only once, as specified by [the manual](https://www.lua.org/manual/5.1/manual.html#2.5.8).
