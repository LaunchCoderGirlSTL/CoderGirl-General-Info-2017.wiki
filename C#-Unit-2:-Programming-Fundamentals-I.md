## **Week 6**: 02/22/2017 – The if Decision Statement

####Branching with the if Decision Statement and the Conditional Operator

Branching allows us to add logic to our applications. This lesson introduces the ‘if Decision’ statement (in its various forms), along with the conditional operator. We also discuss how to refactor our code to make it more compact and less likely to produce errors, by eliminating duplicate code.
```csharp
     if (userValue == “yes”)
     {
	    Console.WriteLine(“you entered yes”);
     }
     else
	    Console.WriteLine(“you did not enter yes”);
```
(expression) ? “true” : “false”;

## **Week 7**: 03/01/2017 – Operators, Expressions and Statements

####Operators, Expressions, and Statements Duration
In this lesson, we discuss how to create a properly formed C# statement. We discuss how statements are made up of expressions and how expressions are made up of operators (think: verbs) and operands (think: nouns). Finally, we talk about compilation errors that occur when the syntax rules of C# are ignored.
* addition, subtraction, multiplication, division
* greater than, less than
* bitwise OR, bitwise AND
* grouping with parenthesis

```csharp
     int x = 1 / 5;
     int x = ( a + b ) * ( c + d );
     // inline conditional operator
     string answer = ( x == 2 ) ? "car" : "boat";

     if (( x > 2 ) && ( z > 3))
     {
     }

     if (( x > 2 ) || ( z > 3))
     {
     }
```
## **Week 8**: 03/08/2017 – for Iteration Statement

####For Iterations

Iterations allow our applications to loop through a block of code until a condition is satisfied. We cover several different types of iteration statements throughout this series, how to utilize "code snippets" to help remind you of the syntax for this complex statement, and debugging in action.

File/New Project – C#, Console Application

```csharp
     for (int i = 0; i < 10; i++)
     {
         Console.WriteLine(i);

         if ( i == 2 )
         {
              Console.WriteLine("That was value 2");
         }
     }
     Console.ReadLine();
```
* Watch the locals window as we step through – notice red variable values
* Write code quicker with “code snippets” for<tab><tab>

**Example**: Write an application that prints out the multiplication table for 7s (through 10). 
```csharp
    for (int i = 0; i < 10; i++)
    {
        Console.WriteLine("7 times" + i + "equals" + i * 7);
    }
```

## **Week 9**: 03/15/2017 – Understanding Arrays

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

* **Exercise**: Write an application that creates an array of strings that contains the names of the days of the weeks. Use a foreach statement to print them out.


## **Week 10**: 03/22/2017 – Defining and Calling Methods

####Creating and Calling Simple Overloaded Helper Methods

Now, we begin wading into the topic of methods by creating a helper method to break out code we may need to use in multiple places within our code. We create and call our methods to retrieve a value, create and use input parameters, learn about string formatting, and create overloaded versions of our method.
* A method is a block of code that is given a name so that you can call that name from somewhere else
* Reasons for using methods
  * Code reuse (no copy and paste)
  * One place for updates
* We have already been using a method: ```csharp Console.WriteLine```
* Specify a return data type (void for none)

```csharp
static void Main(string[] args)
{
    string myValue = myNewMethod();
    Console.WriteLine(myValue);

    myValue = myNewMethod(“Samuel”);
    Console.WriteLine(myValue);

    Console.ReadLine();
}

private static string myNewMethod()  ←note camel case naming convention
{
    // do work here
    return “the text returned”;
}

private static string myNewMethod(string name)  ←note same name
{
    // do work here
    return String.Format(“the name is {0}”, name);
}
```
## **Week 11**: 03/29/2017 – While Iteration Statement

####While Iterations and Reading Data from a Text File

Learn a new type of iteration statement (while) and how to utilize the StreamReader class to stream data from a file to the Console window. Additionally, we learn how to add new files to our project, how to set properties of our file using the Properties window, and how to add a using statement as a means of resolving a class name referenced in our code to the namespace in which it is defined. 
* Add new item to the project (text file called “sample.txt”)
* Put some text into the file

```csharp
string fileName = @"C:\Temp\MyDataFile.txt";

// Example #1
// Read a text file one line at a time
string line;

StreamReader file = null;
file = new StreamReader(fileName);

while ((line = file.ReadLine()) != null)
{
    Console.WriteLine(line);
}
```
* Resolve the errors
    * Using System.IO
    * Properties windows – Copy to Output Directory

## **Week 12**: 04/05/2017 – Working with Strings

####Working with Strings
Since oftentimes in our applications we'll want to work with string data, this lesson approaches a number of different string manipulations. We look at built-in String methods to manipulate the content inside of a literal string and at the StringBuilder class for concatenating many strings together in a memory and resource-friendly manner.
* We have already been working with strings ```csharp(Console.WriteLine())```
* Look at using special characters in strings (character escape sequences begin with “\”)
    * Double slash, slash quote, slash r
    * Beginning string with “@”
* Another look at string.Format()

```csharp
string myName = “Simon”;
string myString = string.Format(“{0} is the name with {1:D3} characters.”, myName, myName.Length);
```

**Exercise**: Write a console application to prompt the user to enter a string. Print the string they enter and the current date/time. Repeat this until they type “exit” as their response. (Hint, remember the “while” loop we learned earlier.)

* Take a look at:
    * ```string.SubString```
    * ```string.EndsWith```
    * ```string.ToUpper```
    * ```string.Replace```
* Concatenating strings together:
    * ```string myString = “One” + “ ” + “Two”;```
    * ```myString += “ ” + “Three”;```
* Need to concatenate a lot of strings or many times? Use ```StringBuilder```.
```csharp
StringBuilder myBigString = new StringBuilder();
myBigString.Append("start");
myBigString.Append(" ");
myBigString.Append("end");
```
## **Week 13**: 04/12/2017 – Working with Dates and Times

####Working with DateTime

Like strings, dates and times are represented using special types and so deserve some attention. In this lesson, we learn how to work with Date and Time data, how to create new instances of DateTime, how to add time, and how to format the data for display. We also discuss the ```TimeSpan``` class.

```csharp
DateTime myDate = DateTime.Now;
Console.WriteLine(myDate.ToString());
Console.WriteLine(myDate.ToShortDateString());
Console.WriteLine(myDate.ToShortTimeString());
Console.WriteLine(myDate.ToLongDateString());
Console.WriteLine(myDate.ToLongTimeString());
Console.WriteLine(myDate.AddDays(7).ToString());
Console.WriteLine(myDate.AddHours(-4).AddDays(1).ToString());
Console.WriteLine(myDate.Month.ToString());
DateTime myBirthday = new DateTime(1992, 12, 24);
TimeSpan myLife = DateTime.Now.Subtract(myBirthday);
Console.WriteLine(myLife.TotalDays);
```

