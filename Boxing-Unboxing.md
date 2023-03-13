# What is boxing and why it's there

Boxing - is wrapping a ValueType instance into an object in order to put it into the heap and obtain a reference to it.

Since `object` is a reference type, there must be a way to provide a heap reference to ValueTypes, because as a derived type, it must provide all the functionalities as it's base type.

# How boxing happens

When the value is boxed, memory is allocated in the heap and a reference to this memory is returned.
This memory has the following structure:
* Reference to the Type object (Type is the ValueType)
* Synchronization block index
* Instance of the ValueType values. (This part is a copy of what is generally present in the stack)

This is obviously an overhead.

Boxed value takes more memory to store.  
Also, it creates more work for the Garbage Collector, as it will need to manage this object as every other reference type instance.  
This means that boxing should be avoided when possible.

# When boxing happens

Boxing happens implicitly whenever a ValueType is converted to `object`. (Note that the conversion itself is implicit)
Unboxing, however, demands explicit conversion in the source code to happen.

Simple boxing/unboxing example:
```c#
int a = 5;
object o = a; // implicitly boxed
int b = (int) o; // explicitly unboxed
```

Obvious situations when boxing happens:
* assigning a ValueType instance to an `object` type variable.
* passing a ValueType instance as a parameter when the type of the parameter is `object`.
* casting a ValueType instance to an Interface.
* adding a ValueType instance to a collection that stores instances of 'object'.

Not obvious situations when boxing happens:
* calling a method of a ValueType instance that is defined in 'object' and not overridden. (`GetType`, `ToString`, `Equals`, `GetHashCode`).

Note that calling a method that is defined in 'object' but also **is overridden** in a ValueType **does not cause boxing** to happen.

