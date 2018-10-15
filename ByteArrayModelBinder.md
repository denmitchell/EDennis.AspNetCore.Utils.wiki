The ByteArrayModelBinder class is used by the ASP.NET Core MVC framework to bind a request body to a byte array.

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
using EDennis.AspNetCore.Utils.ByteArray;
```

# Using ByteArrayModelBinder
Example:
```C#
        [HttpPost]
        public byte[] Post([ModelBinder(BinderType 
                             = typeof(ByteArrayModelBinder))] byte[] bytes) {
            return bytes;
        }
```