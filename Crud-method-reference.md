These are the public methods of abstract class [SqlCrudProvider](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs). Platform-specific packages surface these as extension methods of `IDbConnection`. Use this to get a feel for what Dapper.CX can do as well as quick access to the implementation.

# Crud methods
- Task [DeleteAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L134)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id)
- Task&lt;bool&gt; [ExistsAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L148)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id)
- Task&lt;bool&gt; [ExistsWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L154)
  (IDbConnection connection, object criteria)
- Task&lt;TModel&gt; [GetAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L41)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity identity)
- string [GetDeleteStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L227)
  (Type modelType)
- Task&lt;TModel&gt; [GetWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L46)
  (IDbConnection connection, object criteria)
- Task&lt;TIdentity&gt; [InsertAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L102)&lt;TModel&gt;
  (IDbConnection connection, TModel model, Action&lt;TModel, SaveAction&gt; onSave)
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L64)&lt;TModel&gt;
  (IDbConnection connection, TModel model, IEnumerable&lt;string&gt; keyProperties, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L75)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
- Task&lt;TIdentity&gt; [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L51)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L119)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
  
# Helpers
- TIdentity [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L29)&lt;TModel&gt;
  (TModel model)
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L36)&lt;TModel&gt;
  (TModel model)
  
# SQL Generation
- string [GetInsertStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L182)
  (Type modelType)
- string [GetQuerySingleStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L161)
  (Type modelType)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L166)
  (Type modelType, object criteria)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L172)
  (Type modelType, IEnumerable&lt;string&gt; propertyNames)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L177)
  (Type modelType, IEnumerable&lt;PropertyInfo&gt; properties)
- string [GetUpdateStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L194)&lt;TModel&gt;
  (TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker)