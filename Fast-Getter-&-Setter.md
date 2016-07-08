## Introduction
### Problem
You need to get or set a value from your entity without using a slow technique like reflection.

### Solution
The Eval-Expression.NET can easily create optimized getter and setter.

### Example
```csharp
// using Z.Expressions; // Don't forget to include this.

// public class Customer
// {
//     public string Name { get; set; }
// }

var customer = new Customer();

// Getter
var getter = Eval.Compile<Func<Customer, string>>("c.Name;", "c");
            
// Setter
var setter = Eval.Compile<Action<Customer, string>>("c.Name = value;", "c", "value");

// Get Value
var currentValue = getter(customer);

// Set Value           
setter(customer, "ZZZ Projects");
```

### Discussion
Using compiling expression is, of course, slower than using native API but it's however around 2000% faster than reflection.

A lot of benchmarks with different number can be found comparing different technique to get and set value.
- [Reflection vs. compiled expressions vs. delegates - Performance comparision](http://www.palmmedia.de/Blog/2012/2/4/reflection-vs-compiled-expressions-vs-delegates-performance-comparision)
- [Expression Tree vs reflection](http://www.codewrecks.com/blog/index.php/2008/10/04/expression-tree-vs-reflection/)
- [Performance or readability with Expression Trees in C#](https://cockneycoder.wordpress.com/2011/11/19/performance-or-readability-with-expression-trees-in-c/)
