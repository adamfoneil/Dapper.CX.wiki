[![Nuget](https://img.shields.io/nuget/v/Dapper.CX.SqlServer.AspNetCore?label=AspNetCore)](https://www.nuget.org/packages/Dapper.CX.SqlServer.AspNetCore/)

This topic describes a couple ways to use Dapper.CX with dependency injection in ASP.NET Core. You can also use Dapper.CX as a set of `IDbConnection` [extension methods](https://github.com/adamfoneil/Dapper.CX/wiki/Using-Dapper.CX-Extension-Methods).

In all use cases below, install NuGet package [Dapper.CX.SqlServer.AspNetCore](https://www.nuget.org/packages/Dapper.CX.SqlServer.AspNetCore/) in your application project first.

# The Simplest Case
During `Startup` you add the DapperCX service with a connection string and a delegate for converting `SELECT SCOPE_IDENTITY()` to your entity identity type. This example uses `int` Id types and a connection string retrieved from configuration:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    var connectionString = Configuration.GetConnectionString("Default");
    services.AddDapperCX(connectionString, (value) => Convert.ToInt32(value));
}
```
Now, in your pages or controllers, you'd inject it like this:

```csharp
public class SampleController : Controller
{
    private readonly DapperCX<int> _data;

    public SampleController(DapperCX<int> data)
    {
        _data = data;
    }
}
```
In your Razor pages or Blazor components, you'd inject it like this:
```csharp
@inject DapperCX<int> Data
```
Now you have access to all DapperCX [methods](https://github.com/adamfoneil/Dapper.CX/wiki/SqlCrudService-reference) but without the `User` access. We'll address that in the next example.

# User Profile Integration with `ISession`
Most applications will have authentication and need to track crud operations by user in some way. You can add your user profile model to DapperCX so that the [User](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L26) property is automatically populated with info about the current user. Once you have that, there's a lot of functionality you can opt into via several [interfaces](https://github.com/adamfoneil/Dapper.CX/wiki/Extending-Dapper.CX-with-Opt-in-Interfaces). For instance you can make sure rows are updated with user and timestamps, validate tenant isolation, and apply application-level permission logic. Here's how to add your user profile class to DapperCX:

Implement [IOnboardUser\<T\>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Interfaces/IOnboardUser.cs) and add your implementation to your service collection as shown below. `T` represents your user model class in your application. Your `T` class must implement `IUserBase`, which is part of the [AO.Models](https://www.nuget.org/packages/AO.Models) package. It's installed automatically as a Dapper.CX dependency. In this example `GetSessionUser` is the implementation class, implemented in the sample app [here](https://github.com/adamfoneil/DapperCXDemo/blob/master/DapperCXDemo.Blazor/Services/GetSessionUser.cs).

```csharp
services.AddSessionUser((session) => new GetSessionUser(session, connectionString));
services.AddDapperCX<int, User>(connectionString, (value) => Convert.ToInt32(value));
```

Use [this overload](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L42) when adding DapperCX to your service collection, like this. In this example `User` is the model class type with user profile data.

In this approach, you get efficient user profile access throughout your application wherever you inject the `DapperCX` service, and you have access to the [User](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L26) property of the DapperCX service.

Injecting the DapperCX service in this usage looks like this, assuming the user model class is `User`:

```csharp
@inject DapperCX<int, User> Data
```

# User Profile Integration with Claims
User Profile integration with claims requires a couple of custom classes.

1. As before, you must start with a user profile model class that implements [IUserBase](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IUserBase.cs). Example: [UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs).

2. Add a service to your project that derives from abstract class [DbUserClaimsConverter\<TUser\>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Services/DbUserClaimsConverter.cs). This used to convert your user profile model class to a set of claims that map onto it. Example: [UserProfileClaimsConverter](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Services/UserProfileClaimsConverter.cs)

4. Add a service to your project that derives from [DbUserClaimsFactory\<TUser\>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Services/DbUserClaimsFactory.cs). Example: [UserProfileClaimsFactory](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Services/UserProfileClaimsFactory.cs). This is used when adding identity during your application startup. This uses the `DbUserclaimsFactory<TUser>` class you created in step 3, and allows Identity to generate your desired claims when users log in. See [example](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Startup.cs#L32-L35):

```csharp
services
    .AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddClaimsPrincipalFactory<UserProfileClaimsFactory>();
```

5. Use the [AddDapperCX](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L18) extension method in your application startup, like this [example](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Startup.cs#L37-L40):

```csharp
services.AddDapperCX(
    connectionString, 
    (id) => Convert.ToInt32(id), 
    () => new UserProfileClaimsConverter(connectionString));
```

The `AddDapperCX` extension method accepts a database connection string, a delegate that returns your identity column type of choice (-- currently `int` and `long` are supported), and lastly a factory that instantiates your `DbUserClaimsConverter<TUser>` that you created in step 3 above.

Now, you can inject the Dapper.CX `SqlServerCrudService<TIdentity, TUser>` into your pages or components as per this [example](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/BasePageModel.cs#L13).

```csharp
public class BasePageModel : PageModel
{
    public BasePageModel(DapperCX<int, UserProfile> data)
    {
        Data = data;
    }

    public DapperCX<int, UserProfile> Data { get; }
}
```

Here, I use a read-only property `Data` as the accessor for all CRUD operations. The [DapperCX](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer/Services/DapperCX.cs) class derives from [SqlCrudService](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs). CRUD method reference is [here](https://github.com/adamfoneil/Dapper.CX/wiki/SqlCrudService-reference).

# Extension Methods
There are several extension methods defined [here](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs):

- Task\<RedirectResult\> [SaveAndRedirectAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L17)<TModel>
 (this DapperCX<TIdentity, TUser> crudService, TModel model, Func<TModel, Exception, RedirectResult> redirect, [ ChangeTracker<TModel> changeTracker ], [ Action<TModel> beforeSave ], [ Func<TModel, Task> onSuccess ], [ Func<TModel, Exception, Task> onException ])
- Task\<RedirectResult\> [DeleteAndRedirectAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L37)<TIdentity>
 (this DapperCX<TIdentity, TUser> crudService, TIdentity id, Func<TModel, Exception, RedirectResult> redirect, [ Func<TModel, Task> onSuccess ], [ Func<TModel, Exception, Task> onException ])
- Task\<RedirectResult\> [DeleteAndRedirectAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L56)<TIdentity>
 (this DapperCX<TIdentity, TUser> crudService, TIdentity id, string redirect)
- Task\<IEnumerable\<TResult\>\> [QueryAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L63)
 (this DapperCX<TIdentity, TUser> crudService, Query<TResult> query)
- Task\<TResult\> [QuerySingleAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L73)
 (this DapperCX<TIdentity, TUser> crudService, Query<TResult> query)
- Task\<TResult\> [QuerySingleOrDefaultAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L83)
 (this DapperCX<TIdentity, TUser> crudService, Query<TResult> query)
- Task\<SelectList\> [QuerySelectListAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L93)
 (this DapperCX<TIdentity, TUser> crudService, Query<SelectListItem> query, [ object selectedValue ])
- Task\<SelectList\> [QuerySelectListAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Extensions/DapperCXExtensions.cs#L103)
 (this DapperCX<TIdentity, TUser> crudService, [SelectListQuery](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/Classes/SelectListQuery.cs#L9) query, [ object selectedValue ])

# More Examples
- [Items page backend](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Pages/Items.cshtml.cs), [Razor](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Pages/Items.cshtml)
