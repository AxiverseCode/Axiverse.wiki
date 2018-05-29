Core libraries and common code.

- [Injection](#injection)
- [Modules](#modules)
- [Producers](#producers)

## Injection
The injection framework is an [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control) framework. The injector can be used to populate the parameters of constructors or fields which have been annotated with the [InjectAttribute](https://github.com/AxiverseCode/Axiverse/blob/master/Source/Libraries/Axiverse/Injection/InjectAttribute.cs). The injection framework can be manually used directly to activate a class or populate fields. It can also be used to a key value store.

## Modules
The modules system is a way to compose multiple complex systems together. It works in conjunction with the injection framework to route dependencies between different systems together.

## Producers
The producers framework is a implementation of the [producer-consumer model](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem) for developing and composing asynchronous workflows.