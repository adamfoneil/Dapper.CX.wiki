# Dapper.CX.Abstract.SqlCrudService [SqlCrudService.cs](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs)
## Properties
- [TUser](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L12) [User](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L26)
- bool [HasUser](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L28)
- Func\<TUser, Task\> [OnUserUpdatedAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L44)
## Methods
- IDbConnection [GetConnection](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L24)
 ()
- Task [UpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L30)
 (params Expression<Func<TUser, object>>[] setColumns)
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L46)<TIdentity>
 (IDbConnection connection, TIdentity id)
- Task\<TModel\> [GetAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L51)<TIdentity>
 (TIdentity id)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L59)
 (IDbConnection connection, object criteria, [ IDbTransaction txn ])
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L64)
 (IDbConnection connection, params Expression<Func<TModel, bool>>[] criteria)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L69)
 (params Expression<Func<TModel, bool>>[] criteria)
- Task\<TModel\> [GetWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L77)
 (object criteria, [ IDbTransaction txn ])
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L85)<TIdentity>
 (IDbConnection connection, TIdentity id)
- Task\<bool\> [ExistsAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L90)<TIdentity>
 (TIdentity id)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L98)
 (IDbConnection connection, object criteria)
- Task\<bool\> [ExistsWhereAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L103)
 (object criteria)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L111)<TModel>
 (IDbConnection connection, TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L116)<TModel>
 (TModel model, string[] columnNames)
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L124)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [SaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L132)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L142)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [MergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L150)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L160)<TModel>
 (IDbConnection connection, TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<TIdentity\> [InsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L167)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L176)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [UpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L188)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L202)<TModel>
 (IDbConnection connection, TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L213)<TModel>
 (TModel model, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L226)<TIdentity>
 (IDbConnection connection, TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task [DeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L237)<TIdentity>
 (TIdentity id, [ Func<IDbConnection, IDbTransaction, Task> txnAction ])
- Task\<bool\> [TryUpdateUserAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L270)
 ([ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L285)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<TIdentity\> [TrySaveAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L303)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L313)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<bool\> [TryMergeAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L331)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ], [ Action<SaveAction, TModel> onSave ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L341)<TModel>
 (IDbConnection connection, TModel model, [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryInsertAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L358)<TModel>
 (TModel model, [ Func<TIdentity, Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L366)<TIdentity>
 (IDbConnection connection, TIdentity id, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L381)<TIdentity>
 (TIdentity id, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L389)<TModel>
 (IDbConnection connection, TModel model, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryDeleteAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L404)<TModel>
 (TModel model, [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L412)<TModel>
 (IDbConnection connection, TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<Task> onSuccess ], [ Action<Exception> onException ])
- Task\<bool\> [TryUpdateAsync](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudService.cs#L430)<TModel>
 (TModel model, [ [ChangeTracker<TModel>](https://github.com/adamfoneil/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L11) changeTracker ], [ Func<Task> onSuccess ], [ Action<Exception> onException ])
