Core libraries and common code.

- [Injection](#injection)
- [Modules](#modules)
- [Producers](#producers)

## Injection
The injection framework is an [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control) framework. The injector can be used to populate the parameters of constructors or fields which have been annotated with the [InjectAttribute](https://github.com/AxiverseCode/Axiverse/blob/master/Source/Libraries/Axiverse/Injection/InjectAttribute.cs). The injection framework can be manually used directly to activate a class or populate fields. It can also be used to a key value store.

Dependency injection works around fields being annotated using [Keys](https://github.com/AxiverseCode/Axiverse/blob/master/Source/Libraries/Axiverse/Injection/Key.cs). In code these keys are generally declared through the type of a field in conjunction with any annotations attached to the field. When we are asked to inject values onto an properties and fields of an object or the constructor of an object, we look for the object with the specified key. Objects can also ask for the injector itself in order to add objects to be used as part of the dependency injection itself. [[Injection/Keys]]

## Modules
The modules system is a way to compose multiple complex systems together. It works in conjunction with the injection framework to route dependencies between different systems together. Modules declare their dependencies which are recursively loaded with their dependencies and necessary systems are configured and initialized. This allows systems to only have to declare their immediate dependencies.

## Producers
The producers framework is a implementation of the [producer-consumer model](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem) for developing and composing asynchronous workflows. In conjunction with schedulers, producers can be used to schedule and organize jobs spanning different cores in a single computer or over clusters of computers.