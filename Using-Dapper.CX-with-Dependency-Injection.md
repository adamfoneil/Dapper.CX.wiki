[![Nuget](https://img.shields.io/nuget/v/Dapper.CX.SqlServer.AspNetCore?label=AspNetCore)](https://www.nuget.org/packages/Dapper.CX.SqlServer.AspNetCore/)

This topic describes a couple ways to use Dapper.CX with dependency injection in ASP.NET Core.

First, install NuGet package [Dapper.CX.SqlServer.AspNetCore](https://www.nuget.org/packages/Dapper.CX.SqlServer.AspNetCore/) in your application project.

# The simplest case -- no user integration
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

# Setting the `User` Property
Most applications will have authentication and need to track crud operations by user in some way. You can add your user profile model during `Startup` to DapperCX so that the [User](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L26) property is automatically populated with info about the current user. When you do that, you have access to a lot of functionality via [interfaces](https://github.com/adamfoneil/Dapper.CX/wiki/Extending-Dapper.CX-with-Opt-in-Interfaces) you can opt into.

The only requirement before you begin is that your user profile model class must implement [IUserBase](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IUserBase.cs) or [IUserBaseWithRoles](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IUserBaseWithRoles.cs). The sample app in this repo has [this example](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs). You can also use [AO.Models.UserProfileBase](https://github.com/adamfoneil/Models/blob/master/Models/Models/UserProfileBase.cs) as the basis for your own profile class. This advantage with this is that it comes with a [local time implementation](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs#L36).

To set the `User` property, use [this overload](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L46) of the `AddDapperCX` method. You supply a delegate `Func<IServiceProvider, TUser> getUser` that returns your `TUser` user profile instance. There are a couple built-in `IServiceProvider` extension methods you can use for this: [GetAspNetUser](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L149) and [GetAspNetUserWithRoles](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L133). The following example uses `GetAspNetUser`, but `GetAspNetUserWithRoles` would work also. This example uses the [UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs) model class from this repo's Sample App, and is adapted from [here](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Startup.cs#L40).

```csharp
 services.AddDapperCX(
     connectionString, 
     (sp) => sp.GetAspNetUser<UserProfile>(connectionString), 
     (id) => Convert.ToInt32(id));
```
You can of course provide your method that returns your `TUser` instance. This would be necessary if you need to initialize users in a way unique to your application.

When your `TUser` type is provided in this way, you inject in components like this:

```csharp
@inject DapperCX<int, UserProfile> Data
```

Remember to use your own `TUser` model type. In this example, it's `UserProfile`.

## Using `ISession` to reduce database traffic
When you add the DapperCX service, it's a scoped service, meaning it's initialized anew for each HTTP request. When you use a method like `GetAspNetUser` to query the user profile, that query executes with every single page view in your application. This can hurt your app's performance at scale. You can mitigate this by using an `ISession` provider that will fetch user profile from storage you provide.

The built-in methods `GetAspNetUser` and `GetAspNetUserWithRoles` have an optional `sessionKey` argument. If you have an `ISession` service registered and you provide the optional `sessionKey` argument, DapperCX will [try to use](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L164) your `ISession` service to get user profile data before querying the database. An example might look like this. The `ISession` service here is [UserAppData](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Services/UserAppData.cs). Note also that the `sessionKey` argument is a string literal `"profile"`.

```csharp
services.AddScoped<ISession>((sp) => new UserAppData(sp));

services.AddDapperCX(
    connectionString, 
    sp => sp.GetAspNetUserWithRoles<UserProfile>(connectionString, "profile"),
    (id) => Convert.ToInt32(id));
```
The main caveat to bear in mind when using `ISession` like this is in highly permission-sensitive applications. If someone's roles changes, your session storage won't be aware of the change until they log out and back in again. So, you may need to implement a way for admins to force a user to logout, or using `ISession` might not be a good fit for your application.

## Limitations of Roles
Although you can use a method like `GetAspNetUserWithRoles` to query the roles from the built-in ASP.NET Identity table, this doesn't integrate with the built-in `[Authorize]` attribute nor `AuthorizeView` component in Blazor. That said, you can still implement role-based logic in your applications:

1. On your `TUser` type used with the `AddDapperCX` startup method, implement [IUserBaseWithRoles](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IUserBaseWithRoles.cs). Example: [UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs#L14).

2. `IUserBaseWithRoles` has just one member [Roles](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs#L38). I added a helper method [HasRole](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs#L42) to make checking for the presence of a role easier.

3. In your `Startup` method in the `AddDapperCX` call, `GetAspNetUserWithRoles` as in this [example](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Startup.cs#L42).

Now anywhere in your application where `DapperCX` is injected, you can query roles like this Razor page [example](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.RazorPages/Pages/Items.cshtml#L13-L16):

```csharp
@if (Model.Data.User.HasRole("Admin"))
{
    <p>I have the <code>Admin</code> role!</p>
}
```