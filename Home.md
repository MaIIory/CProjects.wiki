Welcome to the CProjects wiki!

Some basic information:

Built-in basic datatypes:
![BasicSSharpDataTypes](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/CSharpTypes.jpg)

Parsing - fetching from string, e.x. System.Int32.Parse("102");
Casting - changing variable type, e.x. (System.Int32)floatVar

String methods:
![BasicStringMethods](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/StringOperations.jpg)

Escape Characters:
![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/EscapeCharacters.png)

Parameter Modifiers:
![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/ParameterModifiers.png)

Members of System.Array:
![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/MembersOfSystemArray.png)

ValueType vs Reference Type:

![EscapeCharacters](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/ClassHierarchy.png)

Value types are stored on the stack but reference types on the heap

Structures, Numerical data and Enums are Value Type while Classes are reference type

Passing reference types to a method:
The golden rule to keep in mind when
passing reference types is the following:
* If a reference type is passed by reference, the callee may change the values of the
object’s state data, as well as the object it is referencing.
* If a reference type is passed by value, the callee may change the values of the object’s
state data but not the object it is referencing.
