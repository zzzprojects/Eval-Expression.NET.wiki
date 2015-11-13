## CacheKeyPrefix
**Gets or sets the cache key prefix used to cache delegates (compiled lambda expression).**

```csharp
var context = new EvalContext();
context.CacheKey = Guid.NewGuid().ToString();
```

> We recommend to always use a different cache key prefix if you use different options.

## UseCache
**Gets or sets if the cache should be used.**

```csharp
var context = new EvalContext();
context.UseCache = false;
```

> You should not cache unique code or expression. Remember a Concurrent Dictionary is used to keep all cached delegate, so you will save memory space.

## UseCaretForExponent
**Gets or sets if the caret '^' should be used for exponent**

```csharp
var context = new EvalContext() { UseCache = false };

var exclusiveOrValue = context.Eval("2^3"); // return 1;

context.UseCaretForExponent = true;
var exponentValue = = context.Eval("2^3"); // return 8;

var newExlusiveOrValue = = context.Eval("2^|3"); // return 1;
```

> A new operator is also created to use bitwise exclusive-OR operator '^|'

## Clone
**Makes a shallow copy of current EvalContext.**

```csharp
var context = EvalManager.DefaultContext.Clone();
```

> Cloning the object can be useful to copy all options including type already registered.

[getting_started]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Home
[eval_compile]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Eval-Compile
[eval_execute]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Eval-Execute
[extension_methods]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Extension-Methods
[evalmanager]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalManager
[evalcontext]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext
[evalcontext_register_unregister]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Register-&-Unregister
[evalcontext_options]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Options
[pro_license]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/PRO-License
[website]: http://eval-expression.net/