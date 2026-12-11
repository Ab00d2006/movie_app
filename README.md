# Movie App (Flutter, TMDB API)

A Flutter app that loads movie data from The Movie Database (TMDB) over its REST API and shows it in a browsable app with a poster carousel, a search screen, a details screen and a watch list. Nothing on the screen is hardcoded: the lists, posters, cast and reviews all come from network calls, and each screen has its own loading, loaded and failed state.

## Screenshots

<!-- Replace this line with real screenshots and delete the paragraph below it. Example:
<p>
  <img src="screenshots/home.png" width="240" alt="Home with carousel">
  <img src="screenshots/details.png" width="240" alt="Movie details">
  <img src="screenshots/search.png" width="240" alt="Search">
</p>
-->

Screenshots go here: home with the carousel, the details screen, search, and the watch list.

## Features

- Home screen with a poster carousel at the top and rows for now playing, popular, top rated and upcoming movies.
- Search screen that queries TMDB by title.
- Details screen that loads the movie, its reviews and its top 10 cast members in parallel and shows them together.
- Watch list screen with add and remove on a movie.
- Every request has a matching loading state and a failure state with a message and a retry, instead of a blank screen.
- Dark theme with a fixed palette (`#242A32` background, `#0296E5` accent) and a three-tab bottom bar: Home, Search, Watch list.
- Posters load from TMDB's image CDN at `w500`. A poster that fails to load, or a movie with no poster, gets a grey placeholder with a movie icon instead of a broken image.

## Tech stack

- Flutter and Dart (SDK `^3.12.2`)
- `dio` ^5.11.0 for the API layer
- `flutter_bloc` ^9.1.1, using Cubit
- `carousel_slider` ^5.1.2 for the poster carousel
- No backend of my own: the app talks to the TMDB v3 API directly

## How it is built

- **One Dio instance per feature, configured in one place.** `HomeCubit`, `DetailsCubit` and the `now_playing`, `popular`, `top_rated`, `upcoming` and `search` cubits each set the base URL, the bearer token and the `accept` header once in a `BaseOptions` block, so the request code stays short and every failure lands in the same `try/catch`.
- **Typed models.** JSON is parsed into Dart classes in `lib/models/` (`movie_model`, `movie_details_model`, `cast_model`, `review_model`, and one response model per endpoint). A field that changes shape fails in one place with a clear error instead of somewhere inside a widget.
- **One state per screen.** Each cubit emits `Loading`, `Success` or `Failure`, and the screen switches on that state. `DetailsCubit` uses `Future.wait` to fetch details, reviews and credits together and emits once, so the screen never renders half a page.
- **A readable error.** API errors are turned into a short message before they reach the UI, so the user reads something useful instead of a `DioException` dump.

## Project structure

```
lib/
  main.dart                App entry, WatchListCubit provider, theme
  cubits/                  home, details, search, watch_list, and one cubit per home row
  models/                  typed models for every endpoint response
  screens/
    splash_screen.dart     first screen
    main_screen.dart       bottom navigation: Home, Search, Watch list
    home_screen.dart       carousel plus the movie rows
    home_carousel.dart     the poster carousel
    movie_poster_card.dart poster card used across screens
    search_screen.dart     search field and results
    details_screen.dart    details, reviews and cast
    watch_list_screen.dart saved movies
assets/images/popcorn.png  the image the splash screen loads
```

## Run it

1. Create a free account on The Movie Database and copy an API read access token (Settings, then API).
2. Replace the token in the cubit files. It is currently written into each `BaseOptions` block in `lib/cubits/`: `home_cubit.dart`, `details_cubit.dart`, `search_cubit/search_cubit.dart`, `now_playing_cubit/`, `popular_cubit/`, `top_rated_cubit/` and `upcoming_cubit/`.
3. Run:

   ```
   flutter pub get
   flutter run
   ```

The token in this repo is my own read-only TMDB token, which is fine for running the app but should not be reused in a product. Move it to one constant or a `--dart-define` before you ship anything.

## What is not built yet

- The watch list is held in memory for the session (a static list inside `WatchListCubit`). It is not saved to the device, so it clears when the app closes.
- The splash screen asks for `assets/images/popcorn 1.png` and the repo has `assets/images/popcorn.png`, so the splash falls back to a plain icon. Renaming the file or the path fixes it.
- No pagination: each row loads page 1 only.
- No tests yet.
