_(work in progress) own personal notes about the topic, so do not take it as a source of truth about it !_
<br />

# What is SOLID?

**SOLID is an acronym that defines 5 Object-Oriented Design Principles to write better code.**

**SOLID code decouples your codebase and encapsulates it with higher cohesion.**

***

**S - Single Responsibility Principle (SRP)** -> create SMALLER CLASSES
* Every class should have only one single responsibility and only one reason to change
* This single responsibility is related to business-context-dependency of that class which will drive the change if the business specification changes

It promotes high cohesion (coherence/consistency) having only one responsibility and can be used to make sure you have low coupling.

<br />

**O - Open-Closed Principle (OCP)** -> think of POLIMORPHISM
* Your module(package/assembly) / class should be open for extension, but closed for modification
* This helps you create well-encapsulated, highly cohesive systems

> "C# Properties (Getters/Setters) violate this rule."  
Really? Because of the setters allowing mutability? Makes sense if so. Let's play with it and elaborate on that!

<br />

**L - Liskov Substitution Principle (LSP)** -> think of POLIMORPHISM  
	Objects in a program should be replaceable with instances of their subclasses with no change to the correctness of the application

<br />

**I - Interface Segregation Principle (ISP)** -> create MANY INTERFACES
* Many client-specific interfaces are better than one general-purpose interface. A client should not be forced to depend/implement an API it does not need it
* It promotes low coupling, high cohesion and good encapsulation of the operations

<br />

**D - Dependency Inversion Principle (DIP)**
* Entities must depend on abstractions not on concretions. It states that:
 A - The High level module must not depend on the low level module, but they should depend on abstractions.
 B - Abstractions should not depend on details. Details should depend on abstractions.

This helps you to move toward a system that is coupled correctly, and directly contributes to the system’s encapsulation and cohesion.

<br />

## What problems SOLID solves?
* Strong Coupling
* Low Cohesion
* Convoluted codebase in general which is difficult to maintain because of the many bad coding practices in place

Have a look at this interesting read about [Reducing Coupling](https://martinfowler.com/ieeeSoftware/coupling.pdf) by Martin Fowler.

## Why should I care about it?
* Writing SOLID code promotes **low coupling** of classes, components, services and applications
* Establishes **high cohesion** between them and
* Provides **appropriate encapsulation** of the codebase

## Who is SOLID for?
Anyone writing object-oriented (OO) code regardless of the OO programming language.

## When should I apply it?
Are you going to write any code? Bring SOLID along with, whenever possible.

## Where should I use it?
Mainly in OO codebase.

## How should I implement SOLID?
Right. One principle at a time.  
_(TBD) let's create some examples later on in this repo_

<br />

## References:
[From STUPID to SOLID Code!](http://williamdurand.fr/2013/07/30/from-stupid-to-solid-code/) | Another very good one - [Object Calisthenics](http://williamdurand.fr/2013/06/03/object-calisthenics/#9-no-getters/setters/properties)  
[S.O.L.I.D: The First 5 Principles of Object Oriented Design](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design)  
[S.O.L.I.D. Software Development, One Step at a Time](http://www.codemag.com/article/1001061)  
[SOLID (object-oriented design) - Wikipedia](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design))  
[S.O.L.I.D, GRASP And Other Basic Principles of Object Oriented Design](https://www.codeproject.com/Articles/1166136/S-O-L-I-D-GRASP-And-Other-Basic-Principles-of-Obje)  
[Video - SOLID Principles of Object Oriented Design](https://www.youtube.com/watch?v=QqS76DQlwXM)  
[JON SKEET - THE OPEN-CLOSED PRINCIPLE, IN REVIEW](https://codeblog.jonskeet.uk/2013/03/15/the-open-closed-principle-in-review/)  