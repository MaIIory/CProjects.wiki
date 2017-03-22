# Object-oriented programming

## Core principles, called the pillars of object-oriented programming (OOP):

* Encapsulation: How does this language hide an object’s internal implementation details and preserve data integrity?
* Inheritance: How does this language promote code reuse?
* Polymorphism: How does this language let you treat related objects in a similar way?

## Few basic terms
* Abstract - method that has to be overriden but does not provide default implementation
* Virtual - method that could be overriden and provides default implementation

* Overloaded - (Preciążenie metody) - dodatkowe opcje wywołania metody 
* Overriden - (Przesłonięcie metody) - nadpisanie implementacji metody

## Access Modifiers

![AccessModifiers](https://raw.githubusercontent.com/MaIIory/CProjects/master/images/AccessModifiers.png)

Default access modifiers: 
* Members are private
* Classes are internal

## Properties - new get and set mechanism

Example:
        //GET and SET implementation compliant with .NET properties
        public float Pay
        {
            get { return currPay; }
            set {
                if (value < 1200)
                    Console.WriteLine("Employee can't earn less than 1200!");
                else
                    currPay = value; } }