The PgpEncryptionMiddleware class performs PGP encryption, using a public key and parameters passed in through HTTP headers.  The class utilizes PGPCore (which utilizes BouncyCastle) to perform the encryption.  The class adds GZip to the list of standard compression algorithms supported by PGP.

_**NOTE: Ensure that the public key header uses the ASCII armor (PEM) format with a space at the end of each line.**_  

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
using EDennis.AspNetCore.Utils.Middleware.Pgp;
```

# Configuration
## Startup.Configure
The PgpEncryptionMiddleware class is configured in the Startup class' Configure method.  The configuration can accept an options parameter, which specifies the name of each of the three headers used for PGP configuration.
```C#
    app.UsePgpEncryption(options => {
        options.PublicKeyHeader = "X-PgpPublicKey";
        options.CompressionTypeHeader = "X-PgpCompressionType";
        options.UseArmorHeader = "X-PgpUseArmor";
    });
```