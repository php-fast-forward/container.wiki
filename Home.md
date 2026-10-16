
This is an automatically generated documentation for **Fast Forward PSR-11 Container utility classes**.

## Namespaces

### \FastForward\Container

#### Classes

| Class                                                                                  | Description                                                                                              |
|----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| [`AggregateContainer`](./classes/FastForward/Container/AggregateContainer)             | Aggregates multiple PSR-11 containers and delegates resolution requests among them.                      |
| [`AutowireContainer`](./classes/FastForward/Container/AutowireContainer)               | Resolves services through an optional delegate and native constructor autowiring.                        |
| [`ContainerBuilder`](./classes/FastForward/Container/ContainerBuilder)                 | Registers ordered initializers and builds independent container compositions.                            |
| [`ContainerFactory`](./classes/FastForward/Container/ContainerFactory)                 | Composes a fresh container through the incremental ContainerBuilder API.                                 |
| [`ServiceProviderContainer`](./classes/FastForward/Container/ServiceProviderContainer) | Implements a PSR-11 compliant dependency injection container using a container-interop/service-provider. |

#### Interfaces

| Interface                                                                  | Description                                                                                                                       |
|----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| [`ContainerInterface`](./classes/FastForward/Container/ContainerInterface) | Extends the PSR-11 ContainerInterface to provide a consistent, domain-specific container interface
for the FastForward ecosystem. |

#### Functions

| Function                               | Description                                                |
|----------------------------------------|------------------------------------------------------------|
| [`container()`](./functions/container) | Creates and assembles a fully composed container instance. |

### \FastForward\Container\Exception

#### Classes

| Class                                                                                            | Description                                                                                                      |
|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [`AutowiringException`](./classes/FastForward/Container/Exception/AutowiringException)           | Signals a constructor dependency graph that cannot be inferred.                                                  |
| [`ContainerException`](./classes/FastForward/Container/Exception/ContainerException)             | Exception type for container-related errors while resolving services.                                            |
| [`InvalidArgumentException`](./classes/FastForward/Container/Exception/InvalidArgumentException) | Exception thrown when an invalid or unsupported argument is passed to a function or method within the container. |
| [`NotFoundException`](./classes/FastForward/Container/Exception/NotFoundException)               | Exception thrown when a requested service identifier is not found in the container.                              |
| [`RuntimeException`](./classes/FastForward/Container/Exception/RuntimeException)                 | Exception type used to represent runtime errors specific to the container context.                               |

### \FastForward\Container\Factory

#### Classes

| Class                                                                          | Description                                                                                     |
|--------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| [`AliasFactory`](./classes/FastForward/Container/Factory/AliasFactory)         | A factory that resolves an alias to another service within a PSR-11 container.                  |
| [`CallableFactory`](./classes/FastForward/Container/Factory/CallableFactory)   | A factory that wraps a user-provided callable and executes it when invoked.                     |
| [`InvokableFactory`](./classes/FastForward/Container/Factory/InvokableFactory) | Factory responsible for instantiating a class with constructor arguments.                       |
| [`MethodFactory`](./classes/FastForward/Container/Factory/MethodFactory)       | A factory that invokes a specified method on a class using reflection and the PSR-11 container. |
| [`ServiceFactory`](./classes/FastForward/Container/Factory/ServiceFactory)     | This factory wraps a predefined service instance and returns it directly upon invocation.       |

#### Interfaces

| Interface                                                                      | Description                                                                                 |
|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| [`FactoryInterface`](./classes/FastForward/Container/Factory/FactoryInterface) | Defines a contract for service factories that rely on a PSR-11 container for instantiation. |

### \FastForward\Container\ServiceProvider

#### Classes

| Class                                                                                                  | Description                                                   |
|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| [`AggregateServiceProvider`](./classes/FastForward/Container/ServiceProvider/AggregateServiceProvider) | Aggregates multiple service providers into a single provider. |
| [`ArrayServiceProvider`](./classes/FastForward/Container/ServiceProvider/ArrayServiceProvider)         | Class ArrayServiceProvider.                                   |
