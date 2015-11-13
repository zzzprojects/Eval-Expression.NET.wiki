**Compile the code or expression and return a Delegate (compiled lambda expression).**

```csharp
string code = "Price * Quantity";
var compiled = Eval.Compile<Func<OrderItem, double>>(code);

double totals = 0;
foreach(var item in list)
{
    totals += compiled(item);
}
```

You should use **Compile** over **Execute** if you need to evaluate a code or expression multiple times.

> The first parameter has special logic
- If the parameter is a dictionary, key name can be directly used.
- If the parameter is a class, member name can be directly used.



## Eval.Compile&lt;TDelegate&gt;
Compile the code or expression and return a delegate TDelegate of type Func or Action to execute.
- _Eval.Compile&lt;TDelegate&gt;(string code)_
- _Eval.Compile&lt;TDelegate&gt;(string code, IEnumerable&lt;string&gt; parameterNames)_
- _Eval.Compile&lt;TDelegate&gt;(string code, params string[] parameterNames)_
```csharp
// Delegate Func
var compiled = Eval.Compile<Func<int, int, int>>("{0} + {1}");
int result = compiled(1, 2);

// Delegate Action
var compiled = Eval.Compile<Action<int, int>>("{0} + {1}");
compiled(1, 2);

// Named Parameter
var compiled = Eval.Compile<Func<int, int, int>>("X + Y", "X", "Y");
int result = compiled(1, 2);
```
## Eval.Compile
Compiles the code or expression and return a delegate of type Func to execute.
- _Eval.Compile(string): **Func&lt;object&gt;**_
- _Eval.Compile(string, Type type1): **Func&lt;object, object&gt;**_
- _Eval.Compile(string, Type type1, ... , Type type9): **Func&lt;object, ... , object, object&gt;**_
- _Eval.Compile(string, IEnumerable&lt;Type&gt;): **Func&lt;IEnumerable, object&gt;**_
- _Eval.Compile(string, params Type[]): **Func&lt;IEnumerable, object&gt;**_
- _Eval.Compile(string, IDictionary&lt;string, Type&gt;): **Func&lt;IDictionary, object&gt;**_
```csharp
// Up to 9 parameter types can be used before params overload is used
var compiled = Eval.Compile("{0} + {1}", typeof(int), typeof(int));
object result = compiled(1, 2);

// Params overload
var values = new List<int>() {1, 2};
var types = values.Select(x => x.GetType()).ToArray();

var compiled = Eval.Compile("{0} + {1}", types);
var result = compiled(values);

// Dictionary
var values = new Dictionary<string, object> {{"X", 1}, {"Y", 2}};
var types = values.ToDictionary(x => x.Key, x => x.Value.GetType());

var compiled = Eval.Compile("X + Y", types);
var result = compiled(values);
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