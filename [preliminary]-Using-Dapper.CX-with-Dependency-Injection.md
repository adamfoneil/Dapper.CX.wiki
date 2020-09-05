To use Dapper.CX as an injected service, follow these steps:

1. Add a model class to your project that implements [IUserBase](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ITenantUser.cs#L5). Example: [UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/SampleApp.Models/UserProfile.cs).

2. Add NuGet package **Dapper.CX.SqlServer.AspNetCore** to your project.

3. Add a service to your project that derives from abstract class [DbUserClaimsConverter\<TUser\>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.SqlServer.AspNetCore/Services/DbUserClaimsConverter.cs). This used to convert your user profile model class to a set of claims that map onto it. Example: [UserProfileClaimsConverter](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/SampleApp.RazorPages/Services/UserProfileClaimsConverter.cs)

4. Add a service to your project that derives from [DbUserClaimsFactory\<TUser\>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.SqlServer.AspNetCore/Services/DbUserClaimsFactory.cs). Example: [UserProfileClaimsFactory](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/SampleApp.RazorPages/Services/UserProfileClaimsFactory.cs). This is used when adding identity during your application startup, like this:

```csharp
services
    .AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddClaimsPrincipalFactory<UserProfileClaimsFactory>();
```