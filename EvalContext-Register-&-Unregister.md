**Register or unregister information used by the EvalContext under which the code or expression is compiled.**

> By default, all .NET common class/type/extension methods are already registered.

## Register
**Register information used by the EvalContext under which the code or expression is compiled.**
- _RegisterAlias(string alias, string name)_
- _RegisterAssembly(param Assembly[])_
- _RegisterDomainAssemblies()_
- _RegisterExtensionMethod(param Type[])_
- _RegisterExtensionMethod(param MethodInfo[])_
- _RegisterGlobalConstant(string key, object value)_
- _RegisterGlobalVariable(string key, object value)_
- _RegisterStaticMember(param Type[])_
- _RegisterStaticMember(param MemberInfo[])_
- _RegisterType(param Type[])_
```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
context.RegisterAlias("Math2", "System.Math");
context.RegisterAssembly(Assembly.GetEntryAssembly());
context.RegisterDomainAssemblies();
context.RegisterExtensionMethod(typeof(Enumerable));
context.RegisterExtensionMethod(whereMethodInfo, selectMethodInfo)
context.RegisterGlobalConstant("sessionMax", 1000);
context.RegisterGlobalVariable("sessionCount", 0);
context.RegisterStaticMember(typeof(Math), typeof(Int));
context.RegisterStaticMember(powMemberInfo, RoundMemberInfo);
context.RegisterType(typeof (bool), typeof(char);
```

> **Static Member**

> Allows to use static member name without qualifying them with their namespace or type name. Static member is a new feature in C# 6.0.

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
context.RegisterStaticMember(typeof(Math), typeof(Int));

bool result = context.Execute<double>("Pow(2, 3)"); // Math.Pow(2, 3) = 8"
int result = context.Execute<int>("MinValue"); // Int.MinValue
```

## Unregister
**Unregister information used by the EvalContext under which the code or expression is compiled.**

- _UnregisterAlias(param string[] aliases)_
- _UnregisterAll_
- _UnregisterAssembly(param Assembly[])_
- _UnregisterExtensionMethod(param Type[])_
- _UnregisterExtensionMethod(param MethodInfo[])_
- _UnregisterGlobalConstant(param string[] aliases)_
- _UnregisterGlobalVariable(param string[] aliases)_
- _UnregisterStaticMember(param Type[])_
- _UnregisterStaticMember(param MemberInfo[])_
- _UnregisterType(param Type[])_

```csharp
// using Z.Expressions; // Don't forget to include this.
var context = new EvalContext();
context.UnregisterAlias("Math2");
context.UnregisterAll();
context.UnregisterAssembly(Assembly.GetEntryAssembly());
context.UnregisterExtensionMethod(typeof(Enumerable));
context.UnregisterExtensionMethod(whereMethodInfo, selectMethodInfo)
context.UnregisterGlobalConstant("sessionMax");
context.UnregisterGlobalVariables("sessionCount");
context.UnregisterStaticMember(typeof(Math), typeof(Int));
context.UnregisterStaticMember(powMemberInfo, RoundMemberInfo);
context.UnregisterType(typeof (bool), typeof(char);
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