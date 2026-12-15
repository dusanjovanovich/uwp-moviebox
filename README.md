# MovieBox

A Universal Windows Platform app from 2018 for organizing a personal movie and TV series collection. You add a movie by title, and the app fetches its poster, cast, crew and other metadata from The Movie Database (TMDB). It stores everything in a Neo4j graph and can play the file if you have it on disk. The graph makes it easy to filter by actor, director and genre, and the app also suggests popular titles you don't own yet.

![Movie collection with the details panel](docs/images/movies.png)

## Features

- A grid of all movies, with details for the selected one, filters by actor, director and genre, and alphabetical sorting.
- Add a movie by title. **Find metadata** pulls everything from TMDB, and you can link the local video file.
- Import a whole folder: every video file in it becomes a candidate, and you choose which ones to fetch and add.
- Edit a movie's file path or refresh its metadata, and remove movies.
- Built-in playback with full-screen mode for movies that have a file path.
- TV series organized by season, with the same add, modify and remove actions.
- An explore page with ten suggestions taken from TMDB's top-rated and popular lists, skipping anything already in your collection. You can add them one at a time or several at once.
- A detailed view with range filters for year and runtime, combined with actor, director and genre lists.
- A search box on every page, with suggestions as you type.

| Detailed view | Series | Explore |
|---|---|---|
| ![Detailed view with filters](docs/images/detailed.png) | ![TV series by season](docs/images/series.png) | ![Suggested movies](docs/images/explore.png) |

## How it works

```
 +--------------------------+         +----------------------+
 | MovieBox (UWP, C#/XAML)  |  HTTP   | TMDB API             |
 | pages: Movies, Series,   | ------> | search, details,     |
 | Explore, Detailed, ...   |         | credits, top rated,  |
 +------------+-------------+         | popular              |
              |                       +----------------------+
              | Neo4jClient (Cypher over HTTP)
              v
 +--------------------------+
 | Neo4j  localhost:7474    |
 +--------------------------+
```

### Graph model

```
 (Actor)-[:ACTS_IN]->(Movie)<-[:DIRECTED]-(Director)
                       |   ^
              [:IS_GENRE]  [:WROTE]
                       v   |
                   (Genre) (Writer)

 (TVShowCreator)-[:CREATED]->(TVShow)-[:BELONGS]->(Network)
                               |   |
                      [:IS_GENRE]  [:HAS]
                               v   v
                         (Genre)  (Season)
```

A `Movie` node stores the title, original title, overview, year, release date, runtime, popularity, vote average and count, poster and backdrop paths, and the local file `Path`. A `TVShow` node stores similar fields plus the number of seasons and episodes, air dates and the homepage.

| Movie graph | Series graph |
|---|---|
| ![Movie nodes in Neo4j](docs/images/graph.png) | ![TV show nodes in Neo4j](docs/images/series-graph.png) |

All database access goes through [`NeoController/NeoSingleton.cs`](MovieBox/NeoController/NeoSingleton.cs). It has methods like `_addMovie`, `_removeMovie`, `_readAll`, `_addSeason` and `_readByMeta`. The detailed view's filter is a single Cypher query:

```csharp
_instance.Cypher
    .Match("(movie:Movie)<-[ACTS_IN]-(actor:Actor)")
    .Match("(movie:Movie)<-[DIRECTED]-(director:Director)")
    .Match("(movie:Movie)-[IS_GENRE]->(genre:Genre)")
    .Where((NeoMovie movie) => movie.Runtime >= runtimeLow)
    .AndWhere((NeoMovie movie) => movie.Runtime <= runtimeHigh)
    .AndWhere((NeoMovie movie) => movie.Year >= yearLow)
    .AndWhere((NeoMovie movie) => movie.Year <= yearHigh)
    .AndWhere("actor.Name in {actorsList}")
    .AndWhere("genre.Name in {genresList}")
    .AndWhere("director.Name in {directorsList}")
    .WithParams(new { actorsList, genresList, directorsList })
    .ReturnDistinct(movie => movie.As<NeoMovie>())
    .Results;
```

## Getting started

1. **Neo4j.** Install Neo4j 3.x and start it with `neo4j console`. The app connects to `http://localhost:7474/db/data` as `neo4j` / `admin`. To use different credentials, change them in `NeoSingleton.cs`.
2. **TMDB.** Get a free API key from [themoviedb.org](https://www.themoviedb.org/settings/api) and replace `YOUR_TMDB_API_KEY` in the pages that call `MovieDbFactory.RegisterSettings`: `AddMovie`, `AddSeason`, `BrowseMovies`, `ExplorePage` and `ModifyMovie`.
3. **Build.** Open `MovieBox.sln` in Visual Studio with the UWP workload (Windows 10, minimum version 10.0.10586) and run it. NuGet restores Neo4jClient, TheMovieDbWrapper and the Windows Community Toolkit.

<details>
<summary>More screenshots</summary>

| | |
|---|---|
| ![Adding a movie](docs/images/add.png) | ![Adding a season](docs/images/addSeason.png) |
| ![Importing a folder](docs/images/browse.png) | ![Filtering by genre](docs/images/filter.png) |
| ![Search suggestions](docs/images/search.png) | |

</details>

## License

MIT, see [LICENSE](LICENSE).
