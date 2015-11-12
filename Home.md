Evaluate, Compile and Execute code and expression in .NET at runtime.

_From simple expression..._
```csharp
// Eval using Class Member
var price = Eval.Execute("ItemPrice * Quantity", orderItem)


// Eval using Anonymous Type
int result = Eval.Execute<int>("X + Y", new { X = 1, Y = 2})
```

_To complex code._
```csharp
// Support .NET Language
// Support .NET Plus Language
int result = Eval.Execute<int>(@"
	var list = new List<int>() { 1..100 };
	var filter = list.Where(x => x < 3);
	return result.Sum(x => x);");
```

###Download###
<a href="https://www.nuget.org/packages/Z.Expressions.Eval/" target="_blank" alt="download nuget"><img src="https://img.shields.io/nuget/v/Z.Expressions.Eval.svg?style=flat-square" /></a>
<a href="https://www.nuget.org/packages/Z.Expressions.Eval/" target="_blank" alt="download nuget"><img src="https://img.shields.io/nuget/dt/Z.Expressions.Eval.svg?style=flat-square" /></a>

```
PM> Install-Package Z.Expressions.Eval
```
*FREE Version - up to 50 characters

###Minimum Requirement###
- .NET Framework 4
- .NET Framework 4.5 (For Async Methods)