* [Constructor](https://github.com/eestein/blayer/wiki/AppContext-class#constructor)
* [GetRepository](https://github.com/eestein/blayer/wiki/AppContext-class#get-repository)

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