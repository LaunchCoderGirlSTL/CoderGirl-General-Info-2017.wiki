##Week 9: 03/15/2017 – Understanding Data Types and Variables
####Creating Arrays of Values
In this lesson, we talk about arrays, which are multi-part variables—a "bucket" containing other "buckets," if you will. We demonstrate how to declare and utilize arrays, and we demonstrate a couple of powerful built-in methods that give arrays added features. 
```csharp
int[] numbers = new int[5];
numbers[0] = 4;
Console.WriteLine(numbers[0].ToString());
```
* Use a for statement to loop through the array
numbers.Length;
* Arrays can be declared and initialized in one statement
```csharp
int[] numbers = new int[] {2, 4, 8, 16};	
foreach (int value in numbers)
```
Write an application that creates an array of strings that contains the names of the days of the weeks. Use a foreach statement to print them out.
