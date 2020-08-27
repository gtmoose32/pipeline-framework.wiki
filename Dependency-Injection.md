Pipeline Framework now supports Microsoft Dependency Injection through an extensions package. 

[PipelineFramework.Extensions.Microsoft.DependencyInjection](https://www.nuget.org/packages/PipelineFramework.Extensions.Microsoft.DependencyInjection/) 
[![nuget](https://img.shields.io/nuget/v/PipelineFramework.Extensions.Microsoft.DependencyInjection.svg)](https://www.nuget.org/packages/PipelineFramework.Extensions.Microsoft.DependencyInjection/)

Example usage:
```C#
    var services = new ServiceCollection();

    services
        .AddPipelineFramework()
        .AddAsyncPipeline<ExamplePipelinePayload, ExecutionStatusReceiver>(
            cfg => cfg
                .WithComponent<FooComponent>()
                .WithComponent<DelayComponent>()
                .WithComponent<BarComponent>(),
            settings);

    var provider = services.BuildServiceProvider();
    var pipeline = provider.GetService<IAsyncPipeline<ExamplePipelinePayload>>();
```

Previous versions of Pipeline Framework supported a few popular DI containers. If you are interested in potentially using this, check out the repository  [here](https://github.com/gtmoose32/pipeline-framework-di).