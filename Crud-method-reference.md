These are the core Crud methods, which get surfaced through extension methods via [SqlServerIntCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerIntCrud.cs) and [SqlServerLongCrud](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.SqlServer/Extensions/SqlServerLongCrud.cs).

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider.cs](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs)
## Methods
- [TIdentity](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L21) [GetIdentity](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L39)<TModel>
 (TModel model)
- bool [IsNew](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L46)<TModel>
 (TModel model)
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L51)<TIdentity>
 (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L66)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L89)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L126)<TModel>
 (IDbConnection connection, TModel model, IEnumerable<string> keyProperties, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L137)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L164)<TModel>
 (IDbConnection connection, TModel model, [ bool getIdentity ], [ IDbTransaction txn ], [ IUserBase user ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L207)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IDbTransaction txn ], [ IUserBase user ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L246)<TModel>
 (IDbConnection connection, TModel model, [ IDbTransaction txn ], [ IUserBase user ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L259)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ], [ IUserBase user ])
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L314)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L320)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- string [GetQuerySingleStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L339)
 (Type modelType)
- string [GetQuerySingleWhereStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L354)
 (Type modelType, object criteria)
- string [GetQuerySingleWhereStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L360)
 (Type modelType, IEnumerable<string> propertyNames)
- string [GetQuerySingleWhereStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L383)
 (Type modelType, IEnumerable<PropertyInfo> properties)
- string [GetInsertStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L388)
 (Type modelType, [ IEnumerable<string> columnNames ], [ bool getIdentity ])
- string [GetUpdateStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L391)
 ([ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IEnumerable<string> columnNames ])
- string [GetDeleteStatement](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L400)
 (Type modelType)

# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider_Compatibility.cs](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs)
## Methods
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L15)<TModel>
 (IDbConnection connection, TModel object, params string[] columnNames)
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L32)<TModel>
 (IDbConnection connection, TModel object, IDbTransaction txn, params Expression<Func<TModel, object>>[] setColumns)
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Compatibility.cs#L41)<TModel>
 (IDbConnection connection, TModel object, params Expression<Func<TModel, object>>[] setColumns)


# Dapper.CX.Abstract.SqlCrudProvider [SqlCrudProvider_Sync.cs](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs)
## Methods
- [TModel](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L13) [Get](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L13)<TIdentity>
 (IDbConnection connection, TIdentity identity, [ IDbTransaction txn ])
- [TModel](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L18) [GetWhere](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L18)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- void [Delete](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L23)<TIdentity>
 (IDbConnection connection, TIdentity id, [ IDbTransaction txn ])
- [TIdentity](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L21) [Insert](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L39)<TModel>
 (IDbConnection connection, TModel model, [ bool getIdentity ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L59)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IDbTransaction txn ])
- void [Update](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L77)<TModel>
 (IDbConnection connection, TModel object, IDbTransaction txn, params Expression<Func<TModel, object>>[] setColumns)
- void [Update](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L83)<TModel>
 (IDbConnection connection, TModel object, params Expression<Func<TModel, object>>[] setColumns)
- [TIdentity](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L21) [Save](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider_Sync.cs#L89)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L12) changeTracker ], [ IDbTransaction txn ])
