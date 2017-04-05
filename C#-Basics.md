Welcome to the CProjects wiki!

# C# BASICS

## Basic datatypes:

![BasicSSharpDataTypes](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/CSharpTypes.jpg)

### Parsing vs Casting

* Parsing - fetching from string, e.g. System.Int32.Parse("102");
* Casting - changing variable type, e.g. (System.Int32)floatVar

## Basic string methods:

![BasicStringMethods](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/StringOperations.jpg)

Escape Characters:

![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/EscapeCharacters.png)

## Parameter Modifiers:
![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/ParameterModifiers.png)

## Members of System.Array:
![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/MembersOfSystemArray.png)

## **ValueType vs Reference Type:**

![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/ClassHierarchy.png)

Value types are stored on the stack but reference types on the heap

Structures, Numerical data and Enums are Value Type while Classes are reference type

**Passing reference types to a method:**

The golden rule to keep in mind when
passing reference types is the following:
* If a reference type is passed by reference, the callee may change the values of the
object’s state data, as well as the object it is referencing.
* If a reference type is passed by value, the callee may change the values of the object’s
state data but not the object it is referencing.

**Assignement:**
During assignement of new value type object it is copied to new variable (except class members in case of structures) 
while during assignement of new reference type only reference is copied, so it still pointing at the same object in memory.

![ValueTypeVsReferenceType](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/ValueTypeVsReferenceType.png)

## THIS keyword is used for:
* Indication current instance, e.g. this.name = name;
* Chaining constructors, e.g: public Car(string carName) : this(carName, 0) { //additional code }

## STATIC keyword
* Data of a class, e.g. public static double currInterestRate = 0.04;
* Methods of a class, e.g. public static void SetInterestRate(double newRate) { //code }
* Properties of a class
* A constructor, e.g. static SavingsAccount() { Console.WriteLine("In static ctor!"); }
* The entire class definition, e.g. static class TimeUtilClass {}
* In conjunction with the C# using keyword

## CONST and READONLY keywords
* const - implicitly static, must be assigned with declaration, e.g.:<br/>
public const float PI = 3.14f;
* readonly - not static, may be assigned during runtime in ctor, e.g.:<br/>
public readonly DateTime startDate;