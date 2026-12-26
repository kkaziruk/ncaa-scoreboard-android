![NCAA scoreboard: basketball scores on Android that survive a lost connection](docs/header.png)

# NCAA Scoreboard

An offline-first Android app for live college basketball scores. The connection can drop at any moment and the screen still shows the last known state. Pick a date, switch between the men's and women's games, and see live, final and upcoming scores.

Android coursework at the University of Notre Dame, 2026.

## Offline first

The screen never waits for the network. It watches the local database, and the network only writes to that database.

```
NCAA API ──► OkHttp + Gson ──► Room ──► Flow ──► ViewModel ──► Compose UI
                                ▲
              WorkManager ──────┘   every 15 minutes, when online
```

- **One source of truth.** [`ScoresRepository`](app/src/main/java/edu/nd/kkaziruk/hwapp/two/repo/ScoresRepository.kt) saves each response to Room. The UI observes a query, so it redraws when the data changes, whoever changed it.
- **Failure keeps the old scores.** If the phone is offline or a request fails, saved games stay on screen with a short notice.
- **Changing the date or league cancels the old query.** `flatMapLatest` drops the previous one, so a slow answer cannot appear under the wrong date.
- **Background sync.** A periodic worker refreshes today and yesterday for both leagues. Android allows periodic work every 15 minutes at most, so that is the interval.

## Stack

Kotlin, Jetpack Compose, Material 3, Room, WorkManager, Coroutines and Flow, OkHttp, Gson. Minimum Android 8.1 (API 27).

Scores come from [ncaa-api](https://github.com/henrygd/ncaa-api).

## Run

Open the folder in Android Studio and run the `app` configuration, or:

```bash
./gradlew installDebug
```

## Layout

```
network/   API calls and parsing
db/        Room entity, DAO and database
repo/      joins the two
sync/      the periodic worker and its schedule
ui/        Compose screen and ViewModel
```
