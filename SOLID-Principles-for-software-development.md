# SOLID

* Single Responsibility Principle (SRP)  
* Open Closed Principle (OCP)
* Liskov Substitution Principle (LSP)
* Interface Segregation Principle (ISP)
* Dependency Inversion Principle (DIP)

These principles when used together solve
* Fragility: Code breaks in many places when it is changed
* Rigidity: Hard to change code even for simple things. Requires a cascade of changes in different modules.


## Single Responsibility Principle

This principle states that each module should have an independent responsibility. If a module is doing more than one thing, eg, doing business logic, serializing, db operations etc, we need to break them down into their separate modules

## Open Closed Principle
Classes, functions and modules must be open to extension but closed for modification. Assume all written code is immutable. Create new classes for new functionality. This can be done by inheritance where the new class can extend the original class. But it introduces coupling. To avoid it, we can use the Strategy pattern where we use interfaces instead and a factory method to return appropriate objects for each type.

## Liskov Substitution Principle
