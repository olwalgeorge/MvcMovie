# Rodriguez Movies - ASP.NET Core MVC Application

This is a movie management web application built with ASP.NET Core MVC as part of the CSE 325 Week 2 assignment.

## Features Completed

### Core Tutorial Requirements ✅
- [x] Get Started - Basic MVC project structure
- [x] Add a controller - MoviesController with CRUD operations
- [x] Add a view - Movies views (Index, Create, Edit, Details, Delete)
- [x] Add a model - Movie model with validation attributes
- [x] Work with a database - Entity Framework Core with SQL Server LocalDB
- [x] Controller actions and views - Full CRUD functionality
- [x] Add search - Search by title and genre
- [x] Add a new field - All fields included (Title, ReleaseDate, Price, Genre, Rating)
- [x] Add validation - Data annotations for model validation
- [x] Exam Details and Delete - Detail and Delete views implemented

### Additional Requirements ✅
- [x] **App Title Change**: Changed from "Movie App" to "Rodriguez Movies"
- [x] **Sample Data**: Added 3+ personal favorite movies to seed data:
  - The Shawshank Redemption (1994) - Drama
  - Inception (2010) - Sci-Fi  
  - The Dark Knight (2008) - Action
- [x] **Movies List Title**: Changed from "Index" to "My Movies"
- [x] **Year Filtering**: Added ability to filter movies by release year or newer
- [x] **Improved Styling**: Enhanced form element padding and styling for better UX

## Technical Implementation

### Database
- Uses Entity Framework Core with SQL Server LocalDB
- Includes migrations for database schema management
- Seed data populates initial movie collection

### Search & Filtering
- Search by movie title (partial matches)
- Filter by genre (dropdown selection)
- Filter by release year (shows movies from specified year or newer)
- Combined filtering capabilities

### Styling
- Bootstrap-based responsive design
- Custom CSS for improved form element padding
- Professional search form layout with proper spacing
- Enhanced visual hierarchy

### Navigation
- Added "Movies" link to main navigation
- Easy access to movie management features

## Project Structure
```
MvcMovie/
├── Controllers/
│   ├── HomeController.cs
│   ├── HelloWorldController.cs
│   └── MoviesController.cs
├── Data/
│   └── MvcMovieContext.cs
├── Models/
│   ├── Movie.cs
│   ├── SeedData.cs
│   ├── MovieGenreViewModel.cs
│   └── ErrorViewModel.cs
├── Views/
│   ├── Home/
│   ├── Movies/
│   │   ├── Index.cshtml
│   │   ├── Create.cshtml
│   │   ├── Edit.cshtml
│   │   ├── Details.cshtml
│   │   └── Delete.cshtml
│   └── Shared/
└── wwwroot/
    └── css/
        └── site.css (enhanced with form styling)
```

## How to Run
1. Ensure .NET 8.0 SDK is installed
2. Navigate to the MvcMovie directory
3. Run `dotnet build` to build the project
4. Run `dotnet run` to start the application
5. Open browser to https://localhost:7042 or http://localhost:5042
6. Navigate to "Movies" to see the movie management features

## Git History
The project includes detailed commit history showing progression through each tutorial step and additional requirements implementation.

## Assignment Fulfillment
All requirements from the CSE 325 Week 2 assignment have been completed:
- Complete tutorial series ✅
- Personal name in app title ✅  
- Three favorite movies added ✅
- "My Movies" instead of "Index" ✅
- Year filtering functionality ✅
- Enhanced form styling with proper padding ✅
