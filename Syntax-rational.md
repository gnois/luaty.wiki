
1. Why is `:` not supported? Explicitly specifying `@` or `self` is ugly.

Colon syntax `:` is a [syntactic sugar](https://www.lua.org/manual/5.1/manual.html#2.5.9) in Lua. It is not applicable in all situation. Consider:

```
-- Declaration
local t = {
  num = 10
  , e = function(self, n)         -- `:` cannot be used
    return self.num - n
}

-- function t:['long-name'](...) end     -- `:` cannot be used

-- Invocation
t['long-name'](t, n)         -- `:` cannot be used, t need to be specified explicitly

```

Luaty tries to be explicit and consistent. For invocation, using `@` *just works*. 
```
t['long-name'](@, n)
```
In the Lua output, `t` will be evaluated only once, as specified by [the manual](https://www.lua.org/manual/5.1/manual.html#2.5.8).
