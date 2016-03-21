## Predicate

```csharp
var list = new List<int>() { 1, 2, 3, 4, 5 };

var list2 = list.Where(x => "x > 2");
var list3 = list.Where(x => "x > y", new { y = 2 });
```

## Order && Select

```csharp
var list = new List<int>() { 5, 2, 4, 1, 3 };

var list2 = list.SelectDynamic(x => "new { y = x + 1 }");
var list3 = list.SelectDynamic(x => "new { y = x + 1 }", new { y = 1 });
```
```csharp
var list = new List<int>() { 5, 2, 4, 1, 3 };

var list2 = list.OrderByDynamic(x => "x + 1");
var list3 = list.OrderByDynamic(x => "x + y", new { y = 1 });
```

## Execute
```csharp
var list = new List<int>() { 1, 2, 3, 4, 5 };

var list2 = list.Execute("Where(x => x > 2)");
var list3 = list.Execute("Where(x => x > y"), new { y = 2 });
```