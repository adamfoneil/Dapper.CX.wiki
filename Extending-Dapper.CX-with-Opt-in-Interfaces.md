There are a number of [interfaces](https://github.com/adamfoneil/Models/tree/master/Models/Interfaces) you can implement on your model classes that enable a lot of functionality typically needed in enterprise applications. These interfaces come from my [AO.Models](https://github.com/adamfoneil/models) project. This is a separate package so you can add these to your model project without adding a Dapper dependency.

- [IAudit](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IAudit.cs) provides a way to record user and timestamps on records. Example: [SampleApp.Models.Conventions.BaseTable](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/Conventions/BaseTable.cs#L34)

- [ICustomGet](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ICustomGet.cs) lets you inject a custom FROM and WHERE clause in your `Get` operations.

- [IDbSaveable](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IDbSaveable.cs) used internally to support the change tracking feature on [LoggedChangeTracker](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/LoggedChangeTracker.cs#L34). You can use it as a general-purpose way to make any object able to be stored in a database.

- [IGetRelated](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IGetRelated.cs) lets you perform additional gets or queries related to a row. Example: [BlazorServerDemo.Models.WorkItem](https://github.com/adamfoneil/BlazorServerDemo/blob/master/Models/WorkItem_ext.cs#L18)

- [IPermission](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IPermission.cs) provides a way to implement permission checks for get, delete, and save operations.

- [ISqlObjectCreator](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ISqlObjectCreator.cs) used internally to enable change tracking feature to create tables it needs during [Startup.AddChangeTracking](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.SqlServer.AspNetCore/CrudServiceExtensions.cs#L55). You can use as a general-purpose way to make any object emit SQL DDL create statements.

- [ITenantIsolated&lt;T&gt;](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ITenantIsolated.cs) used in conjunction with `ITenantUser<T>` to assure tenant isolation in multi-tenant apps. Implement `ITenantIsolated<T>` on your model classes and `ITenantUser<T>` on your user profile class, and Dapper.CX will compare the the tenant Id values during Get and Save operations, and throw an exception if a user attempts to modify or access a row belonging to a different tenant. Example: [SampleApp.Models.UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/code-samples/SampleApp.Services/Models/UserProfile_ext.cs#L20) and [SampleApp.Models.Item](https://github.com/adamfoneil/Dapper.CX/blob/code-samples/SampleApp.Services/Models/Item_ext.cs#L15).

- [ITextLookup](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ITextLookup.cs) is used internally by the change tracking feature to [convert](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/LoggedChangeTracker.cs#L66) selected foreign key values into human-readable text values.

- [ITrigger](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/ITrigger.cs) lets you add trigger-like functionality to your model classes.

- [IUserBase](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IUserBase.cs) provides a way to return the user's name and local time. Several other Dapper.CX features depend on this. Please see the [wiki topic](https://github.com/adamfoneil/Dapper.CX/wiki/Using-Dapper.CX-with-Dependency-Injection) on setting up Dapper.CX with dependency injection for more info. Example: [SampleApp.Models.UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Models/UserProfile.cs#L34-L36).

- [IValidate](https://github.com/adamfoneil/Models/blob/master/Models/Interfaces/IValidate.cs) provides a way to perform server-side validation on model classes. Examples: [SampleApp.Models.Item](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Services/Models/Item_Validate.cs#L15) and [SampleApp.Models.UserProfile](https://github.com/adamfoneil/Dapper.CX/blob/master/SampleApp.Services/Models/UserProfile_Validation.cs#L25)

## Roadmap

- delete tracking and delete undo