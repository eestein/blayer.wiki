## Constructors

### `AppContext(RepositoryConfiguration config)`
* Creates a new context using repositories from the informed configuration. This should be the most common use case.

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