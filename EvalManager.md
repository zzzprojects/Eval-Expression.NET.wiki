**EvalManager keeps static informations.**

## Cache
**A concurrency dictionary is used to cache all delegates (compiled lambda expression).**

```csharp
EvalManager.Cache.Clear();
```

> You can clear the cache anytime to avoid using too much memory.

## DefaultContext
**Default context is used in static methods:**
- _[Eval.Compile][eval_compile]_
- _[Eval.Execute][eval_execute]_
- _["string".Compile][extension_methods]_
- _["string".Execute][extension_methods]_

```csharp
EvalManager.DefaultContext.RegisterExtensionMethod(typeof(Z.ExtensionMethods))

// Make member case insensitive (Math.pOW = Math.Pow)
EvalManager.DefaultContext.BindingFlags =
    BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.IgnoreCase
```

> You can change at anytime the default context options to:
- Change options like member BindingFlags to case insenstive.
- Register extension methods from a third party library.

## AddLicense
You have a [PRO License][pro_license]? Great! 

This is the method you are looking for to activate your license.
```csharp
string licenseName = //... PRO license name
string licenseKey = //... PRO license key

EvalManager.AddLicense(licenseName, licenseKey);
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