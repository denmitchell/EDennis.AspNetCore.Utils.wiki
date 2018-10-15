The ByteArrayOutputFormatter class is needed for use with returning a byte array from an HttpClient via HttpResponseMessage.Content.ReadAsByteArrayAsync().  This class is based upon [https://github.com/danielearwicker/ByteArrayFormatters](https://github.com/danielearwicker/ByteArrayFormatters)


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
using EDennis.AspNetCore.ByteArray;
```

# Configuration and Use
## Startup.cs
In order for HttpResponseMessage.Content.ReadAsByteArrayAsync() to cleanly read the response body as a simple byte array, you have to add the following option to AddMvc() in the Startup.ConfigureServices method 
```C#
public void ConfigureServices(IServiceCollection services) {
            services.AddMvc(options => {
                options.OutputFormatters.Insert(0, new ByteArrayOutputFormatter());
            })
               //...                
        }
```

## HttpClient use
Once configured in Startup.cs (see above), the call to ReadAsByteArrayAsync() will properly retrieve the response body as a byte array.  Example:
```C#
            var response = await _client.SendAsync(request);
            byte[] encrypted = await response.Content.ReadAsByteArrayAsync();
}
```