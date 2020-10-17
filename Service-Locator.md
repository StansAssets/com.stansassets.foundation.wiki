The service locator pattern is a design pattern used in software development to encapsulate the processes involved in obtaining a service with a strong abstraction layer. 

Long story short it just gives you a simple way to decouple dependencies.
There are a lot of pros and cons about this pattern but it's up to you to decide if this pattern fits your project.
Few articles we think it worth reading before using this pattern.
* [Service Locator is an Anti-Pattern](https://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern)
* [Service Locator is NOT an Anti-Pattern](https://www.derpturkey.com/service-locator-is-not-an-anti-pattern)
   
### How to use:
Feel free to explore [API Documentation](https://api.stansassets.com/foundation/StansAssets.Foundation.Patterns.IServiceLocator.html).

But it pretty much comes down to Register and Unregister 
For example here is how you can register some services in it:

```csharp
public static class App
{
	static readonly ServiceLocator s_Services = new ServiceLocator();

	internal static void Init(Action onComplete)
	{
	    var sceneService = new DefaultSceneLoadService();
	    s_Services.Register<ISceneService>(sceneService);
	    s_Services.Register<IPoolingService>(new GameObjectsPool("GameObjects Pool"));
	}
}
```

There is also an [IReadOnlyServiceLocator](https://api.stansassets.com/foundation/StansAssets.Foundation.Patterns.IReadOnlyServiceLocator.html) interface that lets you hide the ability to register new services. So the complete implementation would look like:

```csharp
public static class App
{
	static readonly ServiceLocator s_Services = new ServiceLocator();
        public static IReadOnlyServiceLocator Services => s_Services;

	internal static void Init(Action onComplete)
	{
	    var sceneService = new DefaultSceneLoadService();
	    s_Services.Register<ISceneService>(sceneService);
	    s_Services.Register<IPoolingService>(new GameObjectsPool("GameObjects Pool"));
	}
}
```

And now it's super easy to get retrieve a service from the locator:

```csharp
var pool = App.Services.Get<IPoolingService>();
```