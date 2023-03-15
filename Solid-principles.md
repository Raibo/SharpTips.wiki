Here is the info about solid principles.  
People also sometimes like to have it more scary, so they write it in caps: SOLID.

## Single Responsibility Principle (SRP)  
The SRP states that a class should have only one reason to change. In other words, each class should have a single responsibility or a single job to do.

## Open-Closed Principle (OCP)  
The OCP states that software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means that you should be able to add new functionality to a system without changing the existing code.

## Liskov Substitution Principle (LSP)  
The LSP states that any object of a superclass should be able to be replaced by an object of its subclass without affecting the correctness of the program. In other words, a subclass should be able to be used in place of its parent class.

## Interface Segregation Principle (ISP)  
The ISP states that clients should not be forced to depend on interfaces they do not use. This means that a class should not be required to implement methods that it doesn't need.

## Dependency Inversion Principle (DIP)  
The DIP states that high-level modules should not depend on low-level modules. Instead, both should depend on abstractions. This means that classes should depend on abstractions (interfaces) rather than concrete implementations.  

_I personally think that this is not a very firm principle. It basically states that every important class should have its API completely reflected in an interface.  
Often this ends up in 1-1 class-interface pair. In this case, dependencies basically stay the same.  
However, if you use unit tests, interfaces are very useful to be able to mock dependencies.  In this case, there is often 2-1 class-interface setup, real class, mock class and the interface.  
This is indeed helpful, but then one should keep in mind exactly this, so the principle might have its naming not ideal._

_Also there might hypothetically be a situation where you could rebind one classes with another classes in your DI container for a given interface.  
But I, again personally, have never encountered such situations or the need to make like so.  
So, for this particular argument, you don't typically have a whole programming principle for some rare situation._