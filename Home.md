
***

# Fast Forward Container API



This is an automatically generated documentation for **Fast Forward Container API**.


## Namespaces


### \FastForward\Container

#### Classes

| Class | Description |
|-------|-------------|
| [`AggregateContainer`](./classes/FastForward/Container/AggregateContainer.md) | Aggregates multiple PSR-11 containers and delegates resolution requests among them.|
| [`AutowireContainer`](./classes/FastForward/Container/AutowireContainer.md) | A composite container implementation that wraps another PSR-11 container and appends<br />an internal PHP-DI autowiring container.|
| [`ServiceProviderContainer`](./classes/FastForward/Container/ServiceProviderContainer.md) | Implements a PSR-11 compliant dependency injection container using a container-interop/service-provider.|



#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`ContainerInterface`](./classes/FastForward/Container/ContainerInterface.md) | Extends the PSR-11 ContainerInterface to provide a consistent, domain-specific container interface<br />for the FastForward ecosystem.|



### \FastForward\Container\Exception

#### Classes

| Class | Description |
|-------|-------------|
| [`ContainerException`](./classes/FastForward/Container/Exception/ContainerException.md) | Exception type for container-related errors while resolving services.|
| [`InvalidArgumentException`](./classes/FastForward/Container/Exception/InvalidArgumentException.md) | Exception thrown when an invalid or unsupported argument is passed to a function or method within the container.|
| [`NotFoundException`](./classes/FastForward/Container/Exception/NotFoundException.md) | Exception thrown when a requested service identifier is not found in the container.|
| [`RuntimeException`](./classes/FastForward/Container/Exception/RuntimeException.md) | Exception type used to represent runtime errors specific to the container context.|




### \FastForward\Container\Factory

#### Classes

| Class | Description |
|-------|-------------|
| [`AliasFactory`](./classes/FastForward/Container/Factory/AliasFactory.md) | A factory that resolves an alias to another service within a PSR-11 container.|
| [`CallableFactory`](./classes/FastForward/Container/Factory/CallableFactory.md) | A factory that wraps a user-provided callable and executes it when invoked.|
| [`InvokableFactory`](./classes/FastForward/Container/Factory/InvokableFactory.md) | Factory responsible for instantiating a class with constructor arguments.|
| [`MethodFactory`](./classes/FastForward/Container/Factory/MethodFactory.md) | A factory that invokes a specified method on a class using reflection and the PSR-11 container.|
| [`ServiceFactory`](./classes/FastForward/Container/Factory/ServiceFactory.md) | This factory wraps a predefined service instance and returns it directly upon invocation.|



#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`FactoryInterface`](./classes/FastForward/Container/Factory/FactoryInterface.md) | Defines a contract for service factories that rely on a PSR-11 container for instantiation.|



### \FastForward\Container\ServiceProvider

#### Classes

| Class | Description |
|-------|-------------|
| [`AggregateServiceProvider`](./classes/FastForward/Container/ServiceProvider/AggregateServiceProvider.md) | Aggregates multiple service providers into a single provider.|
| [`ArrayServiceProvider`](./classes/FastForward/Container/ServiceProvider/ArrayServiceProvider.md) | Class ArrayServiceProvider.|




***
> Automatically generated on 2025-07-03
