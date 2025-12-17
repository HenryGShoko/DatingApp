# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Run Commands

```bash
# Build the project
dotnet build

# Run the API (development mode)
dotnet run --project API

# Run with specific configuration
dotnet build --configuration Release
```

The API runs on `https://localhost:5001` in development mode.

## Architecture

This is an ASP.NET Core 10.0 Web API for a dating application using the minimal hosting model.

**Project Structure:**
- `DatingApp.sln` - Visual Studio solution file
- `API/` - Main Web API project
  - `Controllers/` - REST API controllers
  - `Entities/` - Domain models (e.g., `AppUser`)
  - `Program.cs` - Application entry point with minimal hosting configuration

**Framework Configuration:**
- .NET 10.0 with C# 13+
- Nullable reference types enabled
- Implicit usings enabled (common ASP.NET Core namespaces auto-imported)
- OpenAPI support included via `Microsoft.AspNetCore.OpenApi`

**Current State:** Early development phase with scaffolding. The `AppUser` entity exists with `Id` (Guid), `DisplayName`, and `Email` properties.
