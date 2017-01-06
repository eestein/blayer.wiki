Additional steps are useful when we need to execute actions every time a record is created/modified/removed.
Let's say that for every User that is created we need to cryptograph the password, and set the creation date. This is how we would do it:

1. Right-click your AdditionalSteps folder inside the Domain project and select `Add > New Item`
1. Select Blayer and choose Additional Steps
1. Use the same name you used for the POCO class
 ![screen shot 2017-01-06 at 17 01 51](https://cloud.githubusercontent.com/assets/2049255/21729340/d9b5f6f4-d431-11e6-85cf-5b7d209ed1e0.png)

A file is created with a similar content to this one:

```csharp
using Blayer.Data;
using Your.Namespace.Poco;

namespace Your.Namespace.Domain.AdditionalSteps
{
    /// <summary>
    /// Additional steps to be executed for the entity User
    /// </summary>
    public class UserAdditionalSteps : IAdditionalStep
    {
        /// <summary>
        /// Execute additional steps for User
        /// </summary>
        /// <param name="state">Entity's current state</param>
        /// <param name="entityObject">Entity</param>
        /// <param name="originalEntity">Unmodified entity</param>
        public void Execute(System.Data.Entity.EntityState state, object entityObject, object originalEntity)
        {
            User entity = (User)entityObject;
            User dbEntity = originalEntity as User;
            AppContext ctx = entity.Context;

            switch (state)
            {
                    // If the entity was added (data creation)
                case System.Data.Entity.EntityState.Added:
                    {

                    }
                    break;
                    // If the entity was removed (data removal)
                case System.Data.Entity.EntityState.Deleted:
                    {

                    }
                    break;
                    // If the entity was updated (data update)
                case System.Data.Entity.EntityState.Modified:
                    {

                    }
                    break;
                default:
                    break;
            }
        }
    }
}
```

Then we add this code to the `case System.Data.Entity.EntityState.Added`:

```csharp
var pwd = Tools.GetEncryptedPassword(entity.Password);

entity.Password = pwd;
entity.CreationDate = DateTime.Now;
```

After that is done we need to go back to our repository class and tell it to use this additional step. Like this:

```csharp
using Blayer.Data;
using Your.Namespace.Poco;

namespace Your.Namespace.Domain.Repositories
{
    public class UserRepository : Repository<User>
    {
        public override IAdditionalStep GetAdditionalStep()
        {
            return new AdditionalSteps.UserAdditionalSteps();
        }
    }
}
```

That's it, now `Blayer.Data` knows about this customization.

Now every time we add a new record of type User the password will be encrypted and the property `CreationDate` will be set.