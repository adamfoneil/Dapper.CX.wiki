These are the core Crud methods, which get surfaced through extension methods via [SqlServerIntCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerIntCrud.cs) and [SqlServerLongCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerLongCrud.cs).

- Task [DeleteAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L191)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task&lt;bool&gt; [ExistsAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L208)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task&lt;bool&gt; [ExistsWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L215)
  (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task&lt;TModel&gt; [GetAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L52)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- Task&lt;TModel&gt; [GetWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L62)
  (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task&lt;TIdentity&gt; [InsertAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L136)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ Action&lt;TModel, SaveAction&gt; onSave ], [ bool getIdentity ], [ IDbTransaction txn ])
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L46)&lt;TModel&gt;
  (TModel model)
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L96)&lt;TModel&gt;
  (IDbConnection connection, TModel model, IEnumerable&lt;string&gt; keyProperties, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L108)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- Task&lt;TIdentity&gt; [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L82)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L158)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])

## Overloads
These are some overloads that I imported from [Postulate](https://github.com/adamosoftware/Postulate) for compatiblity.

- Task&lt;TIdentity&gt; [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L16)&lt;TModel&gt;
  (IDbConnection connection, TModel object, params string[] columnNames)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L34)&lt;TModel&gt;
  (IDbConnection connection, TModel object, IDbTransaction txn, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L44)&lt;TModel&gt;
  (IDbConnection connection, TModel object, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)

## Sync methods
I was initially not going to support synchronous methods, but I got yelled at for that, so I added them.

- void [Delete](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L29)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- TModel [Get](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L17)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- TModel [GetWhere](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L23)
  (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- TIdentity [Insert](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L46)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ Action&lt;TModel, SaveAction&gt; onSave ], [ bool getIdentity ], [ IDbTransaction txn ])
- TIdentity [Save](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L102)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L68)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L88)&lt;TModel&gt;
  (IDbConnection connection, TModel object, IDbTransaction txn, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L95)&lt;TModel&gt;
  (IDbConnection connection, TModel object, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)

## Helpers
These methods aren't surfaced as extension methods, but they are public for some reason I don't exactly remember.

- string [GetDeleteStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L345)
  (Type modelType)
- TIdentity [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L38)&lt;TModel&gt;
  (TModel model)
- string [GetInsertStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L288)
  (Type modelType, [ IEnumerable&lt;string&gt; columnNames ], [ bool getIdentity ])
- string [GetQuerySingleStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L235)
  (Type modelType)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L251)
  (Type modelType, object criteria)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L258)
  (Type modelType, IEnumerable&lt;string&gt; propertyNames)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L282)
  (Type modelType, IEnumerable&lt;PropertyInfo&gt; properties)
- string [GetUpdateStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L301)
  ([ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IEnumerable&lt;string&gt; columnNames ])
