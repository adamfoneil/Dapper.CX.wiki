
# Dapper.CX.Abstract.SqlCrudService [SqlCrudService.cs](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs)
## Properties
- [TUser](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L9) [User](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L23)
- bool [HasUser](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L25)
- Func\<TUser, Task\> [OnUserUpdatedAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L39)
## Methods
- IDbConnection [GetConnection](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L21)
 ()
- Task [UpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L27)
 ()
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L41)<TIdentity>
 (TIdentity id)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L49)
 (object criteria)
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L57)<TIdentity>
 (TIdentity id)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L65)
 (object criteria)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L73)<TModel>
 (TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L81)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L88)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L95)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L101)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L112)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L122)<TIdentity>
 (TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<bool\> [TryUpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L158)
 ([ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L173)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L190)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L207)<TModel>
 (TModel model, [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L222)<TIdentity>
 (TIdentity id, [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L237)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
