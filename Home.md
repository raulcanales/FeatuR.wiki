## What is FeatuR?

FeatuR is a customizable lightweight library to handle feature activations in your projects, where you can customize the rules (also refered as activation strategies), as well as from where you fetch the feature data, and the evaluation of them.

## Getting started

To get started, you should add the FeatuR package to your project:

`dotnet package add FeatuR`

This package, includes the basic interfaces and classes, as well as some basic implementations:

- **UserIdStrategyHandler**: to enable features based on user id
- **DefaultStrategyHandler**: default strategy, will always return true
- **InMemoryFeatureStore**: allows us to store our features in memory
- **FeatureService**: basic implementation for the service. Uses reflection to resolve the strategy handlers.

Here's an example of how to use it:

First, we need to set up our feature data. We could do so by creating a list:

```csharp
var features = new List<Feature>();
features.Add(new Feature
{
   Id = "test",
   Enabled = true,
   ActivationStrategies = new Dictionary<string, Dictionary<string, string>>
   {
      ["default"] = new Dictionary<string, string>()
   }
});
```

Then, we pass the above list to our store, and the store to the service:

```csharp
var store = new InMemoryFeatureStore(features);
var service = new FeatureService(store);
```

Finally, we could use the service like the following example:

```csharp
if(service.IsFeatureEnabled("test"))
{
   return Something();
}
else
{
   return SomethingElse();
}
```
### Dependency Injection

For convinence, we recommend to install our extension for dependency injection:

`dotnet package add FeatuR.DependencyInjection`

It will allow us to have our features in our `appsettings.json` files like this:

```json
{
   "FeatuR": {
      "Features": [
      {   
         "Id": "test",
         "Name": "Awesome feature",
         "Enabled": "true",
         "ActivationStrategies": {
               "default": {},
               "anotherstrategy": {}
         }
      },
      {
         "Id": "test",
         "Name": "Awesome feature",
         "Enabled": "true",
         "ActivationStrategies": {
               "default": {},
               "anotherstrategy": {}
         }
      }]
   }
}
```

Then, you just have to use the extension method when building your service collection, like the following example:

```csharp
public class Program
{
    public static async Task Main(string[] args)
        => await WebHost.CreateDefaultBuilder(args)
            .ConfigureServices(services => services.AddFeatuR().Build())
            .Configure(app =>
            {
                //Configure the middleware
            })
            .Build()
            .RunAsync();
}
```