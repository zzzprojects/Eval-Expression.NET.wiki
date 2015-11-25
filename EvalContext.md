**Keeps the context under which the code or expression is compiled.**

Under some circumstances, you may want to create a custom **EvalContext** to change default behavior:
- Disable the cache
- Make member case insensitive
- Register a custom type, constant or variable

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
context.RegisterExtensionMethod(typeof(Z.ExtensionMethods));

bool result = Eval.Execute<bool>("X.In(1, 2, 3)", new { X = 1 });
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