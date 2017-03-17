## **Week 1**: 01/18/2017 – Installing Visual Studio
#### Following the Online Version of This Class

We are going to follow a class published on Microsoft Virtual Academy entitled “C# Fundamentals for Absolute Beginners”: https://mva.microsoft.com/en-US/training-courses/c-fundamentals-for-absolute-beginners-16169

* Log in
* Look at dashboard
* Find this class

#### Installing Visual Studio Community 2015 for Windows Desktop

If you're not sure which version of Visual Studio to install or how to go about it, this video guides you in the right direction. You may skip this lesson if you already have Visual Studio installed. 
https://www.visualstudio.com/products/visual-studio-community-vs

* Install
* Log in with Microsoft account
* Find the installed app, pin to taskbar


## **Week 2**: 01/25/2017 – Creating Your First C# Program

#### Quick Overview of the Visual Studio Community IDE

See demonstrations of some common Visual Studio IDE features, various windows, debugging features, code window features, and customizations found in Visual Studio Community Edition.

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

#### Creating a Console Application

This lesson teaches you how to create a simple console application.

* Take a look at project templates
* New Console Application project:
    
```csharp
{
   Console.WriteLine(“Hello world”);
   Console.ReadLine();
}
```
* Case sensitive
* Intellisense
* Build errors

## **Week 3**: 02/01/2017 – Understanding Your First C# Program

#### Understanding Your First C# Program
Follow an in-depth discussion of each completed action and written line of code. Explore the relationship between the C# code, the C# compiler, and the .NET Framework. The lesson also covers the concept of code blocks at a high level. 
* Curly braces define code blocks (method = named block of code)
* Simple way to keep code organized
* Talk about what the .NET Framework class library is – a library of code
* Talk about the .NET Framework CLR – the runtime that protects you and the computer
* Color coding
* Semicolon – similar to a period at the end of an English sentence
* Line breaks
* Indentation – automatic, readability


## **Week 4**: 02/08/2017 – Working with Code Files, Projects and Solutions

This lesson shows you where your project files are stored and the different types of project templates available.

#### Understanding What Code Goes Where
* Solution Explorer
* Projects compiled into assemblies
* Projects grouped into solutions
* Look at folder structure created (drill down into the debug folder and run the exe)


#### Other Project Types
Visual Studio presents templates you can use to create projects. We will create a couple of other project types.
* Windows Forms Application
* ASP.NET Web Application


## **Week 5**: 02/15/2017 – Understanding Data Types and Variables

#### Declaring Variables and Assigning Values Duration
Here, we start adding C# syntax to your vocabulary by talking about fundamental building blocks: data types and variables. We also discuss basic topics, such as naming conventions and data type conversions. 


* **Variables** are named buckets where you can place information.

```csharp
int x;
```

Now that you have information stored, you can use it like algebra 5 + 7 = x
```csharp 
    x = 7; 
    y = x + 3;
    Console.WriteLine(y);
```
* .NET Framework data types
* Commenting out code

**Exercise**: Write an application that accept two numbers as input and prints out the result of the two numbers multiplied by each other

