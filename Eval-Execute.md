Compile and evaluate a code or expression and return the result.

```csharp
string code = "Price * Quantity";
var price = Eval.Execute&lt;double&gt;(code, orderItem);
```

You should use **Execute** over **Compile** if you need to evaluate only once.

> The first parameter has special logic
- If the parameter is a dictionary, key name can be directly used.
- If the parameter is a class, member name can be directly used.

## Eval.Execute&lt;TResult&gt;
Evaluate the code and return a TResult value.
- _Eval.Execute&lt;TResult&gt;(string code)_
- _Eval.Execute&lt;TResult&gt;(string code, object parameters)_
- _Eval.Execute&lt;TResult&gt;(string code, params object[] parameters)_

```csharp
// Anonymous Type
int result = Eval.Execute&lt;int&gt;("X + Y", new { X = 1, Y = 2} );

// Class Member
dynamic expandoObject = new ExpandoObject();
expandoObject.X = 1;
expandoObject.Y = 2;
int result = Eval.Execute&lt;int&gt;("X + Y", expandoObject);

// Dictionary Key
var values = new Dictionary&lt;string, object&gt; {{"X", 1}, {"Y", 2}};
int result = Eval.Execute&lt;int&gt;("X + Y", values);

// Argument Position
int result = Eval.Execute&lt;int&gt;("{0} + {1}", 1, 2);
```

## Eval.Execute
Evaluate the code and return an object value.
- _Eval.Execute(string code)_
- _Eval.Execute(string code, object parameters)_
- _Eval.Execute(string code, params object[] parameters)_

```csharp
// Anonymous Type
object result = Eval.Execute("X + Y", new { X = 1, Y = 2} );

// Class Member
dynamic expandoObject = new ExpandoObject();
expandoObject.X = 1;
expandoObject.Y = 2;
object result = Eval.Execute("X + Y", expandoObject);

// Dictionary Key
var values = new Dictionary&lt;string, object&gt; {{"X", 1}, {"Y", 2}};
object result = Eval.Execute("X + Y", values);

// Argument Position
object result = Eval.Execute("{0} + {1}", 1, 2);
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