Here is the info about solid principles.  
People also sometimes like to have it more scary, so they write it in caps: SOLID.

## Single Responsibility Principle (SRP)  
The SRP states that a class should have only one reason to change. In other words, each class should have a single responsibility or a single job to do.

A good example from the wikipedia page:
Consider a module that compiles and prints a report. Imagine such a module can be changed for two reasons. First, the content of the report could change. Second, the format of the report could change. These two things change for different causes.  
_So you should have different classes (services) for gathering the report data and for formatting it into a human-readable format for printing.  
I like this example because it is very simple and I indeed had this situation in my practice and we indeed made 2 classes for these 2 jobs and it was good that way._

## Open-Closed Principle (OCP)  
The OCP states that software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. This means that you should be able to add new functionality to a system without changing the existing code.

Meyer's info on this principle:
* A module will be said to be open if it is still available for extension. For example, it should be possible to add fields to the data structures it contains, or new elements to the set of functions it performs.
* A module will be said to be closed if [it] is available for use by other modules. This assumes that the module has been given a well-defined, stable description (the interface in the sense of information hiding).

_I view this one to be about making classes modular, flexible, reusable, useful in different ways.  
Think of your classes like they are different parts of a children's building kit. Each doing their job but also able to fit together in various ways to create different designs._

_A few thoughts about how to achieve this:  
Write your classes in such a way that hey can be reused and extended without the need to rewrite them.  
Divide the responsibilities (SRP helps here), so that you have one class doing only one job.  
Have your classes to do their job unbiased, so their logic could be useful in many places and for many purposes.  
Create your classes to be extendable. You might want to bring key points of your implementation into separate methods, even if they stay private. (So you could make them protected or even public later if needed. Maybe even virtual)._

_Reusability and Modularity Principle_

## Liskov Substitution Principle (LSP)  
The LSP states that any object of a superclass should be able to be replaced by an object of its subclass without affecting the correctness of the program. In other words, a subclass should be able to be used in place of its parent class.

_I view this one like that:  
When you create a subclass, it should extend the functionality of the base class, not change it.  
If you need changed functionality, then you instead derive 2 classes (or more) from a base class, each doing the job differently.  
And the base class itself contains only implementation that is common for the derived classes.  
To have access to that differently implemented members from the base class, while not implementing them there, you use `abstract` keyword._

![image](https://user-images.githubusercontent.com/8547320/225286081-be923297-700a-4e73-90da-382bf1a3cbf2.png)

_In C# you can derive an abstract class from a normal class, so no worries there. You can derive abstract classes every time you have a branch in behavior in your inheritance tree._

_Proper Inheritance Principle_

## Interface Segregation Principle (ISP)  
The ISP states that no code should be forced to depend on methods it does not use.  
So large interfaces should be split into smaller and more specific ones so that clients will only have to know about the methods that are of interest to them.  
Such shrunken interfaces are also called role interfaces.

_For example, if you have an interface with 2 methods, and it happens so that one of them could be useful without the other, then maybe you should have two interfaces instead._

## Dependency Inversion Principle (DIP)  
The DIP states that high-level modules should not depend on low-level modules. Instead, both should depend on abstractions. This means that classes should depend on abstractions (interfaces) rather than concrete implementations.  

_I personally think that this is not a very firm principle. It basically states that every important class should have its API completely reflected in an interface.  
Often this ends up in 1-1 class-interface pair. In this case, dependencies basically stay the same. And this doesn't provide a layer of abstraction above the concrete implementation, because if you respect the incapsulation oop principle, concrete implementation is kept private anyway.  
However, if you use unit tests, interfaces are very useful to be able to mock dependencies.  In this case, there is often 2-1 class-interface setup, real class, mock class and the interface.  
This is indeed helpful, but then one should keep in mind exactly this, so the principle might have its naming not ideal._

_Also there might hypothetically be a situation where you could rebind one classes with another classes in your DI container for a given interface.  
But I, again personally, have never encountered such situations or the need to make like so.  
So, for this particular argument, you don't typically have a whole programming principle for some rare situation._

_Unit Tests Principle_