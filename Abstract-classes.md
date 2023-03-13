# What are abstract classes
In short, it is classes that are not fully defined, are only for other classes to be derived from, and you cannot create instances of them.

Keyword 'abstract' indicates that a thing next to it is incomplete.  
In the case of a class, it indicates that it is not intended that you create instances of this class, and this class should be used as a base class for other classes.

Abstract class might (though, it might not) define abstract members. (Such as methods, properties, indexers, and events)  
Such abstract members cannot have a body. They are included to indicate that they exist and must be overridden in derived classes.

# Why do we need them
Abstract classes are typically used when you have a number of types, which have similar purpose, are similar to each other, but differ in details of their implementation.

For example, `System.Stream` is an abstract class. You cannot create an instance of it.  
However, you can create instances of `FileStream`, `MemoryStream`, `NetworkStream`, `GZipStream` and many others, which are derived from `Stream`.  
While all these classes exist, one typically don't work with them directly, but rather indirectly as `Stream`.  

This is because it doesn't matter what specific type of stream you are working with, all the techniques will be the same.  
Therefore, you can benefit from the layer of abstraction that abstract classes provide.

# Usage
You use abstract classes, as mentioned above, when you have a number of classes, which have similar purpose and are similar, but differ in implementation details.

You create an abstract class, where you define all members which are required to achieve what your similar classes offer in common.  
Members that are the same among your number of classes are better to define in the abstract class itself, so you don't repeat the code.  
Members, which implementation differ between the classes are marked with `abstract` keyword and are not implemented in the abstract class itself.

Then, you create all derived classes and derive them from your abstract class.
In each of them, you implement abstract members with respect to individual differences in these classes implementation.

Then, ideally, the only time you even mention the derived classes is when you instantiate them.  
The rest of interaction typically happens by using the abstract base class type.  





