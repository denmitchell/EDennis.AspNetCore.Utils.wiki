The SftpUploadMiddleware class will intercept an HTTP Response body and send the body as a file to an SFTP destination endpoint, based upon connection parameters supplied via the HTTP request header.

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
using EDennis.AspNetCore.Utils.Middleware.Sftp;
```

# Configuration
## Startup.cs Configure method
The SftpUploadMiddleware class is configured with options provided in the Configure method of Startup.cs.  Only the header name for each parameter are configured with the options lambda expression. Example:
```C#
    app.UseSftpUpload(options => {
        options.FileNameHeader = "X-SftpFileName";
        options.HostHeader = "X-SftpHost";
        options.PortHeader = "X-SftpPort";
        options.UserNameHeader = "X-SftpUserName";
        options.PasswordHeader = "X-SftpPassword";
    });
```
Often, you will want to also hard-code not just the header keys, but the header values (connection parameter values) for the SftpMiddleware.  To do this, use the ResponseHeaderMiddleware and place its configuration **after** the configuration for the SftpMiddleware.  (It goes after because the HTTP response is evaluated in the pipeline's reverse order).  Note that the ResponseHeaderMiddleware option values configured in the Startup class can be overridden by header values passed during a particular request.  Here is a complete example, repeating the above code for clarity:
```C#
    app.UseSftpUpload(options => {
        options.FileNameHeader = "X-SftpFileName";
        options.HostHeader = "X-SftpHost";
        options.PortHeader = "X-SftpPort";
        options.UserNameHeader = "X-SftpUserName";
        options.PasswordHeader = "X-SftpPassword";
    });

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
