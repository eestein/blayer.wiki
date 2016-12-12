# Getting started

### Project Structure

You only need one project to handle your domain interactions to work with `Blayer.Data`, but desirably you'd have the following structure:

Create 2 projects:

1. `YourNamespace.Domain`
1. `YourNamespace.Poco`

#### Inside the domain project

Folders:

1. AdditionalSteps
2. ModelConfiguration
3. Notifications
4. Repositories
5. Validations

A file in the root of the project named `AppConfiguration` with the content:

```
namespace UserNamespace
{
    public class AppConfiguration : RepositoryConfiguration
    {
    }
}
```

This project should reference `Blayer.Data` and `YourNamespace.Poco` (if you have that project).