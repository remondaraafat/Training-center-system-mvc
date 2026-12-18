# 🏫 Training Center Management (ASP.NET Core MVC)

An ASP.NET Core MVC app for a training center: manage **departments, courses, instructors and trainees**, and view trainee course results.

> ITI lab project.

## ✨ Features

- Courses: list and add, linked to departments
- Instructors: list, details and add, with department and course dropdowns (view models)
- Trainees and their course results (`CrsResult`)
- **Custom validation attributes**: `[Unique]` (checks the database for duplicates) and `[UnderDegree]`
- **Repository pattern** with interfaces (`ICourseRepository`, `IDepartmentRepository`) registered in DI
- Shared layouts and partial views (`_MainLayout`, `_navBar`), client-side validation
- Session state demo (`TestController`)

## 🛠 Tech Stack

`.NET 8` · `ASP.NET Core MVC` · `Entity Framework Core` · `SQL Server` · `Razor` · `Bootstrap`

## 🚀 Run

```bash
git clone https://github.com/remondaraafat/Training-center-system-mvc.git
cd Training-center-system-mvc/lab2
dotnet ef database update
dotnet run
```

The connection string `ConnectionStrings:cs` in `appsettings.json` targets a local SQL Server.
