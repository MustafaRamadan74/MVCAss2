# Gym Management System — ASP.NET Core MVC (Session 02 Assignment)

ASP.NET Core 9.0 MVC application built following the Session 02 Demo:
- **Entities & Inheritance**: `BaseEntity`, `GymUser`, `Member`, `Trainer`, `Plan`, `Membership`, `Session`, `Address` (Owned), and Enums (`Gender`, `Speciality`).
- **Fluent API Configurations**: Separate `IEntityTypeConfiguration<T>` classes under `Configurations/` with unique indexes, check constraints (Egyptian phone format, email pattern, plan duration 1–365, session capacity 1–25, `EndDate > StartDate`), default SQL values (`GETDATE()`), and `DeleteBehavior.Restrict`.
- **DbContext**: `GymDbContext` with `ApplyConfigurationsFromAssembly` and 5 `DbSet` tables (`Members`, `Trainers`, `Plans`, `Memberships`, `Sessions`).
- **Views & Layouts**: Shared `_Layout.cshtml`, `_ViewStart.cshtml`, `_ViewImports.cshtml`, Route Gym Template assets in `wwwroot/assets`, and dynamic `Plan/Index.cshtml` connected to `PlanController.Index()`.

## How to Run Locally

1. Open `GymManagementSystem.sln` in Visual Studio 2022 (or Rider).
2. Update the connection string in `Context/GymDbContext.cs` if your SQL Server instance name differs from `.`.
3. Open **Package Manager Console** and run:
   ```powershell
   Add-Migration InitialCreate
   Update-Database
   ```
4. Run the project (`F5`) and navigate to `/Plan` (or click **Plans** in the sidebar).
