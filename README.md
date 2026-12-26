# MyBlog | Publishing Platform

**ASP.NET Core MVC · Entity Framework Core · C#**

A blogging application showcasing editorial browsing, posts and tags, user accounts, media and email-related workflows.

## Explore the code

| Area | Source |
| --- | --- |
| Request handling | [Controllers](MyBlogApp.Web/Controllers) |
| Domain and view models | [Models](MyBlogApp.Web/Models) |
| Persistence | [Data](MyBlogApp.Web/Data) |
| Database evolution | [Migrations](MyBlogApp.Web/Migrations) |
| Server-rendered interface | [Views](MyBlogApp.Web/Views) |

## Local development

Use the SDK specified in [the project file](MyBlogApp.Web/MyBlogApp.Web.csproj). Configure a disposable development database and any optional email or external integrations through local secrets.

```bash
dotnet restore MyBlogApp.Web.sln
dotnet build MyBlogApp.Web.sln
dotnet run --project MyBlogApp.Web/MyBlogApp.Web.csproj
```

## What to review

Follow the post and tag administration workflows, then inspect the public blog views. Verify authorization, upload validation and email configuration before deployment. Use synthetic data for demos.
