# Padel Score

A Flutter app that tracks padel scores and player pairings for each set.

## Overview

Players can switch partners between sets. Padel Score records each lineup alongside the score so you can look back at a match and see who played together in every set.

## Features

- Record matches and scores.
- Choose the player pairings for each set.
- Review the full match or individual sets.
- Save a match and all its sets in a single database transaction.

## Tech stack

- Flutter and Dart 3.9+
- Provider for state management and GoRouter for navigation
- Supabase and Shared Preferences

## Getting started

Install the Flutter SDK and set up a Supabase project. Add your Supabase credentials using the project’s configuration files. Never commit private keys.

```bash
flutter pub get
flutter run
```

Run static analysis and automated tests.

```bash
flutter analyze
flutter test
```

## Data storage

The `public.score_set_players` table records the lineup for each match and set. The Supabase remote procedure `public.save_game_with_sets` saves the match and its sets in one transaction. If any part fails, the database rolls back the entire operation.

## Project structure

```text
lib/                # Application code
assets/config/      # Configuration and resources
test/               # Automated tests
android/ ios/ web/  # Supported platforms
```
