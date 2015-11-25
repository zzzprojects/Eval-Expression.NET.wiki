**Compile or Execute code or expression.**

## Compile
**Compile the code or expression and return a delegate.**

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
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
// ... context options ...

string code = "Price * Quantity";
var compiled = context.Compile<Func<OrderItem, decimal>>(code);

decimal totals = 0;
foreach(var item in list)
{
    totals += compiled(item);
}
```

> See **[Eval.Compile][eval_compile]** for more examples.

## Execute
**Evaluate and execute the code or expression.**
- _Execute&lt;TResult&gt;(string code)_
- _Execute&lt;TResult&gt;(string code, object parameters)_
- _Execute&lt;TResult&gt;(string code, params object[] parameters)_
- _Execute(string code)_
- _Execute(string code, object parameters)_
- _Execute(string code, params object[] parameters)_
```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
// ... context options ...

string code = "Price * Quantity";
var price = context.Execute<decimal>(code, orderItem);
```

> See **[Eval.Execute][eval_execute]** for more examples.

[getting_started]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Getting-Started
[eval_compile]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Eval-Compile
[eval_execute]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Eval-Execute
[extension_methods]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Extension-Methods
[evalmanager]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalManager
[evalcontext]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext
[evalcontext_compile_execute]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Compile-&-Execute
[evalcontext_register_unregister]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Register-&-Unregister
[evalcontext_options]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Options
[pro_license]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/PRO-License
[website]: http://eval-expression.net/
