# Dapper.CX.Abstract.SqlCrudService [SqlCrudService.cs](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs)
## Properties
- [TUser](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L10) [User](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L24)
- bool [HasUser](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L26)
- Func\<TUser, Task\> [OnUserUpdatedAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L42)
## Methods
- IDbConnection [GetConnection](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L22)
 ()
- Task [UpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L28)
 ()
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L44)<TIdentity>
 (IDbConnection connection, TIdentity id)
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L49)<TIdentity>
 (TIdentity id)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L57)
 (IDbConnection connection, object criteria)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L62)
 (object criteria)
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L70)<TIdentity>
 (IDbConnection connection, TIdentity id)
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L75)<TIdentity>
 (TIdentity id)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L83)
 (IDbConnection connection, object criteria)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L88)
 (object criteria)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L96)<TModel>
 (IDbConnection connection, TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L101)<TModel>
 (TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L109)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L117)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L128)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L136)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L146)<TModel>
 (IDbConnection connection, TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L153)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L162)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L174)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L188)<TModel>
 (IDbConnection connection, TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L199)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L212)<TIdentity>
 (IDbConnection connection, TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L223)<TIdentity>
 (TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<bool\> [TryUpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L256)
 ([ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L271)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L289)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L299)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L317)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L327)<TModel>
 (IDbConnection connection, TModel model, [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L344)<TModel>
 (TModel model, [ Func<TIdentity, Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L352)<TIdentity>
 (IDbConnection connection, TIdentity id, [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L367)<TIdentity>
 (TIdentity id, [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L375)<TModel>
 (IDbConnection connection, TModel model, [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L390)<TModel>
 (TModel model, [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L398)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Abstract/SqlCrudService.cs#L416)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/service-improvements/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker ], [ Func<Task> onSuccess ], [ Func<Exception, Task> onException ])
