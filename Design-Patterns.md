## Creational Patterns

_These design patterns provide a way to create objects while hiding the creation logic, rather than instantiating objects directly using new opreator. This gives program more flexibility in deciding which objects need to be created for a given use case._

* **Factory**: Create a type of objects but hiding the creation detail
* **Abstract Factory**: It is a factory of factories. It creates a set of related objects. Each type of an object is created by a factory that is contained in the abstract factory class. 
* **Singleton**: One and the only one object gets created. 
* **Builder**: To build the final object step by step. It keeps adding items to the object. The object is built till all items are added.
* **Prototype**: To reduce the cost of creating a new object via clone. A java class has to implement clonable and override the default protected clone method. 

## Structural Patterns

_These design patterns concern class and object composition. Concept of inheritance is used to compose interfaces and define ways to compose objects to obtain new functionalities._

* **Adapter**: It is a bridge between two incompatible interfaces. It is to join the functionalities of independent or incompatible interfaces. 
* **Bridge**: It decouples an abstraction from its implementation so that the implementation and the application usage of the implementation can be altered structurally without affecting each other. 
* **Filter or Criteria**: Filter a set of objects and allows the chaining of filters.
* **Composite**: Treat a group of objects in similar way as a single object. It contains a class that contains group of its own objects. 
* **Decorator**: Add new functionalities to an existing object without altering its structure. It wraps the original class and provides additional functionalities. 
* **Facade**: Hides the complexity of the system and provides simplified methods required by client by delegating calls to methods of existing system classes. 
* **Flyweight**: Reduce objects created to decrease memory footprint. It reuses the existing objects. 
* **Proxy**: Interface/expose the functionalities of a system to the outer world.

## Behavioral Patterns

_These design patterns are specifically concerned with communication between objects._
