The ResponseHeaderMiddleware class adds headers to the HTTP response.  In the context of a middleware pipeline, it represents a simple way to configure parameters for ResponseMiddleware that evaluates responses later in the pipeline.  The ResponseHeaderMiddleware must be configured ("used") in the Startup.Configure method **after** the ResponseMiddleware.

# Setup
The package can be added to your .NET Core 2 project by adding the following element to the .csproj file of a unit test class:
```XML
  <ItemGroup>
    <PackageReference Include="EDennis.AspNetCore.Utils" Version="X.X.X" />
    ...
  </ItemGroup>
```
Afterward, the package can be imported into a test class as such:
```C#
using EDennis.AspNetCore.Utils.Middleware;
```

# Configuration
## Startup.cs Configure method
The ResponseHeaderMiddleware class is configured with options provided in the Configure method of Startup.cs. Each value that is configured is considered a default that can be overriden on any given request.  Example:
```C#
    app.UseResponseHeader(options => {
        options.Headers = new Dictionary<string, string> {
            { "X-SftpFileName", "testfile" }, //good candidate for overriding
            { "X-SftpHost", "localhost" },
            { "X-SftpPort", "22" },
            { "X-SftpUserName", "root" }, //in production, retrieve this 
            { "X-SftpPassword", "root" } //in production, retrieve this
        };
    });
```
    