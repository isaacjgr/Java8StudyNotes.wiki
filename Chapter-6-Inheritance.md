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

Interface is a contract of _how_ objects behavior will be.

Java 8 allows to implement methods and define static methods. Also you can inheriting multiple interfaces not in case of classes

Interface variables are implicit public, static and final; also the methods are implicit public and abstract.

An interface can never extend any class.



# Polymorphism

# Casting

# Super and this

# Lambda

