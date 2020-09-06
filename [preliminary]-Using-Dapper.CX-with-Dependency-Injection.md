Most of the work setting up Dapper.CX for use with dependency injection involves creating a couple components that allow ASP.NET Identity to integrate with the Dapper.CX service.

To use Dapper.CX as an injected service, follow these steps:

1. Add a model class to your project that implements [IUserBase](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ITenantUser.cs#L5). Example: [UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/SampleApp.Models/UserProfile.cs).

2. Add NuGet package **Dapper.CX.SqlServer.AspNetCore** to your project.

3. Add a service to your project that derives from abstract class [DbUserClaimsConverter\<TUser\>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.SqlServer.AspNetCore/Services/DbUserClaimsConverter.cs). This used to convert your user profile model class to a set of claims that map onto it. Example: [UserProfileClaimsConverter](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/SampleApp.RazorPages/Services/UserProfileClaimsConverter.cs)

4. Add a service to your project that derives from [DbUserClaimsFactory\<TUser\>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.SqlServer.AspNetCore/Services/DbUserClaimsFactory.cs). Example: [UserProfileClaimsFactory](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/SampleApp.RazorPages/Services/UserProfileClaimsFactory.cs). This is used when adding identity during your application startup. This uses the `DbUserclaimsFactory<TUser>` class you created in step 3, and allows Identity to generate your desired claims when users log in.

```csharp
services
    .AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddClaimsPrincipalFactory<UserProfileClaimsFactory>();
```

5. Use the [AddDaperCX](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L12) extension method in your application startup, like this:

```csharp
services.AddDapperCX(
    connectionString, 
    () => new UserProfileClaimsConverter(connectionString), 
    (id) => Convert.ToInt32(id));
```

With this call, 
