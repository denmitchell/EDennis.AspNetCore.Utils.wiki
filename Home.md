Welcome to the EDennis.AspNetCore.Utils wiki!  For information on the individual classes in the main library project, see the Wiki pages listed on the right.

The solution consists of several projects, most of which are used for integration testing.
* **EDennis.AspNetCore.Utils** -- the main library class, which is available as a NuGet package on nuget.org
* **EDennis.AspNetCore.Utils.Tests** -- these are Xunit integration tests
* **EDennis.AspNetCore.Utils.TestApp1** -- this is a test Web API project that uses PgpEncryptionMiddleware
* **EDennis.AspNetCore.Utils.TestApp2** -- this is a test Web API project that uses SftpUploadMiddleware and ResponseHeaderMiddleware
 
_Note: the TestApp2 project and its associated integration tests in the Tests project use a Docker container for a test SFTP server.  Before running these tests, make sure that your test environment has Docker software installed._
