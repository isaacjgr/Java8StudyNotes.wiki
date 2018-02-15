# Structure of a Java Class

    package PackageName;
    import anotherPackage;
    AccessModifiers class ClassName {
       DataType AttributeName;
       Constructors(){
       }
       AccessModifiers methodName(parameters) {
          Body of the method;
       }
    }
 

    interface InterfaceName

# Executable Java Applications

    public static void main(String args[]){

    }

    //static// public void main(String[] args)

    public static void main(String... args)

    public static void main(String[] arguments)

    public static void main(String minnieMouse[])

## Packages

- Package statement should be the first line in code, except comments

Example: com.oracle.javacert.associate.ExamQuestion

- Import statement should have a fully qualified name of a class. Example: java.sql.Date

- Import could include all classes and interfaces inside 

## Access Modifiers

These can be applied to classes, interfaces, class variables and methods.

- Public: accessible across all packages, derived and unrelated classes

- Protected: accessible for all inside same package. Derived classes (inheritance), also in another packages

- Default: accessible just within same package

- Private: Non-accessible from any other side.

   * Java entites and access modifiers

    Entity name  ----------------------- public -- protected -- private

    Top-level class, interface, enum ----- ✓ ------ ✗ ------ ✗

    Class variables and methods ---------- ✓ ------ ✓------- ✓

    Instance variables and methods ------- ✓ ------ ✓ ------ ✓

    Method parameter and local variables - ✗ ------ ✗ ------ ✗

# Non-access modifiers

    - Synchronized method: Can't be accessible by multiple threads. 

    - Native method: Calls and makes use libraries implemented in other programming languages like C or C++

    - Transient variable: Variable is not serialized when the object is serialized

    - Volatile variable: variable can be modified by different threads

    - Strictfp: (not for variables) Classes, interfaces and methods calculations using floating-point numbers are identical in all platforms.

## Abstract

- An abstract class can't be instantiated

- A concrete class can't define abstract methods

- Interfaces are abstract by default

- Abstract methods doesn't have a body, they are implemented by derived classes

    public abstract  void perform();

- None of different variables could be abstract

## Final

Final could be used in classes, variables or methods

- A final class can't be extended by another class

- A final variable can be asigned a value just once. But calling methods that change the state could be possible.

- A final mehod can't be override by extended class

## Static

Can be used for Variables, methods, classes and interfaces.

- Variables: **Static variable exist independently of any instance of a class (also if the instance is null)**, also can be accessed even when no instance of a class is created. **This is shared by all objects of a class**.

- **Static and Final** can be used together to define **constants**.

- Static methods are not associated with objects 

- Static methods can not use any of non-static instance variables, but non-static methods and variables can use static methods and variables.

- Top level class can not be declared Static, just nested classes. Example:

      class Person {

        static class Adress {}

        static interface MyInterface {}

      }

# Sample exam questions

1.1. b, d (e. None of the above)

1.2. a, b, d (Good)

1.3. d (Good)

1.4. b, c (Good)

1.5. a (d. args[0] counts)

1.6. c (Good)

1.7. c (Good)

1.8. b (Good)

1.9. c. Wont compile (Good)

1.10. a. Print Java (c. not public class can not be accessed, even if it's explicitly imported

1.11. a (Good)

