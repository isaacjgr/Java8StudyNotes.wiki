workplace 4.0

Granada: Hotal La mar dulce, 

MOACYR Z MOTORS - Ford Focus 2012 automatico

Teléfono 	6040-3050 / 8868-6869 / 6421-1381

# Inheritance

## Benefits

1. Size of each class

2. Modify properties or behaviors easily

3. Extensibility: If something accept Employee, accept sub-classes.

4. Reuse code

## Rules

- Access to the super class members just if it can see members

- Access modifiers that allow to see base class members: _Default_ just if they are in the same package, _Protected_ and _Public_

- Can't inherit the constructor of base class, but it can call it using _super_ 

- _Overrides_ the parent class members using the same names of methods and variables of its parent

- Abstract base class allows to categorize or groups, force to implementing abstract methods on its derived classes

---

- You can not create objects of an abstract class

- If a class has abstract methods, class must be declared as abstract.

- Abstract methods should be implemented in derived classes, if not, derived class should be declared as abstract

## Interfaces

- Interface is a contract of _how_ objects behavior will be.

- Java 8 allows to implement methods and define static methods. Also you can inheriting multiple interfaces not in case of classes

- Interface Methods always are public

- Interface Variables always are public, static and final

- An interface can never extend any class.

* abstract methods: Interfaces have implicit Abstract methods. If you want to implement methods, you should use static or default

* Default methods (new in Java 8): This is to add behavior just inside interfaces. Implementing classes could override or not. In earlier Java versions implementation should be applied in classes and super classes

* static methods (new in Java 8): Allows to implement methods in Interfaces that doesn't change. It should be called preceding the interface name.

### Implementing a single interface

+ Should implement all abstract methods

+ Should override the default methods from interface, else, the behavior will be from the interface

+ Static methods from interface will not be override or overload if a class that implements the interface create a method with the same sign.

(404)

# Polymorphism

# Casting

# Super and this

# Lambda

# Important Tips

- The _strictfp_ keyword guarantees that results of all floating-point calculations are identical on all platforms