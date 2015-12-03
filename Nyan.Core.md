<a name='contents'></a>
# Contents [#](#contents 'Go To Here')

- [CanBeNullAttribute](#T-Nyan-Core-Modules-Data-CanBeNullAttribute 'Nyan.Core.Modules.Data.CanBeNullAttribute')
- [MicroEntity\`1](#T-Nyan-Core-Modules-Data-MicroEntity`1 'Nyan.Core.Modules.Data.MicroEntity`1')
  - [Get(identifier)](#M-Nyan-Core-Modules-Data-MicroEntity`1-Get-System-String- 'Nyan.Core.Modules.Data.MicroEntity`1.Get(System.String)')
  - [Get(identifiers)](#M-Nyan-Core-Modules-Data-MicroEntity`1-Get-System-Collections-Generic-List{System-String}- 'Nyan.Core.Modules.Data.MicroEntity`1.Get(System.Collections.Generic.List{System.String})')
  - [Get()](#M-Nyan-Core-Modules-Data-MicroEntity`1-Get 'Nyan.Core.Modules.Data.MicroEntity`1.Get')
  - [GetFromDatabase(identifier)](#M-Nyan-Core-Modules-Data-MicroEntity`1-GetFromDatabase-System-Object- 'Nyan.Core.Modules.Data.MicroEntity`1.GetFromDatabase(System.Object)')
  - [ResolveExpression(expression)](#M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveExpression-System-Linq-Expressions-Expression- 'Nyan.Core.Modules.Data.MicroEntity`1.ResolveExpression(System.Linq.Expressions.Expression)')
  - [ResolveMemberExpression(member)](#M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveMemberExpression-System-Linq-Expressions-MemberExpression- 'Nyan.Core.Modules.Data.MicroEntity`1.ResolveMemberExpression(System.Linq.Expressions.MemberExpression)')
  - [ResolveNodeType(nodeType,leftValue,rightValue)](#M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveNodeType-System-Linq-Expressions-ExpressionType,System-Object,System-Object- 'Nyan.Core.Modules.Data.MicroEntity`1.ResolveNodeType(System.Linq.Expressions.ExpressionType,System.Object,System.Object)')
  - [Where(predicate)](#M-Nyan-Core-Modules-Data-MicroEntity`1-Where-System-Linq-Expressions-Expression{System-Func{`0,System-Boolean}}- 'Nyan.Core.Modules.Data.MicroEntity`1.Where(System.Linq.Expressions.Expression{System.Func{`0,System.Boolean}})')
- [MicroEntityCompiledStatements](#T-Nyan-Core-Modules-Data-MicroEntityCompiledStatements 'Nyan.Core.Modules.Data.MicroEntityCompiledStatements')
  - [SqlAllFieldsQueryTemplate](#F-Nyan-Core-Modules-Data-MicroEntityCompiledStatements-SqlAllFieldsQueryTemplate 'Nyan.Core.Modules.Data.MicroEntityCompiledStatements.SqlAllFieldsQueryTemplate')
  - [SqlCustomSelectQueryTemplate](#F-Nyan-Core-Modules-Data-MicroEntityCompiledStatements-SqlCustomSelectQueryTemplate 'Nyan.Core.Modules.Data.MicroEntityCompiledStatements.SqlCustomSelectQueryTemplate')
- [MicroEntitySetupAttribute](#T-Nyan-Core-Modules-Data-MicroEntitySetupAttribute 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute')
  - [CredentialCypherKeys](#F-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-CredentialCypherKeys 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.CredentialCypherKeys')
  - [AutoGenerateMissingSchema](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-AutoGenerateMissingSchema 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.AutoGenerateMissingSchema')
  - [ConnectionBundleType](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-ConnectionBundleType 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.ConnectionBundleType')
  - [ForceMapUse](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-ForceMapUse 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.ForceMapUse')
  - [IgnoreDataOnMaintenance](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IgnoreDataOnMaintenance 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.IgnoreDataOnMaintenance')
  - [IsInsertableIdentifier](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IsInsertableIdentifier 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.IsInsertableIdentifier')
  - [IsReadOnly](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IsReadOnly 'Nyan.Core.Modules.Data.MicroEntitySetupAttribute.IsReadOnly')
- [NotNullAttribute](#T-Nyan-Core-Modules-Data-NotNullAttribute 'Nyan.Core.Modules.Data.NotNullAttribute')
- [ShortGuid](#T-Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid')
  - [#ctor(value)](#M-Nyan-Core-Factories-ShortGuid-#ctor-System-String- 'Nyan.Core.Factories.ShortGuid.#ctor(System.String)')
  - [#ctor(guid)](#M-Nyan-Core-Factories-ShortGuid-#ctor-System-Guid- 'Nyan.Core.Factories.ShortGuid.#ctor(System.Guid)')
  - [Empty](#F-Nyan-Core-Factories-ShortGuid-Empty 'Nyan.Core.Factories.ShortGuid.Empty')
  - [Guid](#P-Nyan-Core-Factories-ShortGuid-Guid 'Nyan.Core.Factories.ShortGuid.Guid')
  - [Value](#P-Nyan-Core-Factories-ShortGuid-Value 'Nyan.Core.Factories.ShortGuid.Value')
  - [Decode(value)](#M-Nyan-Core-Factories-ShortGuid-Decode-System-String- 'Nyan.Core.Factories.ShortGuid.Decode(System.String)')
  - [Encode(value)](#M-Nyan-Core-Factories-ShortGuid-Encode-System-String- 'Nyan.Core.Factories.ShortGuid.Encode(System.String)')
  - [Encode(guid)](#M-Nyan-Core-Factories-ShortGuid-Encode-System-Guid- 'Nyan.Core.Factories.ShortGuid.Encode(System.Guid)')
  - [Equals(obj)](#M-Nyan-Core-Factories-ShortGuid-Equals-System-Object- 'Nyan.Core.Factories.ShortGuid.Equals(System.Object)')
  - [GetHashCode()](#M-Nyan-Core-Factories-ShortGuid-GetHashCode 'Nyan.Core.Factories.ShortGuid.GetHashCode')
  - [NewGuid()](#M-Nyan-Core-Factories-ShortGuid-NewGuid 'Nyan.Core.Factories.ShortGuid.NewGuid')
  - [op_Equality(x,y)](#M-Nyan-Core-Factories-ShortGuid-op_Equality-Nyan-Core-Factories-ShortGuid,Nyan-Core-Factories-ShortGuid- 'Nyan.Core.Factories.ShortGuid.op_Equality(Nyan.Core.Factories.ShortGuid,Nyan.Core.Factories.ShortGuid)')
  - [op_Implicit(shortGuid)](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-Nyan-Core-Factories-ShortGuid-~System-String 'Nyan.Core.Factories.ShortGuid.op_Implicit(Nyan.Core.Factories.ShortGuid)~System.String')
  - [op_Implicit(shortGuid)](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-Nyan-Core-Factories-ShortGuid-~System-Guid 'Nyan.Core.Factories.ShortGuid.op_Implicit(Nyan.Core.Factories.ShortGuid)~System.Guid')
  - [op_Implicit(shortGuid)](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-System-String-~Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid.op_Implicit(System.String)~Nyan.Core.Factories.ShortGuid')
  - [op_Implicit(guid)](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-System-Guid-~Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid.op_Implicit(System.Guid)~Nyan.Core.Factories.ShortGuid')
  - [op_Inequality(x,y)](#M-Nyan-Core-Factories-ShortGuid-op_Inequality-Nyan-Core-Factories-ShortGuid,Nyan-Core-Factories-ShortGuid- 'Nyan.Core.Factories.ShortGuid.op_Inequality(Nyan.Core.Factories.ShortGuid,Nyan.Core.Factories.ShortGuid)')
  - [ToString()](#M-Nyan-Core-Factories-ShortGuid-ToString 'Nyan.Core.Factories.ShortGuid.ToString')

<a name='assembly'></a>
# Nyan.Core [#](#assembly 'Go To Here') [=](#contents 'Back To Contents')

<a name='T-Nyan-Core-Modules-Data-CanBeNullAttribute'></a>
## CanBeNullAttribute [#](#T-Nyan-Core-Modules-Data-CanBeNullAttribute 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Core.Modules.Data

##### Summary

Indicates that the value of the marked element could be `null` sometimes, so the check for `null` is necessary before its usage

##### Example

```
[CanBeNull] public object Test() { return null; }
            public void UseTest() {
              var p = Test();
              var s = p.ToString(); // Warning: Possible 'System.NullReferenceException'
            }
```

<a name='T-Nyan-Core-Modules-Data-MicroEntity`1'></a>
## MicroEntity\`1 [#](#T-Nyan-Core-Modules-Data-MicroEntity`1 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Core.Modules.Data

##### Summary

Lightweight, tight-coupled (1x1) Basic ORM Dapper wrapper. Provides static and instanced methods to load, update, save and delete records from the database.

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The data class that inherits from Entity. |

##### Example

Class DataLayer: Entity/

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-Get-System-String-'></a>
### Get(identifier) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-Get-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets an object instance of T, using the identifier to search the Primary Key.

##### Returns

An object instance if the ID exists, or NULL otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| identifier | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The identifier. |

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-Get-System-Collections-Generic-List{System-String}-'></a>
### Get(identifiers) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-Get-System-Collections-Generic-List{System-String}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| identifiers | [System.Collections.Generic.List{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.List 'System.Collections.Generic.List{System.String}') |  |

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-Get'></a>
### Get() `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-Get 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Get all entity entries.

##### Returns

An enumeration with all the entries from database.

##### Parameters

This method has no parameters.

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-GetFromDatabase-System-Object-'></a>
### GetFromDatabase(identifier) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-GetFromDatabase-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Forces entity lookup in database, skipping cache.

##### Returns

An object instance if the ID exists, or NULL otherwise.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| identifier | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The identifier. |

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveExpression-System-Linq-Expressions-Expression-'></a>
### ResolveExpression(expression) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveExpression-System-Linq-Expressions-Expression- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Tries to resolve an expression.

##### Returns

A value used to compose a search query.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| expression | [System.Linq.Expressions.Expression](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression') | An expression. |

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveMemberExpression-System-Linq-Expressions-MemberExpression-'></a>
### ResolveMemberExpression(member) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveMemberExpression-System-Linq-Expressions-MemberExpression- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary



##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| member | [System.Linq.Expressions.MemberExpression](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.MemberExpression 'System.Linq.Expressions.MemberExpression') |  |

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveNodeType-System-Linq-Expressions-ExpressionType,System-Object,System-Object-'></a>
### ResolveNodeType(nodeType,leftValue,rightValue) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-ResolveNodeType-System-Linq-Expressions-ExpressionType,System-Object,System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Resolves an expression based on expression type, left and right values.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| nodeType | [System.Linq.Expressions.ExpressionType](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.ExpressionType 'System.Linq.Expressions.ExpressionType') | The ExpressionType of the node. |
| leftValue | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The left value. Can be a value or enumeration. |
| rightValue | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The right value. Can be a value or enumeration. |

<a name='M-Nyan-Core-Modules-Data-MicroEntity`1-Where-System-Linq-Expressions-Expression{System-Func{`0,System-Boolean}}-'></a>
### Where(predicate) `method` [#](#M-Nyan-Core-Modules-Data-MicroEntity`1-Where-System-Linq-Expressions-Expression{System-Func{`0,System-Boolean}}- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Search for a condition in database.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Linq.Expressions.Expression{System.Func{\`0,System.Boolean}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{`0,System.Boolean}}') | A lambda expression. |

<a name='T-Nyan-Core-Modules-Data-MicroEntityCompiledStatements'></a>
## MicroEntityCompiledStatements [#](#T-Nyan-Core-Modules-Data-MicroEntityCompiledStatements 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Core.Modules.Data

<a name='F-Nyan-Core-Modules-Data-MicroEntityCompiledStatements-SqlAllFieldsQueryTemplate'></a>
### SqlAllFieldsQueryTemplate `constants` [#](#F-Nyan-Core-Modules-Data-MicroEntityCompiledStatements-SqlAllFieldsQueryTemplate 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The SQL query template for queries returning all fields. Format: SELECT * FROM [UserName.][TableName] WHERE ({0})

<a name='F-Nyan-Core-Modules-Data-MicroEntityCompiledStatements-SqlCustomSelectQueryTemplate'></a>
### SqlCustomSelectQueryTemplate `constants` [#](#F-Nyan-Core-Modules-Data-MicroEntityCompiledStatements-SqlCustomSelectQueryTemplate 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

The SQL query template for queries with custom SELECT clause. Format: SELECT {0} FROM [UserName.][TableName] WHERE ({1})

<a name='T-Nyan-Core-Modules-Data-MicroEntitySetupAttribute'></a>
## MicroEntitySetupAttribute [#](#T-Nyan-Core-Modules-Data-MicroEntitySetupAttribute 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Core.Modules.Data

<a name='F-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-CredentialCypherKeys'></a>
### CredentialCypherKeys `constants` [#](#F-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-CredentialCypherKeys 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set, specifies distinct encrypted username/passwords per environment.

<a name='P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-AutoGenerateMissingSchema'></a>
### AutoGenerateMissingSchema `property` [#](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-AutoGenerateMissingSchema 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set, allows a basic corresponding schema to be created on the database, based on the current class' properties.

<a name='P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-ConnectionBundleType'></a>
### ConnectionBundleType `property` [#](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-ConnectionBundleType 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set, it supersedes the individual AdapterType and ConnectionCypherKey settings, including environment-dependent values.

<a name='P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-ForceMapUse'></a>
### ForceMapUse `property` [#](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-ForceMapUse 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Force columns to be remapped to oracle dynamic parameters each time the record is saved. This is useful for columns that are likely to be lengthy varchars (> 2000 characters long).

<a name='P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IgnoreDataOnMaintenance'></a>
### IgnoreDataOnMaintenance `property` [#](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IgnoreDataOnMaintenance 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether import/export maintenance procedures should ignore physically stored data.

<a name='P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IsInsertableIdentifier'></a>
### IsInsertableIdentifier `property` [#](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IsInsertableIdentifier 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Indicates whether the record identifier is insertable or not.

<a name='P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IsReadOnly'></a>
### IsReadOnly `property` [#](#P-Nyan-Core-Modules-Data-MicroEntitySetupAttribute-IsReadOnly 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

When set, marks the entity as read-only. Schema creation and change methods (Delete, Save and Insert) will fail if called.

<a name='T-Nyan-Core-Modules-Data-NotNullAttribute'></a>
## NotNullAttribute [#](#T-Nyan-Core-Modules-Data-NotNullAttribute 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Core.Modules.Data

##### Summary

Indicates that the value of the marked element could never be `null`

##### Example

```
[NotNull] public object Foo() {
              return null; // Warning: Possible 'null' assignment
            }
```

<a name='T-Nyan-Core-Factories-ShortGuid'></a>
## ShortGuid [#](#T-Nyan-Core-Factories-ShortGuid 'Go To Here') [=](#contents 'Back To Contents')

##### Namespace

Nyan.Core.Factories

<a name='M-Nyan-Core-Factories-ShortGuid-#ctor-System-String-'></a>
### #ctor(value) `constructor` [#](#M-Nyan-Core-Factories-ShortGuid-#ctor-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a ShortGuid from a base64 encoded string

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The encoded guid as a base64 string |

<a name='M-Nyan-Core-Factories-ShortGuid-#ctor-System-Guid-'></a>
### #ctor(guid) `constructor` [#](#M-Nyan-Core-Factories-ShortGuid-#ctor-System-Guid- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a ShortGuid from a Guid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| guid | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The Guid to encode |

<a name='F-Nyan-Core-Factories-ShortGuid-Empty'></a>
### Empty `constants` [#](#F-Nyan-Core-Factories-ShortGuid-Empty 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

A read-only instance of the ShortGuid class whose value is guaranteed to be all zeroes.

<a name='P-Nyan-Core-Factories-ShortGuid-Guid'></a>
### Guid `property` [#](#P-Nyan-Core-Factories-ShortGuid-Guid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets/sets the underlying Guid

<a name='P-Nyan-Core-Factories-ShortGuid-Value'></a>
### Value `property` [#](#P-Nyan-Core-Factories-ShortGuid-Value 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Gets/sets the underlying base64 encoded string

<a name='M-Nyan-Core-Factories-ShortGuid-Decode-System-String-'></a>
### Decode(value) `method` [#](#M-Nyan-Core-Factories-ShortGuid-Decode-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Decodes the given base64 string

##### Returns

A new Guid

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The base64 encoded string of a Guid |

<a name='M-Nyan-Core-Factories-ShortGuid-Encode-System-String-'></a>
### Encode(value) `method` [#](#M-Nyan-Core-Factories-ShortGuid-Encode-System-String- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Creates a new instance of a Guid using the string value, then returns the base64 encoded version of the Guid.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | An actual Guid string (i.e. not a ShortGuid) |

<a name='M-Nyan-Core-Factories-ShortGuid-Encode-System-Guid-'></a>
### Encode(guid) `method` [#](#M-Nyan-Core-Factories-ShortGuid-Encode-System-Guid- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Encodes the given Guid as a base64 string that is 22 characters long.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| guid | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The Guid to encode |

<a name='M-Nyan-Core-Factories-ShortGuid-Equals-System-Object-'></a>
### Equals(obj) `method` [#](#M-Nyan-Core-Factories-ShortGuid-Equals-System-Object- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns a value indicating whether this instance and a specified Object represent the same type and value.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to compare |

<a name='M-Nyan-Core-Factories-ShortGuid-GetHashCode'></a>
### GetHashCode() `method` [#](#M-Nyan-Core-Factories-ShortGuid-GetHashCode 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns the HashCode for underlying Guid.

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Nyan-Core-Factories-ShortGuid-NewGuid'></a>
### NewGuid() `method` [#](#M-Nyan-Core-Factories-ShortGuid-NewGuid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Initialises a new instance of the ShortGuid class

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Nyan-Core-Factories-ShortGuid-op_Equality-Nyan-Core-Factories-ShortGuid,Nyan-Core-Factories-ShortGuid-'></a>
### op_Equality(x,y) `method` [#](#M-Nyan-Core-Factories-ShortGuid-op_Equality-Nyan-Core-Factories-ShortGuid,Nyan-Core-Factories-ShortGuid- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Determines if both ShortGuids have the same underlying Guid value.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| x | [Nyan.Core.Factories.ShortGuid](#T-Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid') |  |
| y | [Nyan.Core.Factories.ShortGuid](#T-Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid') |  |

<a name='M-Nyan-Core-Factories-ShortGuid-op_Implicit-Nyan-Core-Factories-ShortGuid-~System-String'></a>
### op_Implicit(shortGuid) `method` [#](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-Nyan-Core-Factories-ShortGuid-~System-String 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Implicitly converts the ShortGuid to it's string equivilent

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shortGuid | [Nyan.Core.Factories.ShortGuid)~System.String](#T-Nyan-Core-Factories-ShortGuid-~System-String 'Nyan.Core.Factories.ShortGuid)~System.String') |  |

<a name='M-Nyan-Core-Factories-ShortGuid-op_Implicit-Nyan-Core-Factories-ShortGuid-~System-Guid'></a>
### op_Implicit(shortGuid) `method` [#](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-Nyan-Core-Factories-ShortGuid-~System-Guid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Implicitly converts the ShortGuid to it's Guid equivalent

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shortGuid | [Nyan.Core.Factories.ShortGuid)~System.Guid](#T-Nyan-Core-Factories-ShortGuid-~System-Guid 'Nyan.Core.Factories.ShortGuid)~System.Guid') |  |

<a name='M-Nyan-Core-Factories-ShortGuid-op_Implicit-System-String-~Nyan-Core-Factories-ShortGuid'></a>
### op_Implicit(shortGuid) `method` [#](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-System-String-~Nyan-Core-Factories-ShortGuid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Implicitly converts the string to a ShortGuid

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| shortGuid | [System.String)~Nyan.Core.Factories.ShortGuid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String)~Nyan.Core.Factories.ShortGuid 'System.String)~Nyan.Core.Factories.ShortGuid') |  |

<a name='M-Nyan-Core-Factories-ShortGuid-op_Implicit-System-Guid-~Nyan-Core-Factories-ShortGuid'></a>
### op_Implicit(guid) `method` [#](#M-Nyan-Core-Factories-ShortGuid-op_Implicit-System-Guid-~Nyan-Core-Factories-ShortGuid 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Implicitly converts the Guid to a ShortGuid

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| guid | [System.Guid)~Nyan.Core.Factories.ShortGuid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid)~Nyan.Core.Factories.ShortGuid 'System.Guid)~Nyan.Core.Factories.ShortGuid') |  |

<a name='M-Nyan-Core-Factories-ShortGuid-op_Inequality-Nyan-Core-Factories-ShortGuid,Nyan-Core-Factories-ShortGuid-'></a>
### op_Inequality(x,y) `method` [#](#M-Nyan-Core-Factories-ShortGuid-op_Inequality-Nyan-Core-Factories-ShortGuid,Nyan-Core-Factories-ShortGuid- 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Determines if both ShortGuids do not have the same underlying Guid value.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| x | [Nyan.Core.Factories.ShortGuid](#T-Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid') |  |
| y | [Nyan.Core.Factories.ShortGuid](#T-Nyan-Core-Factories-ShortGuid 'Nyan.Core.Factories.ShortGuid') |  |

<a name='M-Nyan-Core-Factories-ShortGuid-ToString'></a>
### ToString() `method` [#](#M-Nyan-Core-Factories-ShortGuid-ToString 'Go To Here') [=](#contents 'Back To Contents')

##### Summary

Returns the base64 encoded guid as a string

##### Returns



##### Parameters

This method has no parameters.
