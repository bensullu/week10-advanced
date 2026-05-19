# MvcMovie

ASP.NET Core MVC application for managing a movie collection.

## Requirements

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

## How to Run

```bash
git clone https://github.com/bensullu/week10-advanced.git
cd week10-advanced
dotnet ef database update
dotnet run
```

If `dotnet ef` is not installed:

```bash
dotnet tool install --global dotnet-ef
```

The app will be available at the URL shown in the terminal (e.g. `http://localhost:5150`).

The database and seed data are created automatically on first run.
