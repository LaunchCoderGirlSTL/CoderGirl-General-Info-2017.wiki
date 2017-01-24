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

##Week 9: 03/22/2017 – Defining and Calling Methods
####Creating and Calling Simple Overloaded Helper Methods
Now, we begin wading into the topic of methods by creating a helper method to break out code we may need to use in multiple places within our code. We create and call our methods to retrieve a value, create and use input parameters, learn about string formatting, and create overloaded versions of our method.
•	A method is a block of code that is given a name so that you can call that name from somewhere else
•	Reasons for using methods
o	Code reuse (no copy and paste)
o	One place for updates
•	We have already been using a method Console.WriteLine 
•	Specify a return data type (void for none)

```csharp
static void Main(string[] args)
{
	string myValue = myNewMethod();
	Console.WriteLine(myValue);

	myValue = myNewMethod(“Samuel”);
	Console.WriteLine(myValue);

	Console.ReadLine();
}
private static string myNewMethod()  note camel case naming convention
{
	// do work here
	return “the text returned”;
}
private static string myNewMethod(string name)  note same name
{
	// do work here
	return String.Format(“the name is {0}”, name);
}
```