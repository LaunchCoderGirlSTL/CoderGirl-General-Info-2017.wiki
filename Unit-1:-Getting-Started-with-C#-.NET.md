## **Week 1**: 01/18/2017 – Installing Visual Studio & Creating Your First C# Program
Following the Online Version of This Class

We are going to follow a class published on Microsoft Virtual Academy entitled “C# Fundamentals for Absolute Beginners”: https://mva.microsoft.com/en-US/training-courses/c-fundamentals-for-absolute-beginners-16169
* Log in
* Look at dashboard
* Find this class

####Installing Visual Studio Community 2015 for Windows Desktop

If you're not sure which version of Visual Studio to install or how to go about it, this video guides you in the right direction. You may skip this lesson if you already have Visual Studio installed. 
https://www.visualstudio.com/products/visual-studio-community-vs
*Install
*Log in with Microsoft account
*Find the installed app, pin to taskbar

####Creating Your First C# Program

This lesson teaches you how to create a simple application—first using Windows Notepad and the C# Command Line Compiler, and then by using Visual Studio or Visual C# Community Edition. The video concludes with an explanation of common solutions to the many different problems you might encounter as you first begin writing and compiling code.
* Take a look at project templates
* New Console Application project:
Console.WriteLine(“Hello world”);
Console.ReadLine();
* Case sensitive
* Intellisense
* Build errors

#### Dissecting the First C# Program You Created
Follow an in-depth discussion of each completed action and written line of code. Explore the relationship between the C# code, the C# compiler, and the .NET Framework. The lesson also covers the concept of code blocks at a high level. Finally, the lesson shows you where your project files are stored and the different types of compilation.
* Curly braces define code blocks (method = named block of code)
* Simple way to keep code organized
* Talk about what the .NET Framework class library is – a library of code
* Talk about the .NET Framework CLR – the runtime that protects you and the computer
* Color coding
* Semicolon – similar to a period at the end of an English sentence
* Line breaks
* Indentation – automatic, readability
* Solution Explorer
* Projects compiled into assemblies
* Projects grouped into solutions
* Look at folder structure created (drill down into the debug folder and run the exe)

####Quick Overview of the Visual C# Community Edition IDE

See demonstrations of some common Visual Studio IDE features, various windows, debugging features, code window features, and customizations found in Visual C# Community Edition.

* Start Page
* File/Open solution
* Toolbar
* Windows
* Toolbox (show how auto-hide feature works)
* Solution Explorer
* Main code window
* Output
* View/Other Windows
* Enable line numbers (Tools, Options, Text Editor, C#, Line Numbers)
* Colors (Tools, Options, Environment, Fonts and Colors, Foreground, Background)
* Theme (Tools, Options, Environment, General, Theme)
* Debugger breakpoints (From menu, and keyboard shortcut and with mouse)
* Code roll-ups
* Unsaved code (asterisk by name, yellow stripe on left and in scrollbar)

####Other Project Types
Visual Studio presents templates you can use to create projects. We will create a couple of other project types.
* Windows Forms Application
* ASP.NET Web Application


## **Week 2**: 01/25/2017 – Declaring Variables and Assigning Values Duration
####Declaring Variables and Assigning Values Duration
Here, we start adding C# syntax to your vocabulary by talking about fundamental building blocks: data types and variables. We also discuss basic topics, such as naming conventions and data type conversions. 
Algebra 5 + 7 = x
	x = 7;
	y = x + 3;
	Console.WriteLine(y);
* **Variables** are named buckets where you can place stuff
int x;

* .NET Framework data types
* Commenting out code

**Exercise**: Write an application that accept two numbers as input and prints out the result of the two numbers multiplied by each other

####Branching with the if Decision Statement and the Conditional Operator

Branching allows us to add logic to our applications. This lesson introduces the ‘if Decision’ statement (in its various forms), along with the conditional operator. We also discuss how to refactor our code to make it more compact and less likely to produce errors, by eliminating duplicate code.
If (userValue == “yes”)
{
	Console.WriteLine(“you entered yes”);
}
else
	Console.WriteLine(“you did not enter yes”);
(expression) ? “true” : “false”;

####Operators, Expressions, and Statements Duration
In this lesson, we discuss how to create a properly formed C# statement. We discuss how statements are made up of expressions and how expressions are made up of operators (think: verbs) and operands (think: nouns). Finally, we talk about compilation errors that occur when the syntax rules of C# are ignored.
* addition, subtraction, multiplication, division
* greater than, less than
* bitwise OR, bitwise AND

## **Week 3**: 02/01/2017 – Understanding Your First C# Program
## **Week 4**: 02/08/2017 – Working with Code Files, Projects and Solutions
