## **Week 14**: 04/19/2017 – Understanding Classes

####Understanding and Creating Classes

Classes are integral to the .NET Framework, particularly the .NET Framework Class Library. Learn how classes are defined and new instances are created, how to define Properties, and how to both set values and get values for a given instance of the class.  

* Classes are a container for related methods used like a data type
* Almost everything in the .NET Framework is a class
* Classes are a key component of Object Oriented Programming (OOP)
* Create class named “Car” with four properties: Make, Model, Year, Color. (Use code snipit called “prop” to quickly create them.)
* A class is a blueprint of an object
* “Instantiate” an actual object Car ```myNewCar = new Car();```
* The object is the cookie created by the cookie cutter class.
* Access members of the object by using the name of the newly created object followed by the “dot” operator.
* We “set” and “get” properties.
* Can pass that object around. ```determineMarketValue(Car car);```
* Classes can have their own methods. Those methods can reference other properties in the class with the keyword “this”

## **Week 15**: 04/26/2017 – More About Clsses and Methods
####More About Classes and Methods
This lesson digs into more details about classes—what exactly happens when you create a new instance of a class? What is a reference to an instance of a class? How does passing the reference to a method affect a class? We also review overloaded methods, static versus instance methods, and constructors.

* Instantiating the class creates a place in memory for that object
* The object has an address that is used to reference the object through its lifetime
* ```Car myOtherCar = myCar;```
* When finished with an object, set equal to null. When an object’s reference count = zero, it is eligible for the garbage collector to dispose of it.
* When the object goes out of scope, it is set to null automatically.
* Creating new classes – default constructor method.
* Overloaded constructors.  (Changing method signature)
* Special kinds of classes are not actually instantiated into objects, but are still used. These are identified as static. (Console.WriteLine is a method on the static class Console.)
* Individual methods in a class can be identified as static.

## **Week 16**: 05/03/2017 – Understanding Scope and Accessibility Modifiers
####Understanding Scope and Utilizing Accessibility Modifiers
Explore the scope of variables within code blocks and how accessibility modifiers, such as Public, Private, and Protected, are used by the .NET Framework Class Library to expose or hide implementation of their given services to consumers of that given class. This is sometimes referred to as "encapsulation."


## **Week 17**: 05/10/2017 – Understanding Namespaces and Working with the .NET Class Library

####Working with Classes and Inheritances in the .NET Framework Class Library

This lesson continues to teach concepts about classes (specifically, in this case, inheritance) by showing you how to utilize inheritance in your own custom classes. Learn about overriding virtual functionality, abstract base classes, and sealed classes.  
```csharp
public string FormatMe()
{
	return String.Format(“{0} – {1} – {2} – {3}”, 
this.Make, this.Model, this.Color, this.Year);
}
```
* If we copy and paste the car class to a truck class. Now we have a problem, code is in two places.
```csharp 
class Truck : Car
public int TowingCapacity { get; set; }
```

* Car is the base class, Truck is the derived class.
* Sometimes methods in the base class just won’t work and you need to override the functionality in the base class.

```csharp
public override string FormatMe()
public virtual string FormatMe()
```
* What if we created a new class that both the Car and Truck classes would inherit? If we create an abstract class, it cannot be used directly to create an object – it can only be used to inherit from.

```
abstract class Vehicle
public abstract string FormatMe();
```
*The opposite of abstract is sealed. Any class marked as sealed CANNOT be inherited.


## **Week 18**: 05/17/2017 – Creating and Adding References to Assemblies
####Understanding Namespaces and Adding References to Assemblies
In this lesson, we explain how Namespaces allow us to disambiguate classes that may share the same name. And we explain how the .NET Framework Class Library is so large that including all its classes in every application you write is a waste of system resources.

## **Week 19**: 05/24/2017 – Creating and Adding References to Assemblies


####But Wait, There’s Free Stuff Too
We will take a look at Nuget and browse through code that’s already been written for you! Faster to the finish line.



## **Week 20**: 05/31/2017 – Working with Collections

####Working with Collections
Collections are a more powerful form of arrays. In this lesson, we demonstrate an "old style" collection (pointing out its limitations), along with several of the newer, strongly typed generic collections (List<T> and Dictionary<T1, T2>) utilizing the generics syntax.

```csharp
class Car
{
	public string Make { get;set; }
	public string Model { get;set; }
	public int Year { get;set; }
}
Car car1 = new Car();
car1.Make = “Ford”;
ccar1.Model = “Escort”;
```

* Arrays are good, but collections add a lot of additional power to access its members
* Old style collections found in ```System.Collections.*```
*  ```System.Collections.ArrayList```
* ```System.Collections.Specialized.ListDictionary``` has (key, value)
* ```myDictionary[“Key”]```
* Can add any kind of object into the collections – that was fixed with “generics” `System.Collections.Generic.*`
* So useful that almost every template includes the “using”
    * `List<Car> myList = new List<Car>();`
    * `Dictionary<string, Car>`
    * `myList[“Ford”].Make`


## **Week 21**: 06/07/2017 – Working with LINQ

####Filtering and Managing Data Collections Using LINQ
In this lesson, we discuss how Structured Query Language provides a means of working with sets of data. Similarly, the LINQ syntax provides a simple way of working with groups of data in generic collections. We demonstrate projecting data onto existing types and new anonymous types.
* Show SQL in SQL Management Studio
* Example: Create list of cars
```csharp
foreach (var car in myCars)
Console.WriteLine(“{0}-{1}-{2}”, car.Make, car.Model, car.Year);
var bmws = from car in myCars
	where car.Make == “BMW”
	select car;
var bmws = from car in myCars
	where car.Make == “BMW”
	&& car.Year == 2010
	select new { car.Make, car.Model, car.Year };
```
* Method syntax more closely matches C#
```csharp
Var bmws = myCars.Where(p => p.Year == 2012).Where(p => p.Make == “BMW”);
Var bmws = myCars.OrderByDescending(p => p.Year == 2012).Where(p => p.Make == “BMW”);
```

## **Week 22**: 06/14/2017 – Enumerations and the Switch Decision Statement
####Enumerations and the Switch Decision Statement
Here, we demonstrate the use of Enumerations because, in the .NET Framework Class Library, properties can often be set only to a predetermined subset of possible values. To illustrate this point, we create our own custom enumeration and then utilize it in a simple application that demonstrates a third Decision statement, the switch.

## **Week 23**: 06/21/2017 – Gracefully Handling Exceptions
####Gracefully Handling Exceptions
Exceptions occur when an application experiences some unexpected problem at run time. This lesson discusses how to use the try catch finally block to anticipate potential problems and to attempt to shield the end user from those problems as much as possible. We also explore best practices when checking for exceptions.


## **Week 24**: 06/28/2017 – Understanding Events and Event-Driven Programming
####Understanding Events and Event-Driven Programming
Learn how events are utilized in the .NET Framework Class Library specific to WPF and ASP.NET Web Forms applications. In these examples, we see how C# is generated by the IDE to "wire up" a user action or application event to the code that handles that event.
* Look at web sites, see events in action (BestBuy.com)
* New ASP.NET Web Application (empty template)
* Add a new item (Web Form called Default)
* Switch to design surface
* Drag a button out
* Drag a label out
* OnClick event write to label
