# What is interface
An `interface` defines a contract. Any `class` or `struct` that implements that contract must provide an implementation of the members defined in the `interface`.

Unless an interface has a default implementation for a member.  
Then, a type can implement this interface without providing any implementation for this member.  
However, this is not common to code like that.

# Why we need interfaces
The benefits are the following:

1. Abstraction: Interfaces allow developers to create an abstraction over the implementation details of a class.  
This helps to simplify code and create a clear separation between the interface and the implementation.  
Also, this sometimes allow a team to work somewhat in parallel it they manage to negotiate interfaces first, so one can work on features that depend on some functionality before others have finished implementing that functionality. If the work reached code writing stage, one can mock the interface with a class that gives off sample values.

2. Polymorphism: Interfaces support polymorphism, which allows objects of different classes to be used interchangeably. This is particularly useful in scenarios where multiple objects need to be treated uniformly.

3. Testability: Interfaces make it easier to write unit tests by providing a clear separation between the interface and the implementation. This allows tests to be written against the interface, rather than the implementation, which makes it easier to write tests that are independent of the implementation details.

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
