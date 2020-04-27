- Task [DeleteAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L176)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task&lt;bool&gt; [ExistsAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L192)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task&lt;bool&gt; [ExistsWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L198)
  (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task&lt;TModel&gt; [GetAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L44)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- string [GetDeleteStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L321)
  (Type modelType)
- TIdentity [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L32)&lt;TModel&gt;
  (TModel model)
- string [GetInsertStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L266)
  (Type modelType, [ IEnumerable&lt;string&gt; columnNames ], [ bool getIdentity ])
- string [GetQuerySingleStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L217)
  (Type modelType)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L232)
  (Type modelType, object criteria)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L238)
  (Type modelType, IEnumerable&lt;string&gt; propertyNames)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L261)
  (Type modelType, IEnumerable&lt;PropertyInfo&gt; properties)
- string [GetUpdateStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L278)
  ([ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IEnumerable&lt;string&gt; columnNames ])
- Task&lt;TModel&gt; [GetWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L53)
  (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task&lt;TIdentity&gt; [InsertAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L123)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ Action&lt;TModel, SaveAction&gt; onSave ], [ bool getIdentity ], [ IDbTransaction txn ])
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L39)&lt;TModel&gt;
  (TModel model)
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L85)&lt;TModel&gt;
  (IDbConnection connection, TModel model, IEnumerable&lt;string&gt; keyProperties, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L96)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- Task&lt;TIdentity&gt; [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L72)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L144)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])

## Overloads
- Task&lt;TIdentity&gt; [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L14)&lt;TModel&gt;
  (IDbConnection connection, TModel object, params string[] columnNames)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L31)&lt;TModel&gt;
  (IDbConnection connection, TModel object, IDbTransaction txn, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L40)&lt;TModel&gt;
  (IDbConnection connection, TModel object, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)
- void [Delete](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L25)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- TModel [Get](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L15)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- TModel [GetWhere](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L20)
  (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- TIdentity [Insert](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L41)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ Action&lt;TModel, SaveAction&gt; onSave ], [ bool getIdentity ], [ IDbTransaction txn ])
- TIdentity [Save](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L93)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L62)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action&lt;TModel, SaveAction&gt; onSave ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L81)&lt;TModel&gt;
  (IDbConnection connection, TModel object, IDbTransaction txn, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L87)&lt;TModel&gt;
  (IDbConnection connection, TModel object, params Expression&lt;Func&lt;TModel, object&gt;&gt;[] setColumns)