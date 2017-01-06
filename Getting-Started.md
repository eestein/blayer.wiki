# Project Structure

You only need one project to handle your domain interactions to work with `Blayer.Data`, but desirably you'd have the following structure:

Create 2 projects:

1. `Your.Namespace.Domain`
1. `Your.Namespace.Poco`

### Inside the domain project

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

This project should reference `Blayer.Data` and `Your.Namespace.Poco` (if you have that project).

### Inside the POCO project

Just your regular POCO classes

# Setting up

Copy the folders under `Blayer.Data/Templates` to:

`C:\Program Files (x86)\<your_vs_version>\Common7\IDE\ItemTemplates\CSharp\Blayer`

Example:

`C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\ItemTemplates\CSharp\Blayer`

This will allow you to use the code templates provided to be used with Blayer.

#### Optional, but very likely you'll need to do it, step

It's very likely VS won't just reload and show you the new templates, so you might need to:

1. Close all instances of Visual Studio.
1. Delete the `ItemTemplateCache` folder inside `C:\Program Files (x86)\<your_vs_version>\Common7\IDE`
1. On the Start menu, click Run, type cmd, and click OK.
1. At the command prompt, locate the directory that contains devenv.exe, and type devenv /installvstemplates.
1. Run devenv /setup.
1. Run Visual Studio.

# Creating POCO classes

1. Right-click your POCO project and select Add > New Item
1. Select Blayer and choose POCO
1. Name your POCO class

![](https://cloud.githubusercontent.com/assets/2049255/21119620/90360482-c0aa-11e6-9ed1-df4e9d589f89.png)