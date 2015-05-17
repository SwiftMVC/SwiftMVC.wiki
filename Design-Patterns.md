MVC design pattern, we will need to use other simpler design patterns for the libraries on which the framework is built. The design patterns we will review can often be applied to procedural development, but we will be looking at them in the context of object-oriented programming. This means we will be dealing with classes (blueprints containing properties and performing functions), and how they interact with each other. If you are unfamiliar with some of the concepts that follow, you might want to refer to a language primer, or reference site.

**Singleton**
When we build OOP software, we deal with many classes. While it is ideal to design these classes in such a way that many instances can be active simultaneously, there will be times when we only practically need one instance of a class, for a specific purpose or context.
Singleton is a design pattern that ensures a class can have only one instance at a time. A traditional Singleton class maintains one instance of itself in an internal static property, and cannot be instantiated (or cloned) in the usual way that a non-Singleton class can. Singletons have a special instance accessor method, which returns the internal instance property, or creates a new instance to return and store.

**Registry**
A Registry is a class that can store and return instances of standard classes. Think of it like a team manager that brings players off the playing field and sends new ones in as required. We use Registry classes to manage a finite amount of class instances, so that we don’t need to keep on reinstantiating classes that the Registry already contains instances of.
Another way to think of a Registry class is that it helps us to treat normal classes like Singletons, without having to make those normal classes Singletons. We might find ourselves in a situation where we need two instances of a class. Perhaps we need to connect to two separate databases, but we don’t want to keep on connecting to them, so we use a Registry.

**Factory**
A Factory is a class that provides a singular interface for creating any number of instances, without actually needing to specify the type of class the instances should be. A Factory will choose which class to instantiate based on input or internal logic.Factories are useful when we need to perform database work, but could be dealing with any number of different database drivers. We use a Factory class to give us the correct driver class, ensuring that all of our drivers conform to a standard interface.

**Observer**
The Observer pattern describes a structure in which there are senders and receivers. When something changes in the state of a sender, it sends a message to the receivers associated with it, usually by calling one of their functions. The most practical uses of this pattern are to implement event-based (asynchronous) software, and to facilitate loose coupling in classes only related by changes in application state.

