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

* **Chain of Responsibility**: Set up a chain of event handlers. An event handler contains reference to the next handler. If one object cannot handle the request, it passes the same request to the next one.
* **Command**: A request is wrapped under an object as a command that is passed to an invoker. The invoker looks for the appropriate object/method which can handle this command.
* **Interpreter**: It uses an expression which tells to interpret a particular context. Used in SQL parsing or symbole processing engine.
* **Iterator**: Access elements of a collection in a sequential manner. 
* **Mediator**: It is to reduce the communication complexity by centralizing communications between different classes in the mediator. 
* **Memento**: It is to restore the state of an object to a previous state. It uses three actor classes. A memento to represent a state, an originator to create and store states, a caretaker to restore a state from a memento.
* **Observer**: It is one-to-many relationship. Upon the change of one object, its dependent objects need to be notified. 
* **State**: It is a pattern about a class behavior change based upon its state. It contains various states and a context object whose behavior varies as its state object changes. 
* **Strategy**: A class behavior or its algorithm can be changed at run time. It contains objects of various strategies. A context object whose behavior changes as per its strategy object. (State is represented by a state object, Strategy is represented by an object containing computational logic).
* **Template**: An abstract class exposes defined ways/templates to execute its methods. Its subclass can override the method implementation but the invocation is to be in the same way as defined by the abstract class. 
* **Visitor**: A visitor class which changes the executing algorithm per an element class (the object to be visited). The element object has to accept the visitor object (accept(visitor)) so that the visitor object handles the operation based on the type of the element object (visitor.execute(type1), visitor.execute(type 2) ...).



