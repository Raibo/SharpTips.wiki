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
* assigning a ValueType instance to an `Interface` type variable or otherwise casting to an `Interface`.
* passing a ValueType instance as a parameter when the type of the parameter is `object`.
* adding a ValueType instance to a collection that stores instances of 'object'.

Not obvious situations when boxing happens:
* calling a method of a ValueType instance that is defined in 'object' and not overridden. (`GetType`, `ToString`, `Equals`, `GetHashCode`).

Note that calling a method that is defined in 'object' but also **is overridden** in a ValueType **does not cause boxing** to happen.

More examples:
```c#
int a = 5;
SomeMethod(a); // implicitly boxed

void SomeMethod(object o)
{
    // inside the method's scope only boxed object is available
}
```
```c#
MyVal v = new MyVal();

// boxed, and also GetType is not virtual, so you cannot override it.
// There is no way to call GetType without boxing.
var type = v.GetType();

var str = v.ToString(); // not boxed, because ToString is overridden
var hashCode = v.GetHashCode(); // boxed, because GetHashCode is not overridden

struct MyVal
{
    public override string ToString() =>
        "MyVal";
}
```

# Change of field values of a boxed value
In C#, boxed values are readonly.  
This means that you cannot directly change neither the value itself, nor values of it's fields when it is boxed.

If you try to change the whole value, then it will result in another boxing, so the new value will be put in a new object, not the old one.  
If you try to change one of the value's fields, you will notice that 'object' does not know of any fields of a ValueType it wraps, so you don't have the access to the fields.

However, there is an indirect way to change field's values inside a boxed object, using 'Interface'.

Note that it is not recommended to do so for the following reasons:
* ValueTypes are intended to be readonly in the first place, so modifying their fields is not something you normally do.
* Doing so using 'Interface' lead to not obvious behavior, misunderstanding of what the code actually do, errors that can be difficult to debug.

Example of changing boxed value's fields using `Interface`:
```c#
object o = new ChangeFieldsStruct { A = 1, B = 2 };
IChangeFields changeableObject = (IChangeFields) o;

Console.WriteLine(o.ToString()); // 1, 2

changeableObject.Change(11, 12);
Console.WriteLine(o.ToString()); // 11, 12

public struct ChangeFieldsStruct : IChangeFields
{
    public int A;
    public int B;

    public void Change(int a, int b)
    {
        A = a;
        B = b;
    }

    public override string ToString() =>
        $"{A}, {B}";
}

public interface IChangeFields
{
    void Change(int a, int b);
}
```