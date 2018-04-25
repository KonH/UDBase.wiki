## `Config`

Common classes for IConfig
```csharp
public class UDBase.Controllers.ConfigSystem.Config

```

## `FsJsonBaseConfig`

Base fsJson config class for code reusage purposes
```csharp
public abstract class UDBase.Controllers.ConfigSystem.FsJsonBaseConfig
    : IConfig, ILogContext

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `ILog` | _log |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddNode(`Type` type, `String` name) |  | 
| `T` | GetNode() |  | 
| `void` | InitNodes(`List<ConfigItem>` nodes) |  | 
| `Boolean` | IsReady() |  | 
| `void` | LoadContent(`String` configContent) |  | 


## `FsJsonDataConfig`

Config fallback controller, which uses JSON file (located in Application.persistentDataPath) serialization via Fullserializer
```csharp
public class UDBase.Controllers.ConfigSystem.FsJsonDataConfig
    : FsJsonBaseConfig, IConfig, ILogContext

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsReady() |  | 


## `FsJsonNetworkConfig`

Config controller, which uses JSON file (located on remote web server), serialized via Fullserializer
```csharp
public class UDBase.Controllers.ConfigSystem.FsJsonNetworkConfig
    : FsJsonBaseConfig, IConfig, ILogContext, IInitializable

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | GetNode() |  | 
| `void` | Initialize() |  | 
| `Boolean` | IsReady() |  | 


## `FsJsonResourcesConfig`

Config controller, which uses JSON file (located in Resources) serialization via Fullserializer
```csharp
public class UDBase.Controllers.ConfigSystem.FsJsonResourcesConfig
    : FsJsonBaseConfig, IConfig, ILogContext

```

## `IConfig`

Using IConfig you can simple load data for your classes.  You need to define class inherited from IConfigSource and add it to settings, after it you can read data, defined in it.  One node per type is allowed.
```csharp
public interface UDBase.Controllers.ConfigSystem.IConfig

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | GetNode() |  | 
| `Boolean` | IsReady() | Is current config instance ready to use | 


## `IConfigSource`

Basic interface for config node.  Used only for ClassTypeReference filtering.
```csharp
public interface UDBase.Controllers.ConfigSystem.IConfigSource

```

