**Evaluate and execute the code or expression.**

Use **Execute** over **Compile** if you need to evaluate the code or expression only once.

```csharp
// using Z.Expressions; // Don't forget to include this.
string code = "Price * Quantity";
var price = Eval.Execute<decimal>(code, orderItem);
```

> **First Parameter Logic**
- If the first parameter is a Class, member can be used directly.
- If the first parameter is a Dictionary, key can be used directly.


## Eval.Execute&lt;TResult&gt;
**Evaluate the code or expression and return a TResult.**
- _Eval.Execute&lt;TResult&gt;(string code)_
- _Eval.Execute&lt;TResult&gt;(string code, object parameters)_
- _Eval.Execute&lt;TResult&gt;(string code, params object[] parameters)_

```csharp
// Anonymous Type
int result = Eval.Execute<int>("X + Y", new { X = 1, Y = 2} );

// Class Member
dynamic expandoObject = new ExpandoObject();
expandoObject.X = 1;
expandoObject.Y = 2;
int result = Eval.Execute<int>("X + Y", expandoObject);

// Dictionary Key
var values = new Dictionary<string, object>() {{"X", 1}, {"Y", 2}};
int result = Eval.Execute<int>("X + Y", values);

// Argument Position
int result = Eval.Execute<int>("{0} + {1}", 1, 2);
```

## Eval.Execute
**Evaluate the code or expression and return an object.**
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
var values = new Dictionary<string, object>() {{"X", 1}, {"Y", 2}};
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