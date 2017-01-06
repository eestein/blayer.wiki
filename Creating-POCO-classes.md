1. Right-click your POCO project and select `Add > New Item`
1. Select Blayer and choose POCO
1. Name your POCO class

  ![](https://cloud.githubusercontent.com/assets/2049255/21119620/90360482-c0aa-11e6-9ed1-df4e9d589f89.png)

Once you've done that a new file is created with the name you provided and this code:

```csharp
using Blayer.Data;
using System.ComponentModel.DataAnnotations.Schema;

namespace Your.Namespace.Poco
{
    [Table("", Schema = "")]
    public class State : EntityBase
    {
        /// <summary>
        /// Id
        /// </summary>
        public int StateId { get; set; }
    }
}
```

The only thing you need to do now is add your table's name inside the `Table` parameter and set its schema using the `Schema` property. You can also add the fields that represent your table. The code would be something like this:

 ```csharp
using Blayer.Data;
using System.ComponentModel.DataAnnotations.Schema;

namespace Your.Namespace.Poco
{
    [Table("States", Schema = "MySchema")]
    public class State : EntityBase
    {
        /// <summary>
        /// Id
        /// </summary>
        public int StateId { get; set; }

        /// <summary>
        /// State's name
        /// </summary>
        public string Name { get; set; }

        /// <summary>
        /// Country ID
        /// </summary>
        public int CountryId { get; set; }

        /// <summary>
        /// Country
        /// </summary>
        [ForeignKey("CountryId")]
        public virtual Country Country { get; set; }
    }
}
```

With that we're done with this section.