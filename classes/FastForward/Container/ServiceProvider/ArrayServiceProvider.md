***

# ArrayServiceProvider

Class ArrayServiceProvider.

A simple implementation of the ServiceProviderInterface that uses plain arrays
to define service factories and extensions. This provider is suitable for static
configuration and testing scenarios where no dynamic resolution is required.

Factories MUST be defined as an associative array where keys are service IDs and
values are callables. Extensions MUST also follow the same format.

* Full name: `\FastForward\Container\ServiceProvider\ArrayServiceProvider`
* This class is marked as **final** and can't be subclassed
* This class implements:
[`\Interop\Container\ServiceProviderInterface`](../../../Interop/Container/ServiceProviderInterface.md)
* This class is a **Final class**



## Properties


### factories



```php
private array&lt;string,callable&gt; $factories
```






***

### extensions



```php
private array&lt;string,callable&gt; $extensions
```






***

## Methods


### __construct

Constructs an ArrayServiceProvider with pre-defined factories and extensions.

```php
public __construct(array&lt;string,callable&gt; $factories = [], array&lt;string,callable&gt; $extensions = []): mixed
```








**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$factories` | **array<string,callable>** | the list of service factories |
| `$extensions` | **array<string,callable>** | the list of service extensions |





***

### getFactories



```php
public getFactories(): array
```












***

### getExtensions



```php
public getExtensions(): array
```












***


***
> Automatically generated on 2025-07-03
