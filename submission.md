# Mixtape Bug Hunt Submission

## AI Usage

I used Codex mainly to understand the overview of the codebase before I started fixing bugs. I asked it to explain the roles of `app.py`, `models.py`, the route files, and the service files. It helped me understand the main flow of the application: a route receives an HTTP request, a service handles the business logic, and SQLAlchemy models read or change the database. I also used it to trace the rating and playlist flows so I could write the codebase map.

During debugging, I first read the tests and relevant service functions myself. Then I asked Codex to explain smaller details that I was not sure about. For Issue #1, it explained that Python's `weekday()` returns 6 for Sunday. For Issue #4, it helped me compare `rate_song()` with `add_to_playlist()` and understand that the notification recipient should be the original song sharer, not the person rating the song. For Issue #5, it confirmed that the slice `songs[:-1]` removes the final list item.

I did not accept the explanations without checking them. I verified Issue #1 with the Sunday streak test, Issue #4 with Flask shell and an in-memory database check, and Issue #5 with the playlist tests. I also ran the complete test suite after the fixes. One incomplete result was Issue #3: the description suggested duplicate search results, but its existing test passed in my SQLAlchemy environment. I did not assume the AI explanation was enough, so I chose bugs that I could reproduce clearly. Codex also helped me organize my notes into the required root cause analysis format, but I checked the final descriptions against the actual code and test results.

## Milestone 1: Codebase Map

### Main Files

`app.py` is the starting point of the Flask application. It creates the Flask app, connects SQLAlchemy, and registers four blueprints for songs, playlists, users, and feeds. It also calls `db.create_all()` inside the application context, so the database tables are created from the definitions in `models.py`.

`models.py` is the design of the database. It defines seven SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, and `Notification`. It also defines three association tables: `friendships`, `song_tags`, and `playlist_entries`. The `playlist_entries` table is more than a simple join table because it also stores the song position, the user who added it, and the time it was added. Most models have a `to_dict()` method to change a database object into data that can be returned as JSON.

`seed_data.py` resets the database and adds sample data. It creates users, friendships, songs, tags, playlists, listening events, ratings, and notifications. Some sample records are made for special conditions, such as songs with multiple tags and listening events from different dates. This data helps us reproduce the reported bugs.

`requirements.txt` lists the Python packages needed by the project. The main packages are Flask, Flask-SQLAlchemy, SQLAlchemy, python-dotenv, and pytest.

### Routes

The files in `routes/` receive HTTP requests and return JSON responses. They read values from the URL, query parameters, or request body, check required input, and then call a service function.

- `routes/songs.py` handles song search, song details, ratings, and listening events.
- `routes/playlists.py` handles playlist creation, playlist details, getting playlist songs, and adding a song.
- `routes/users.py` handles user profiles, listening streaks, notifications, and marking notifications as read.
- `routes/feed.py` handles the friends-listening-now feed and the general activity feed.

### Services

The files in `services/` contain most of the application logic and database queries.

- `streak_service.py` records a listening event and updates a user's listening streak based on the last listening date.
- `feed_service.py` finds listening events from a user's friends. It can return one recent event for each friend or a larger activity feed.
- `search_service.py` searches songs by title or artist and includes their tags.
- `notification_service.py` creates and reads notifications. It also contains the logic for rating a song and adding a song to a playlist.
- `playlist_service.py` creates playlists and gets playlist information or ordered songs.

### Data Flow: User Rates a Song

When a user sends `POST /songs/<song_id>/rate`, the `rate()` function in `routes/songs.py` reads `user_id` and `score` from the JSON body. It checks that both values exist and calls `rate_song()` in `services/notification_service.py`.

The service checks that the score is between 1 and 5 and confirms that the song and user exist. Then it queries the `Rating` model to check whether the same user already rated the same song. If a rating exists, it updates the score. If not, it creates a new `Rating` record. The database has a unique constraint for the combination of `user_id` and `song_id`, so one user cannot have two rating records for the same song. Finally, the service commits the change and the route returns the rating as JSON with status 201.

In the starter code, this flow saved the rating but did not create a notification for the person who shared the song. This connected to Issue #4.

### Data Flow: Adding a Song to a Playlist

When a user sends `POST /playlists/<playlist_id>/songs`, `routes/playlists.py` reads `song_id` and `added_by` and calls `add_to_playlist()` in `notification_service.py`. The service finds the song, user, and playlist. If the song is not already in the playlist, it appends the song and commits the database change. If the person who added the song is different from the original sharer, it calls `create_notification()`. A new `Notification` record is saved for the original sharer.

### Patterns I Noticed

The project mainly follows three layers: routes receive the request, services perform the logic, and models describe or access the stored data. Routes are usually small and delegate work to services. Service functions raise `ValueError` when data is missing or invalid, and routes catch the error and change it into a JSON error response.

The application uses UUID strings as primary keys instead of integer IDs. It also uses association tables for many-to-many relationships. Business logic is mostly in `services/`, which is also where the five reported bugs are located. Because of this structure, I can begin from an endpoint, follow the service call, and then check which model or database query is involved.

## Milestone 2: Bug Reproduction

I chose Issues #1, #4, and #5. I reproduced each issue before changing the application code.

### Issue #1: Listening Streak Resets on Sunday

#### How I Reproduced It

I ran the existing Sunday streak test with this command:

```bash
pytest tests/test_streaks.py::test_streak_increments_on_sunday -v
```

The test creates a user who listens on Saturday and then listens again on Sunday. These are consecutive days, so the expected streak is 2. However, the actual streak was still 1 and the test failed.

```text
Expected streak: 2
Actual streak:   1
```

This result reproduces the reported Sunday-only problem.

### Issue #4: No Notification After Rating a Song

#### How I Reproduced It

I opened the Flask shell and selected a song and a user who was not the original sharer. I counted the sharer's notifications, rated the song as the other user, and counted the notifications again.

```bash
FLASK_APP=app:create_app flask shell
```

```python
from models import User, Song, Notification
from services.notification_service import rate_song

song = Song.query.first()
rater = User.query.filter(User.id != song.shared_by).first()

before = Notification.query.filter_by(user_id=song.shared_by).count()
rate_song(rater.id, song.id, 5)
after = Notification.query.filter_by(user_id=song.shared_by).count()

print(before, after)
```

The rating was saved successfully, but the notification count before and after the rating was the same. Therefore, the original sharer did not receive a notification when another user rated the song.

### Issue #5: Last Song Is Missing from a Playlist

#### How I Reproduced It

I ran the existing playlist test with this command:

```bash
pytest tests/test_playlists.py::test_playlist_returns_all_songs -v
```

The test creates a playlist containing five ordered songs and calls `get_playlist_songs()`. The expected result contains all five songs, but the function returned only four songs.

```text
Expected songs: 5
Actual songs:   4
```

The fifth and final song was missing, so the test failed and reproduced the reported issue.

## Milestone 3: Root Cause Analysis

### Issue #1: Listening Streak Resets on Sunday

#### How I Reproduced It

I ran `pytest tests/test_streaks.py::test_streak_increments_on_sunday -v`. The test called the streak function with Saturday and then Sunday as two consecutive listening dates. The expected streak was 2, but the actual streak was 1.

#### How I Found the Root Cause

I started from `test_streak_increments_on_sunday()` in `tests/test_streaks.py`. The test directly calls `update_listening_streak()`, so I followed that function into `services/streak_service.py`. I checked the values used by its consecutive-day condition. The difference between Saturday and Sunday was one day, but Python's `weekday()` returned 6 for Sunday. This made the additional `today.weekday() != 6` check false. I used AI to confirm how `weekday()` numbers the days, and then verified the behavior using the existing Sunday test.

#### The Root Cause

The function only increased the streak when `days_since_last == 1` and the current day was not Sunday. Because `datetime.weekday()` returns 6 for Sunday, every Saturday-to-Sunday update skipped the increment branch and entered the `else` branch. The `else` branch reset the streak to 1 even though the user listened on consecutive days.

#### My Fix and Side-Effect Check

I removed the Sunday exclusion and changed the condition to only check `days_since_last == 1`. Consecutive calendar days now increase the streak regardless of the weekday. I ran all tests in `tests/test_streaks.py` to check Sunday, a normal consecutive day, the same day, a skipped day, and a new user. All streak tests passed.

### Issue #4: No Notification After Rating a Song

#### How I Reproduced It

I used the Flask shell to select a song and a user who was not the original sharer. I counted the sharer's notifications before and after calling `rate_song()` with a score of 5. The rating was saved, but the notification count did not increase.

#### How I Found the Root Cause

I started from `POST /songs/<song_id>/rate` in `routes/songs.py`. This route calls `rate_song()` in `services/notification_service.py`. I followed that function and saw that it validated and saved the rating, but returned without creating a notification. I compared it with `add_to_playlist()` in the same service. That function calls `create_notification()` for the original song sharer after another user adds the song to a playlist. This structural difference confirmed the missing step in the rating flow. AI helped me compare the two paths and identify the correct notification recipient, but I verified it with a controlled in-memory database check.

#### The Root Cause

The `rate_song()` function created or updated a `Rating` and committed it, but it never called `create_notification()`. As a result, the rating action completed successfully while no `Notification` record was created for the user identified by `song.shared_by`.

#### My Fix and Side-Effect Check

After saving the rating, I added a call to `create_notification()` with the `song_rated` type. The notification is sent to `song.shared_by` and includes the rater's username, song title, and score. I also added the condition `song.shared_by != user_id`, so users do not receive notifications for rating their own songs. I checked that another user's rating creates exactly one notification for the original sharer and that a self-rating creates no additional notification. I also ran the full existing test suite. Eleven tests passed, and only the two playlist tests for the still-unfixed Issue #5 failed.

### Issue #5: Last Song Is Missing from a Playlist

#### How I Reproduced It

I ran `pytest tests/test_playlists.py::test_playlist_returns_all_songs -v`. The test created an ordered playlist with five songs and called `get_playlist_songs()`. The function returned four songs instead of five, and Track 5 was missing.

#### How I Found the Root Cause

I started from `test_playlist_returns_all_songs()` in `tests/test_playlists.py`. The test calls `get_playlist_songs()`, so I followed it into `services/playlist_service.py`. The database query returned the songs in ascending position order, but the return statement converted `songs[:-1]` instead of `songs`. I checked the meaning of Python list slicing and confirmed that `[:-1]` always excludes the final item. AI helped me confirm the slice behavior, and the failing test showed that the missing item was always the last song.

#### The Root Cause

The database query correctly loaded all playlist songs, but the return statement used `songs[:-1]`. In Python, this slice begins at the first item and stops before the final item. Therefore, every non-empty playlist response dropped exactly one song: the song in the last position.

#### My Fix and Side-Effect Check

I changed the list comprehension to iterate over `songs` instead of `songs[:-1]`. This keeps the query's existing position order while returning every result. I ran all playlist tests to check a five-song playlist, song ordering, and an empty playlist. I also ran the complete test suite to make sure the other features still worked.
