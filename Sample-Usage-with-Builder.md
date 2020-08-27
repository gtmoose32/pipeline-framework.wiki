# Sample Usage

Note: The below is only required if configuring a pipeline directly versus through the extension methods provided for use with `Microsoft.Extensions.DependencyInjection`.

## Async
````C#
IAsyncPipeline<ExamplePipelinePayload> pipeline = PipelineBuilder<ExamplePipelinePayload>
    .InitializeAsyncPipeline()
    .WithComponent<FooComponent>()
    .WithComponent<DelayComponent>()
    .WithComponent<BarComponent>()
    .WithComponentResolver(resolver)
    .WithSettings(settings)
    .Build();
````

## Non-Async
````C#
IPipeline<ExamplePipelinePayload> pipeline = PipelineBuilder<ExamplePipelinePayload>
    .InitializePipeline()
    .WithComponent<FooComponentNonAsync>()
    .WithComponent<DelayComponentNonAsync>()
    .WithComponent<BarComponentNonAsync>()
    .WithComponentResolver(resolver)
    .WithSettings(settings)
    .Build();
````