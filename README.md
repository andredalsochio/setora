# ![](docs/setora.svg) Setora

Five players, one court. Setora tracks a padel match as partners rotate between sets. The match summary shows the score, both pairs and who sat out for each set.

**Flutter · Dart · Provider · GoRouter · Supabase**

[Match screen](lib/features/games/register/view/register_game_screen.dart) · [Scoring rules](lib/features/games/register/helpers/validators.dart) · [Save logic](lib/features/games/register/viewmodels/register_game_view_model.dart)

## A five-player match

Four people play at a time. With five registered players, one sits out each set. For example, the same match can include these two lineups.

| Set | Team A | Team B | Resting | Score |
| --- | --- | --- | --- | --- |
| 1 | Ana & Bruno | Clara & Diego | Elisa | 6–3 |
| 2 | Ana & Elisa | Bruno & Clara | Diego | 7–5 |

The [lineup validator](lib/features/games/register/helpers/validators.dart) checks for two players per team and rejects duplicate players. A separate score check determines when a set can end.

## How a match is stored

```mermaid
flowchart LR
  G[games] --> P[game_players]
  G --> S[score_sets]
  S --> L[score_set_players]
  P --> L
```

The match roster and the lineup for a specific set answer different questions. The roster records who joined the game. Each set records team assignments and resting players.

The registration view model calls the Supabase function `save_game_with_sets` with `game_id` and `sets`. If the call fails, the client falls back to sequential writes and updates the game status. The fallback does not guarantee an atomic save.

## Getting started

Use Flutter with Dart 3.9.2 or later in the 3.x series. Run commands from the repository root.

1. Prepare a Supabase project with Auth and the schema expected by the [data services](lib/features/games/register/services). The repository does not include a complete database migration. An empty Supabase project is insufficient for the match workflow.
2. Keep the JSON asset at `assets/config/app_config.json` in place. The [configuration loader](lib/core/config/app_config.dart) reads it before applying command-line overrides.
3. Supply your project URL and client-side anonymous key. Never include a service-role key in the app.

```bash
flutter pub get
flutter run \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=YOUR_CLIENT_KEY
```

## Verification

```bash
flutter analyze
flutter test
```

The [starter widget test](test/widget_test.dart) checks a counter rather than the scoring workflow. To check scoring manually, try a 6–5 score, then 7–5. The first should keep the set open and the second should allow it to finish.

## Next steps

- Add database migrations and a small sample roster for local setup.
- Test tie-breaks, player rotation and recovery from interrupted saves.
