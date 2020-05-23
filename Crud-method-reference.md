These are the core Crud methods, which get surfaced through extension methods via [SqlServerIntCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerIntCrud.cs) and [SqlServerLongCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerLongCrud.cs).

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider.cs](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs)
## Methods
- [TIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L18) [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L31)<TModel>
 (TModel model)
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L38)<TModel>
 (TModel model)
- Task\<TModel\> [GetAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L43)<TIdentity>
 (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L58)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L81)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L94)<TModel>
 (IDbConnection connection, TModel model, IEnumerable<string> keyProperties, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L105)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L132)<TModel>
 (IDbConnection connection, TModel model, [ bool getIdentity ], [ IDbTransaction txn ], [ IUserBase user ])
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L175)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task [DeleteAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L212)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ], [ IUserBase user ])
- Task\<bool\> [ExistsAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L256)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L262)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider_Compatibility.cs](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs)
## Methods
- Task\<TIdentity\> [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L14)<TModel>
 (IDbConnection connection, TModel object, params string[] columnNames)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L31)<TModel>
 (IDbConnection connection, TModel object, IDbTransaction txn, params Expression<Func<TModel, object>>[] setColumns)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L40)<TModel>
 (IDbConnection connection, TModel object, params Expression<Func<TModel, object>>[] setColumns)

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider_Sync.cs](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs)
## Methods
- [TModel](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L13) [Get](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L13)<TIdentity>
 (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- [TModel](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L18) [GetWhere](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L18)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- void [Delete](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L23)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- [TIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L18) [Insert](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L39)<TModel>
 (IDbConnection connection, TModel model, [ bool getIdentity ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L59)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L77)<TModel>
 (IDbConnection connection, TModel object, IDbTransaction txn, params Expression<Func<TModel, object>>[] setColumns)
- void [Update](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L83)<TModel>
 (IDbConnection connection, TModel object, params Expression<Func<TModel, object>>[] setColumns)
- [TIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L18) [Save](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L89)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ IDbTransaction txn ])
