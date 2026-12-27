# Movie database web application

A full-stack web app for browsing movies, series and the people behind them. Users can search titles and people, browse by genre, create an account, rate titles and save bookmarks.

Built in a team of three for the Complex IT Systems course in the Computer Science master's programme at Roskilde University, autumn 2025.

## Features

- Search for titles and people from one search bar
- Browse titles, people and genres, with pagination
- Pages for each title, person and genre
- Registration and login with JSON Web Tokens
- Ratings and bookmarks for logged-in users
- Photos of people from The Movie Database (TMDB)
- Light and dark mode

## Built with

| Part | Technology |
| --- | --- |
| Front end | React 19, React Router, React Bootstrap, Vite |
| API | C#, ASP.NET Core (.NET 9), Mapster |
| Data access | Entity Framework Core with Npgsql |
| Database | PostgreSQL |

## Project structure

```
EntityFramework/   Models, database context and data services
WebLayer/          REST API: controllers, DTOs, mappings and authentication
Frontend/          React app: pages, components, hooks and API calls
```

The SQL scripts that build the database are in a separate repository, [IT-Complex-Systems](https://github.com/4l3ks22/IT-Complex-Systems/tree/main/build_database).

## Getting started

You need the .NET 9 SDK, Node.js and PostgreSQL.

### 1. Database

The scripts expect the IMDb source tables (`title_basics`, `title_akas`, `title_ratings`, `title_crew`, `title_episode`, `title_principals`, `name_basics`), plus `wi` and `omdb_data`. These tables are not included. With them in place, run the scripts in this order:

1. `B2_build_movie_db.sql`
2. `C2_build_framework_db.sql`
3. `D1_functionality.sql`

### 2. API settings

Create `WebLayer/appsettings.json`. Git ignores this file, so your password and key stay on your machine.

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=YOUR_DATABASE;Username=YOUR_USER;Password=YOUR_PASSWORD"
  },
  "Jwt": {
    "Key": "A_RANDOM_SECRET_OF_AT_LEAST_32_CHARACTERS",
    "Issuer": "YOUR_ISSUER",
    "Audience": "YOUR_AUDIENCE"
  }
}
```

### 3. Start the API

The front end expects the API on port 5000.

```bash
dotnet run --project WebLayer --urls http://localhost:5000
```

### 4. Start the front end

```bash
cd Frontend
npm install
npm run dev
```

Open the address that Vite prints, normally `http://localhost:5173`.

## Main API routes

| Route | Methods | Purpose |
| --- | --- | --- |
| `/api/titles` | GET | List titles, get one title, search by name |
| `/api/persons` | GET | List people, get one person, search by name |
| `/api/genres` | GET | List genres and the titles in a genre |
| `/api/episodes` | GET | List episodes, get one episode |
| `/api/versions/{titleId}` | GET | Versions of a title |
| `/api/users` | GET, POST, PUT, DELETE | Manage accounts |
| `/api/users/login` | POST | Log in and get a token |
| `/api/ratings` | GET, POST | Read and add ratings (token required) |
| `/api/bookmarks` | GET, POST, DELETE | Manage bookmarks |

Example requests are in `WebLayer/Tests.http`.

## Known limitations

- Deleting a user and changing bookmarks do not require a token yet.
- The API address is written directly in the front end code.
- There are no automated tests.

## Team

- [Alexander Kuba](https://github.com/4l3ks22): Entity Framework model, REST endpoints, token login, registration, front end structure and ratings
- Alin Gusanu: user creation, password hashing, pagination and bookmarks
- cesarorejuela: search, episodes, genres and TMDB photos

## License

Apache License 2.0. See [LICENSE](LICENSE).
