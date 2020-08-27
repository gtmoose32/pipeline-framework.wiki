Pipelines are constructed using a set of components that are resolved using implementations of the following interface:

```C#
    public interface IPipelineComponentResolver
    {
        T GetInstance<T>(string name) where T : IPipelineComponent;
    }
```
The core framework only provides one implementation for `IPipelineComponentResolver` out of the box, `DictionaryPipelineComponentResolver`.  If you would like to use a dependency injection (IOC) container for component resolution, please visit the [Pipeline Framework Dependency Injection](https://github.com/gtmoose32/pipeline-framework/wiki/Dependency-Injection) wiki page.  