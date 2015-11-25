## BindingFlags
**Gets or sets the binding flags to resolve members.**
```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
// Make Member Case Insensitive (field, property, method) 
context.BindingFlags = BindingFlags.IgnoreCase | context.BindingFlags
```

## CacheKeyPrefix
**Gets or sets the cache key prefix.**

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
context.CacheKey = Guid.NewGuid().ToString();
```

> We recommend to always use a different cache key prefix if you use different options.

## UseCache
**Gets or sets if the cache should be used.**

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
context.UseCache = false;
```

> One time code or expression should not be stored in the cache.

## UseCaretForExponent
**Gets or sets if the caret '^' should be used as an exponent operator instead of XOR operator.**

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext() { UseCache = false };

var exclusiveOrValue = context.Eval("2^3"); // return 1;

context.UseCaretForExponent = true;
var exponentValue = = context.Eval("2^3"); // return 8;

var newExlusiveOrValue = = context.Eval("2^|3"); // return 1;
```

> A new operator '^|' is available for the bitwise exclusive-OR operator.

## Clone
**Makes a shallow copy of current EvalContext.**

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = EvalManager.DefaultContext.Clone();
```

> Cloning the object can be useful to copy all options including all types already registered.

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