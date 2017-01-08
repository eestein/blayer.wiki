Here we'll see how to perform CRUD operations using the library.

* [Create](https://github.com/eestein/blayer/wiki/Performing-CRUD-operations#create)
* [Update](https://github.com/eestein/blayer/wiki/Performing-CRUD-operations#update)
* [Get](https://github.com/eestein/blayer/wiki/Performing-CRUD-operations#get)
* [Delete](https://github.com/eestein/blayer/wiki/Performing-CRUD-operations#delete)

## Create
We can add records to the database using a few different approaches:

```csharp
using (var ctx = new AppContext(new AppConfiguration()))
{
    public AccountViewModel Add(AccountViewModel data)
    {
        var account = ctx.Add(new Account
        {
            CreationDate = DateTime.Now,
            Name = data.Name
        });

        ctx.Save(false);

        return account.ToViewModel();
    }
}
```

The above code can also be written this way:

```csharp
using (var ctx = new AppContext(new AppConfiguration()))
{
    public AccountViewModel Add(AccountViewModel data)
    {
        var account = ctx.Add<Account>();

        account.CreationDate = DateTime.Now;
        account.Name = data.Name;

        ctx.Save(false);

        return account.ToViewModel();
    }
}
```

## Update
To update a record:

```csharp
public AccountViewModel Update(AccountViewModel data)
{
    using (var ctx = new AppContext(new AppConfiguration()))
    {
        var account = ctx.Update(new Account
        {
            AccountId = (int)data.Id,
            LastAction = DateTime.Now, // should be done using `IAdditionalStep`. Here only for learning purposes
            Name = data.Name,
            IsActive = LoggedUser.IsSuperAdmin() || data.IsActive
        }, data.ChangedProperties);
    }

    ctx.Save(false);

    return account.ToViewModel();
}
```

We inform the `Id` of the record being update, its new values and lastly the changed properties (`data.ChangedProperties`). The `string[] changedProperties` parameter is where we tell which properties we'd like the framework to update.


## Get

## Delete