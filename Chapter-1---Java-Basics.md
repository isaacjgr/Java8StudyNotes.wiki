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
