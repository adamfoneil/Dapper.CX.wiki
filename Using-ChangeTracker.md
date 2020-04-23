Use [ChangeTracker](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs) as an optional argument with `Update*` and `Merge*` methods to update changed properties only. `ChangeTracker<T>` has no effect during inserts. Here's a simple usage. Some context has been omitted to keep the example short:

```csharp
var emp = await cn.GetAsync<Employee>(id);
var ct = new ChangeTracker<Employee>(emp);

emp.Type = "whatever";
emp.IsExempt = false;

await cn.SaveAsync(emp, ct);
```

In this example, only the `Type` and `IsExempt` properties will be affected by the update. I like using this when I want to be sure that updates don't touch columns unnecessarily.

You can go a step further and log `ChangeTracker<T>` instances to keep a persistent history of all updates for all users. This requires an additional Nuget package **Dapper.CX.ChangeTracking**. The next section describes this.

## Using Dapper.CX.ChangeTracking

To log changes in your database to a table, install package **Dapper.CX.ChangeTracking**, and use [LoggedChangeTracker](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.ChangeTracking/LoggedChangeTracker.cs) instead of the regular `ChangeTracker<T>`. The first time you use `LoggedChangeTracker<T>` it will create two tables in your database under a `changes` schema: [RowVersion](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.ChangeTracking/Models/RowVersion.cs) and [ColumnHistory](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.ChangeTracking/Models/ColumnHistory.cs).