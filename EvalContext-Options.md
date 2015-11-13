## CacheKeyPrefix
**Gets or sets the cache key prefix used to cache delegates (compiled lambda expression).**

> We recommend to always use a different cache key prefix if you use different options.

```csharp
var context = new EvalContext();
context.CacheKey = Guid.NewGuid().ToString();
```
## UseCache
**Gets or sets if the cache should be used.**

> You should not cache unique code or expression. Remember a Concurrent Dictionary is used to keep all cached delegate, so you will save memory space.

```csharp
var context = new EvalContext();
context.UseCache = false;
```
## UseCaretForExponent
**Gets or sets if the caret '^' should be used for exponent**

> A new operator is also created to use bitwise exclusive-OR operator '^|'

```csharp
var context = new EvalContext() { UseCache = false };

var exclusiveOrValue = context.Eval("2^3"); // return 1;

context.UseCaretForExponent = true;
var exponentValue = = context.Eval("2^3"); // return 8;

var newExlusiveOrValue = = context.Eval("2^|3"); // return 1;
```

## Clone
**Makes a shallow copy of current EvalContext.**

> Cloning the object can be useful to copy all options including type already registered.

```csharp
var context = EvalManager.DefaultContext.Clone();
```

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