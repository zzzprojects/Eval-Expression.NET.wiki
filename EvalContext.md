Under some circumstances, you may want to create a custom **EvalContext** to change default behavior:
- Disabled the cache
- Making member case insensitive
- Registering a custom type, constant or variable

You can also inherit from **EvalContext** class to set default value.

You can learn more about customization:
- [Register & Unregister][evalcontext_register_unregister]
- [Options][evalcontext_options]

> If you create a new EvalContext, we recommend to store the instance in a static variable (for re-use) and change the CacheKeyPrefix.

## Compile
See [Eval.Compile][eval_compile] for more examples.

- _Compile&lt;TDelegate&gt;(string code)_
- _Compile&lt;TDelegate&gt;(string code, IEnumerable&lt;string&gt; parameterNames)_
- _Compile&lt;TDelegate&gt;(string code, params string[] parameterNames)_
- _Compile(string): **Func&lt;object&gt;**_
- _Compile(string, Type type1): **Func&lt;object, object&gt;**_
- _Compile(string, Type type1, ... , Type type9): **Func&lt;object, ... , object, object&gt;**_
- _Compile(string, IEnumerable&lt;Type&gt;): **Func&lt;IEnumerable, object&gt;**_
- _Compile(string, params Type[]): **Func&lt;IEnumerable, object&gt;**_
- _Compile(string, IDictionary&lt;string, Type&gt;): **Func&lt;IDictionary, object&gt;**_
```csharp
var context = new EvalContext();
// ... context options ...

string code = "Price * Quantity";
var compiled = context.Compile<Func<OrderItem, double>>(code);

double totals = 0;
foreach(var item in list)
{
    totals += compiled(item);
}
```
## Execute
See [Eval.Execute][eval_execute] for more examples.
- _Execute&lt;TResult&gt;(string code)_
- _Execute&lt;TResult&gt;(string code, object parameters)_
- _Execute&lt;TResult&gt;(string code, params object[] parameters)_
- _Execute(string code)_
- _Execute(string code, object parameters)_
- _Execute(string code, params object[] parameters)_
```csharp
var context = new EvalContext();
// ... context options ...

string code = "Price * Quantity";
var price = context.Execute<double>(code, orderItem);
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