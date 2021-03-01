# Dapper.CX.Abstract.SqlCrudService [SqlCrudService.cs](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs)
## Properties
- [TUser](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L14) [User](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L28)
- bool [HasUser](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L30)
- Func\<TUser, Task\> [OnUserUpdatedAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L46)
## Methods
- IDbConnection [GetConnection](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L26)
 ()
- Task [UpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L32)
 (params Expression<Func<TUser, object>>[] setColumns)
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L48)<TIdentity>
 (IDbConnection connection, TIdentity id)
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L53)<TIdentity>
 (TIdentity id)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L61)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L66)
 (IDbConnection connection, params Expression<Func<TModel, bool>>[] criteria)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L71)
 (params Expression<Func<TModel, bool>>[] criteria)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L79)
 (object criteria, [ IDbTransaction txn ])
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L87)<TIdentity>
 (IDbConnection connection, TIdentity id)
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L92)<TIdentity>
 (TIdentity id)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L100)
 (IDbConnection connection, object criteria)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L105)
 (object criteria)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L113)<TModel>
 (IDbConnection connection, TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L118)<TModel>
 (TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L126)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L134)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L144)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L152)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L162)<TModel>
 (IDbConnection connection, TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L169)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L178)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L190)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L204)<TModel>
 (IDbConnection connection, TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L215)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L228)<TIdentity>
 (IDbConnection connection, TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L239)<TIdentity>
 (TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<IEnumerable\<TResult\>\> [QueryAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L252)
 ([ object criteria ])
- Task\<bool\> [TryUpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L290)
 ([ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L305)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L323)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L333)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L351)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L361)<TModel>
 (IDbConnection connection, TModel model, [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L378)<TModel>
 (TModel model, [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L386)<TIdentity>
 (IDbConnection connection, TIdentity id, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L401)<TIdentity>
 (TIdentity id, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L409)<TModel>
 (IDbConnection connection, TModel model, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L424)<TModel>
 (TModel model, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L432)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L450)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<Task> onSuccess ], [ Action<Exception> onException ])
