
Creates and assembles a fully composed container instance.

This convenience function delegates composition to ContainerFactory::create().
Accepted initializers include:
- PSR-11 container instances
- Service providers implementing ServiceProviderInterface
- Configuration instances implementing ConfigInterface
- Class names as strings (which MUST be instantiable)

If a ConfigContainer is included, it SHALL attempt to resolve additional nested container
definitions from its configuration using the key `${alias}.${ContainerInterface::class}`.
Unknown initializer classes and unsupported constructed objects MUST result in
an InvalidArgumentException being thrown.

The final container returned is an AutowireContainer that wraps an
AggregateContainer composed of all resolved sources.

***

* Full name: `container`
* Defined in: `functions.php`

## Parameters

| Parameter       | Type                                                                                                                            | Description                                                                                  |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| `$initializers` | **\FastForward\Config\ConfigInterface\|\Psr\Container\ContainerInterface\|\Interop\Container\ServiceProviderInterface\|string** | 
A variadic list of container initializers, optionally including config or provider classes. |

## Return Value

**\FastForward\Container\ContainerInterface**

the composed and autowire-enabled container
