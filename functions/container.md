
Creates and assembles a fully composed container instance.

This factory function is responsible for composing a container from a list of initializers,
which MAY include:
- PSR-11 container instances
- Service providers implementing ServiceProviderInterface
- Configuration instances implementing ConfigInterface
- Class names as strings (which MUST be instantiable)

If a ConfigContainer is included, it SHALL attempt to resolve additional nested container
definitions from its configuration using the key `${alias}.${ContainerInterface::class}`.
Any invalid initializers MUST result in an InvalidArgumentException being thrown.

The final container returned is an AutowireContainer that wraps an
AggregateContainer composed of all resolved sources.

***

* Full name: `container`
* Defined in: `src/functions.php`

## Parameters

| Parameter       | Type                                                                                                                            | Description                                                                                  |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| `$initializers` | **\FastForward\Config\ConfigInterface\|\Psr\Container\ContainerInterface\|\Interop\Container\ServiceProviderInterface\|string** | 
A variadic list of container initializers, optionally including config or provider classes. |

## Return Value

**\FastForward\Container\ContainerInterface**

the composed and autowire-enabled container
