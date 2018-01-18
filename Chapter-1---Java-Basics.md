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

* Java entities and access modifiers

Entity name  ----------------------- public -- protected -- private

Top-level class, interface, enum ----- ✓ ------ ✗ ------ ✗

Class variables and methods ---------- ✓ ------ ✓------- ✓

Instance variables and methods ------- ✓ ------ ✓ ------ ✓

Method parameter and local variables - ✗ ------ ✗ ------ ✗

# Non-access modifiers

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

- A final variable can't be reasigned a value. But calling methods that change the state could be possible.

- A final mehod can't be override by extended class
