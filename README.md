# TechDirect

A Blazor storefront for browsing devices and building a shopping cart. Built with .NET 8, ASP.NET Core Identity, Entity Framework Core and SQL Server.

## Walkthrough

Start at /, browse the featured selection and add an item. Check the confirmation and open /cart to inspect the selection. Follow Browse catalogue to /catalogue.

## Run locally

Install the .NET 8 SDK and SQL Server LocalDB on Windows. From the repository root, use PowerShell with a fresh development database.

```powershell
cd TechDirect-main/TechDirect
dotnet restore
dotnet build --no-restore
dotnet tool install --global dotnet-ef --version 8.0.22
$env:ConnectionStrings__DefaultConnection = 'Server=(localdb)\MSSQLLocalDB;Database=TechDirectDemo;Trusted_Connection=True;TrustServerCertificate=True'
dotnet ef database update
dotnet run
```

Skip the tool installation if EF Core CLI 8 is already installed. Open the URL printed by the application. Startup invokes the product seeder. Review the identity seed configuration before running outside local development.

## Check the experience

- At phone width, expand navigation and follow the catalogue link.
- Tab from the primary link to a product and add it with the keyboard.
- Verify cart contents and prices against the selected product.

