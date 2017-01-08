* [Constructor](https://github.com/eestein/blayer/wiki/AppContext-class#constructor)
* [GetRepository](https://github.com/eestein/blayer/wiki/AppContext-class#getrepository)

## Constructor

### `AppContext(RepositoryConfiguration config, params IRepository[] repositories)`
* Creates a new context using repositories from the informed configuration. If `repositories` is informed, they are concatenated into the config ones.
 
***
**Usage:**

Repository configuration class:
```csharp
public class AppConfiguration : RepositoryConfiguration
{
    public StateRepository StateRepository;
    public CountryRepository CountryRepository;
    public CityRepository CityRepository;
}
```

Business logic layer:
```csharp
using (var ctx = new AppContext(new AppConfiguration()))
{
    return ctx.GetRepository<Country>().GetAll();
}
```

Using extra repositories:
```csharp
using (var ctx = new AppContext(new AppConfiguration(), new DistrictRepository()))
{
    return ctx.GetRepository<District>().GetAll();
}
```

## GetRepository

### `IRepository<T> GetRepository<T>()`
* Retrieves a repository representing the database entity of the informed type.

* `T : EntityBase` - Repository base class type
 
***
**Usage:**

```csharp

```

### `TReturn GetRepository<T, TReturn>()`
* Retrieves a repository casting to a specific type. Using it this way we're able to use repository specific methods.

* `T : EntityBase` - Repository base class type (your POCO class)
* `TReturn : Repository<T>` - Repository type
 
***
**Usage:**

```csharp

```