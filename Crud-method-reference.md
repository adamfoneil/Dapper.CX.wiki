These are the public methods of abstract class [SqlCrudProvider](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs). Platform-specific packages surface these as extension methods of `IDbConnection`. Use this to get a feel for what Dapper.CX can do as well as quick access to the implementation.

# Crud methods
- Task [DeleteAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L153)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id)
- Task&lt;bool&gt; [ExistsAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L167)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity id)
- Task&lt;bool&gt; [ExistsWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L173)
  (IDbConnection connection, object criteria)
- Task&lt;TModel&gt; [GetAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L42)&lt;TIdentity&gt;
  (IDbConnection connection, TIdentity identity)
- string [GetDeleteStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L275)
  (Type modelType)
- TIdentity [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L30)&lt;TModel&gt;
  (TModel model)
- string [GetInsertStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L229)
  (Type modelType)
- string [GetQuerySingleStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L180)
  (Type modelType)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L195)
  (Type modelType, object criteria)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L201)
  (Type modelType, IEnumerable&lt;string&gt; propertyNames)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L224)
  (Type modelType, IEnumerable&lt;PropertyInfo&gt; properties)
- string [GetUpdateStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L241)&lt;TModel&gt;
  (TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker)
- Task&lt;TModel&gt; [GetWhereAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L51)
  (IDbConnection connection, object criteria)
- Task&lt;TIdentity&gt; [InsertAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L121)&lt;TModel&gt;
  (IDbConnection connection, TModel model, Action&lt;TModel, SaveAction&gt; onSave)
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L37)&lt;TModel&gt;
  (TModel model)
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L83)&lt;TModel&gt;
  (IDbConnection connection, TModel model, IEnumerable&lt;string&gt; keyProperties, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
- Task&lt;TIdentity&gt; [MergeAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L94)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
- Task&lt;TIdentity&gt; [SaveAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L70)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)
- Task [UpdateAsync](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L138)&lt;TModel&gt;
  (IDbConnection connection, TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker, Action&lt;TModel, SaveAction&gt; onSave)  
# Helpers
- TIdentity [GetIdentity](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L29)&lt;TModel&gt;
  (TModel model)
- bool [IsNew](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L36)&lt;TModel&gt;
  (TModel model)
  
# SQL Generation
- string [GetInsertStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L182)
  (Type modelType)
- string [GetQuerySingleStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L161)
  (Type modelType)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L166)
  (Type modelType, object criteria)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L172)
  (Type modelType, IEnumerable&lt;string&gt; propertyNames)
- string [GetQuerySingleWhereStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L177)
  (Type modelType, IEnumerable&lt;PropertyInfo&gt; properties)
- string [GetUpdateStatement](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Abstract/SqlCrudProvider.cs#L194)&lt;TModel&gt;
  (TModel model, [ChangeTracker&lt;TModel&gt;](https://github.com/adamosoftware/Dapper.CX/blob/master/Dapper.CX.Base/Classes/ChangeTracker.cs#L10) changeTracker)
