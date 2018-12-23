To use the Redis store instead of EntityFramework:

* add a package reference to [`Aguacongas.AspNetCore.Authentication.Redis`](https://www.nuget.org/packages/Aguacongas.AspNetCore.Authentication.Redis/) in your project.  
* use one of `AddRedisStore` extension method to setup your repository.

``` csharp
var dynamicBuilder = authBuilder
    .AddDynamic<SchemeDefinition>()
    .AddRedisStore("localhost:6379");
```