# What is interface
An interface defines a contract. Any `class` or `struct` that implements that contract must provide an implementation of the members defined in the interface.

Unless an interface has a default implementation for a member.  
Then, a type can implement this interface without providing any implementation for this member.  
However, this is not common to code like that.

# Why do we need interfaces
## Benefits

1. Abstraction: Interfaces allow developers to create an abstraction over the implementation details of a class.  
This helps to simplify code and create a clear separation between the interface and the implementation.  
Also, this sometimes allow a team to work somewhat in parallel it they manage to negotiate interfaces first, so one can work on features that depend on some functionality before others have finished implementing that functionality. If the work reached code writing stage, one can mock the interface with a class that gives off sample values.

2. Polymorphism: Interfaces support polymorphism, which allows objects of different classes to be used interchangeably. This is particularly useful in scenarios where multiple objects need to be treated uniformly.

3. Testability: Interfaces make it easier to write unit tests by providing a clear separation between the interface and the implementation. This allows tests to be written against the interface, rather than the implementation, which makes it easier to write tests that are independent of the implementation details.

## Usage
1. The typical usage of interfaces is when you have a number of types, which might differ a lot, have different purposes and not similar to each other whatsoever, but still having some limited bit of same functionality, and you need to process them or interact with them using that functionality in a uniform way, despite them being that different.

2. Interfaces are also used for Dependency Injection pattern implementation and unit testing.  
If so, it would be common that interface have all the members listed that an implementing type has, and often there are not many types that implement this interface.  
In this case, an interface is also used as a layer of abstraction, but instead of for limited functionality, for all of it.  
An instance of a type then might be constructed using test-fuxture implementations of interfaces that the constructor takes in, so that the type could be reliably tested for cases when its dependencies return specific values determined by the test case.

A few examples might be the following interfaces:  
`IDisposable`: ability to dispose (take actions to tide up when you no longer need an object) instances regardless of what specific type they are.  
`IEnumerator<T>`: ability to get objects one by one, regardless of where are they coming from, collection or calculated on demand.  
`IEnumerable<T>`: ability to get enumerator. This also indicates that the type can be enumerated, so you can use `foreach` cycles and `System.Linq` extensions with it.

# More details
## Defining an interface
You define an interface by defining members that should be implemented.  
The members are typically methods and properties.
Since some time, interfaces can define default implementation for it's members. (If so, you can skip implementing this member in the class)

Interfaces cannot define fields.
Interfaces cannot define non-public members.

See more detailed info about what can and cannot be in an interface at [MSDN page about interfaces](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface).

## Implementing an interface
To implement an interface in a type (class or struct), you need the following: 
1. Mark the type as implementing the interface
2. Implement all the members defined in the interface in your type. (Either explicitly or implicitly)  
if an interface member is implemented explicitly, then it will not be accessible from the type itself, only when casted to the interface

Here is an example of an interface and a class that implements it:
```c#
public interface IValueSupplier
{
    int GetIntValue { get; }
    float GetFloatValue { get; }
    double GetDoubleValue => 10d;
}

public class ImplementingClass : IValueSupplier
{
    public int GetIntValue => 5;  // implemented implicitly
    float IValueSupplier.GetFloatValue => 6f; // implemented explicitly

    // GetDoubleValue has default implementation in IValueSupplier, so it might or might not be implemented here. 
    // If it would be implemented here, this ImplementingClass implementation would be used, not the default one.
}
```

## Using an interface
In order to use an interface, you first need an instance if a type that implements it.
You cannot create an instance if an interface itself.

You can declare variables, fields, collections and generic types using an interface.

If you have variable of an interface type, you can call whatever is defined in the interface, but nothing outside that. (Even if something is defined in the type itself)

Here is an example of a typical interface usage:
```c#
var circle = new Circle { Radius = 3 };
var square = new Square { Length = 2 };
var line = new Line { Length = 3 };

var circleAsShape = (I2dShapeWithBoth)circle;
Console.WriteLine(circleAsShape.Area);
Console.WriteLine(circleAsShape.Perimeter);

// Console.WriteLine(circleAsShape.Radius); // compilation error, since I2dShapeWithBoth does not define Radius

// var lineAsShapeBoth = (I2dShapeWithArea)line; // runtime error, since Line cannot be converted to I2dShapeWithArea
// var lineAsShapeArea = (I2dShapeWithBoth)line; // runtime error, since Line cannot be converted to I2dShapeWithBoth


var shapesAreaList = new List<I2dShapeWithArea>()
{
    circle,
    square,
    // line, // compilation error, since Line does not implement I2dShapeWithArea
}; 

var shapesPerimeterList = new List<I2dShapeWithPerimeter>()
{
    circle,
    square,
    line,
};

var shapesBothList = new List<I2dShapeWithBoth>()
{
    new Circle { Radius = 3 },
    new Square { Length = 2 },
    // line, // compilation error, since Line does not implement I2dShapeWithBoth
};

foreach (var item in shapesAreaList)
    Console.WriteLine(item.Area); // We have access to Area property, but not to Perimeter

foreach (var item in shapesPerimeterList)
    Console.WriteLine(item.Perimeter); // We have access to Perimeter property, but not to Area

foreach (var item in shapesBothList)
{
    Console.WriteLine(item.Area); // We have access to both fields at the same time
    Console.WriteLine(item.Perimeter);
}

public interface I2dShapeWithArea
{
    double Area { get; }
}

public interface I2dShapeWithPerimeter
{
    double Perimeter { get; }
}

// I2dShapeWithBoth interface implements I2dShapeWithArea and I2dShapeWithPerimeter.
// Therefore, if a class implements I2dShapeWithBoth,
// it implements I2dShapeWithArea and I2dShapeWithPerimeter too.
public interface I2dShapeWithBoth : I2dShapeWithArea, I2dShapeWithPerimeter
{ }

public class Circle : I2dShapeWithBoth 
{
    public double Radius;

    public double Area => Math.PI * Radius * Radius;
    public double Perimeter => 2 * Math.PI * Radius;
}

public class Square : I2dShapeWithBoth
{
    public double Length;

    public double Area => Length * Length;
    public double Perimeter => 4 * Length;
}

public class Line : I2dShapeWithPerimeter
{
    public double Length;

    public double Perimeter => Length;
}
```