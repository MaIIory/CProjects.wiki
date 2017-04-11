# Object-oriented programming

## Structures vs Classes
* Structures are value type. Sealed (can't be extended).
* Classes are reference type. Can't be extended.


## Core principles, called the pillars of object-oriented programming (OOP):

* Encapsulation: How does this language hide an object’s internal implementation details and preserve data integrity?
* Inheritance: How does this language promote code reuse?
* Polymorphism: How does this language let you treat related objects in a similar way?

# Encapsulation

## Basic class skeleton
class Employee<br/>
{<br/>
// Field Data<br/>
// Constructors<br/>
// Methods<br/>
// Properties<br/>
}<br/>

## Access Modifiers

![AccessModifiers](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/AccessModifiers.png)

Default access modifiers: 
* Members are private
* Classes are internal

## Properties - new get and set mechanism provided by .NET

Example:<br/>
![Properties](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/Properties.png)

# Inheritance

Note: All types derives from Object class

## To build hierarchies of related types you can use:
* classical inheritance ("is-a" relation)
* containment ("has-a" relation)
* nested types (inner classes)

## SEALED keyword <br/>
Classes or methods marked as sealed can't be extended

## BASE keyword<br/>
In inheritance context this keyword is used to call parent constructor different than default one:<br/>
![BaseKeyword](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/BaseKeyword.png)

# Polimorphism
## Few basic terms
* Abstract - method that has to be overriden but does not provide default implementation
* Virtual - method that could be overriden and provides default implementation

* Overloaded - (Preciążenie metody) - dodatkowe opcje wywołania metody 
* Overriden - (Przesłonięcie metody) - nadpisanie implementacji metody

## VIRTUAL keyword

![VirtualKeyword](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/VirtualKeyword.png)

## OVERRIDE keyword (and BASE keyword [in polymorphic context])

![OverrideAndBaseKeyword](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/OverrideAndBaseKeyword.png)

Note: You can override method (or other member) without 'override' keyword - in that case it is called 'shadowing'. To avaoid warnings you can use 'new' keyword.

## ABSTRACT keyword
This keyword makes all class abstract - the instance of the class can't be created. In addition all methods marked as abstract within abstract class must be implemnted in derived classes.

![AbstractKeyword](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/AbstractKeyword.png)

## AS keyword

![AsKeyword](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/AsKeyword.png)

## IS keyword

![IsKeyword](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/IsKeyword.png)