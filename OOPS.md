### **[Polymorphism](https://www.geeksforgeeks.org/polymorphism-in-c/)**
### **[Encapsulation](https://www.geeksforgeeks.org/encapsulation-in-java/)**

Overloading doesn’t work for the derived class in the C++ programming language. There is no overload resolution between Base and Derived. The compiler looks into the scope of Derived, finds the single function “double f(double)” and calls it. It never disturbs the (enclosing) scope of Base.

In Java overloading works across scopes contrary to C++. Java compiler determines the correct version of the overloaded method to be executed at compile time based upon the type of argument used to call the method and parameters of the overloaded methods of both these classes receive the values of arguments used in call and executes the overloaded method.

Almost all operators can be overloaded except few. Following is the list of operators that cannot be overloaded.. (dot) ,   ::    ?: ,   sizeof 

**What is the difference between new and malloc()?**
malloc() is a function that takes a number (of bytes) as its argument; it returns a void* pointing to unitialized storage. new is an operator that takes a type and (optionally) a set of initializers for that type as its arguments; it returns a pointer to an (optionally) initialized object of its type. The difference is most obvious when you want to allocate an object of a user-defined type with non-trivial initialization semantics.

**Why are destructors not virtual by default?**
Because many classes are not designed to be used as base classes. Virtual functions make sense only in classes meant to act as interfaces to objects of derived classes (typically allocated on a heap and accessed through pointers or references).
So when should I declare a destructor virtual? Whenever the class has at least one virtual function. Having virtual functions indicate that a class is meant to act as an interface to derived classes, and when it is, an object of a derived class may be destroyed through a pointer to the base.

**What is a pure virtual function?**
A pure virtual function is a function that must be overridden in a derived class and need not be defined. A virtual function is declared to be "pure" using the curious "=0" syntax. For example:
