## Introduction
The Eval-Expression.NET library allows evaluating, compiling and executing C# code and expression at runtime.

It supports nearly everything including:
- Anonymous Type
- Extension Methods
- Generic Type
- Lambda Expression
- String Interpolation

### Example

**Execute**
```csharp
// using Z.Expressions; // Don't forget to include this.

int result = Eval.Execute<int>(@"
    var list = new List<int>() { 1, 2, 3, 4, 5 };
    var filter = list.Where(x => x < 3);
    return filter.Sum(x => x);
");
```

**Compile**
```csharp
// using Z.Expressions; // Don't forget to include this.

string code = "Price * Quantity";
var compiled = Eval.Compile<Func<OrderItem, decimal>>(code);

decimal totals = 0;
foreach(var order in orders)
{
    totals += compiled(order);
}
```

## Download
Eval-Expression.NET is a lightweight <a href="https://www.nuget.org/packages/Z.Expressions.Eval/" target="_blank">NuGet library</a>.

<a href="https://www.nuget.org/packages/Z.Expressions.Eval/" target="_blank"><img src="https://zzzprojects.github.io/images/nuget/eval-expression-net-v.svg" alt="download" /></a>
<a href="https://www.nuget.org/packages/Z.Expressions.Eval/" target="_blank"><img src="https://zzzprojects.github.io/images/nuget/eval-expression-net-d.svg" alt="" /></a>

```
PM> Install-Package Z.Expressions.Eval
```
> FREE Version is limited to 50 characters. **PRO Version** is unlocked for the current month.

##Minimum Requirement##
- .NET Framework 4.0
- .NET Framework 4.5 _(For Async Methods)_