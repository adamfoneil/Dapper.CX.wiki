These are the core Crud methods, which get surfaced through extension methods via [SqlServerIntCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerIntCrud.cs) and [SqlServerLongCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerLongCrud.cs).


# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider.cs](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs)
## Methods
- [TIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L20) [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L38)<TModel>
 (TModel model)
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L46)<TModel>
 (TModel model)
- Task\<TModel\> [GetAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L52)<TIdentity>
 (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L62)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task\<TIdentity\> [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L82)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action<TModel, SaveAction> onSave ], [ IDbTransaction txn ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L96)<TModel>
 (IDbConnection connection, TModel model, IEnumerable<string> keyProperties, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action<TModel, SaveAction> onSave ], [ IDbTransaction txn ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L108)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action<TModel, SaveAction> onSave ], [ IDbTransaction txn ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L136)<TModel>
 (IDbConnection connection, TModel model, [ Action<TModel, SaveAction> onSave ], [ bool getIdentity ], [ IDbTransaction txn ])
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L158)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action<TModel, SaveAction> onSave ], [ IDbTransaction txn ])
- Task [DeleteAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L191)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task\<bool\> [ExistsAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L208)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L215)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider_Compatibility.cs](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs)
## Methods
- Task\<TIdentity\> [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L16)<TModel>
 (IDbConnection connection, TModel object, params string[] columnNames)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L34)<TModel>
 (IDbConnection connection, TModel object, IDbTransaction txn, params Expression<Func<TModel, object>>[] setColumns)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L44)<TModel>
 (IDbConnection connection, TModel object, params Expression<Func<TModel, object>>[] setColumns)

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider_Sync.cs](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs)
## Methods
- [TModel](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L17) [Get](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L17)<TIdentity>
 (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- [TModel](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L23) [GetWhere](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L23)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- void [Delete](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L29)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- [TIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L20) [Insert](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L46)<TModel>
 (IDbConnection connection, TModel model, [ Action<TModel, SaveAction> onSave ], [ bool getIdentity ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L68)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action<TModel, SaveAction> onSave ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L88)<TModel>
 (IDbConnection connection, TModel object, IDbTransaction txn, params Expression<Func<TModel, object>>[] setColumns)
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L95)<TModel>
 (IDbConnection connection, TModel object, params Expression<Func<TModel, object>>[] setColumns)
- [TIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L20) [Save](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L102)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Action<TModel, SaveAction> onSave ], [ IDbTransaction txn ])