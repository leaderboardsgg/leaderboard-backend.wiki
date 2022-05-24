This describes the steps you need for adding (and editing) classes in the project. We assume you're in `LeaderboardBackend/`, relative to project root.

Always remember to run `dotnet format --exclude Migrations style` and `dotnet format --exclude Migrations whitespace` before pushing commits. Alternatively, refer to our [style guide](Style-Guide).

## Todos

* Add stuff for tests

## Prereqs

We assume you're in `LeaderboardBackend`, relative to project root. Also, remember 

## Adding A Model

1. Create the model in `Models/Entities/`
1. Add a DbSet of the model in `Models/Entities/ApplicationContext.cs`
    * Add any default values, if needed, in `OnModelCreating`
1. Create a new migration with the `ef` CLI tool:
    ```bash
    dotnet ef migrations add -c ApplicationContext Create<ModelName>
    ```
    * This creates a file in `Migrations`
    * You can migrate locally with `dotnet ef database update -c ApplicationContext`

## Editing A Model

1. Make your changes
1. Create a new migration:
    ```bash
    dotnet ef migrations add -c ApplicationContext <ModelName>_<ChangeSummary>
    ```

## Adding A Controller

1. Create the controller in `Controllers/`

## Adding A Service

1. Create an interface for the service in `Services/`
1. Create its implementation in `Services/Impl/`
1. Add the service to `Program.cs`:
    ```cs
	// Program.cs

	// ...
	builder.Services.AddScoped<IJudgementService, JudgementService>();
    builder.Services.AddScoped<IRunService, RunService>();
	builder.Services.AddScoped<INewService, NewService>(); // The new service
	```
> This allows controllers to call services via dependency injection in the their constructors.