**Compile or Execute code or expression from a string value.**

## "string".Compile
**Compile the code or expression from a string value and return a delegate.**

- _"string".Compile&lt;TDelegate&gt;()_
- _"string".Compile&lt;TDelegate&gt;(IEnumerable&lt;string&gt; parameterNames)_
- _"string".Compile&lt;TDelegate&gt;(params string[] parameterNames)_
- _"string".Compile(): **Func&lt;object&gt;**_
- _"string".Compile(Type type1): **Func&lt;object, object&gt;**_
- _"string".Compile(Type type1, ... , Type type9): **Func&lt;object, ... , object, object&gt;**_
- _"string".Compile(IEnumerable&lt;Type&gt;): **Func&lt;IEnumerable, object&gt;**_
- _"string".Compile(params Type[]): **Func&lt;IEnumerable, object&gt;**_
- _"string".Compile(IDictionary&lt;string, Type&gt;): **Func&lt;IDictionary, object&gt;**_
```csharp
string code = "Price * Quantity";
var compiled = code.Compile<Func<OrderItem, double>>(code);

double totals = 0;
foreach(var item in list)
{
    totals += compiled(item);
}
```
> See **[Eval.Compile][eval_compile]** for more examples.

## "string".Execute
**Evaluate and execute the code or expression from a string value.**

- _"string".Execute&lt;TResult&gt;()_
- _"string".Execute&lt;TResult&gt;(object parameters)_
- _"string".Execute&lt;TResult&gt;(params object[] parameters)_
- _"string".Execute()_
- _"string".Execute(object parameters)_
- _"string".Execute(params object[] parameters)_

```csharp
string code = "Price * Quantity";
var price = code.Execute<double>(code, orderItem);
```

> See **[Eval.Execute][eval_execute]** for more examples.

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