# Huruf · حروف

An Arabic word puzzle game for Android, built with Flutter. Players swipe letters on a wheel to find hidden words, across 500 levels in 8 illustrated worlds.

**[Google Play](https://play.google.com/store/apps/details?id=com.huruf.huruf)** · **[huruf.site](https://huruf.site/)**

<p>
<img src="store_media/screenshots/en_01_home.png" width="24%" alt="Home screen with level progress">
<img src="Screenshot/google-play/03_gameplay.png" width="24%" alt="Arabic word puzzle with a letter wheel">
<img src="store_media/screenshots/en_02_worlds.png" width="24%" alt="List of worlds">
<img src="store_media/screenshots/en_08_achievements.png" width="24%" alt="Achievements">
</p>

## What's in it

- 500 levels in 8 worlds, plus proverb, verse and word challenges
- Daily challenge, missions, login calendar, prize wheel and achievements
- Friends and leaderboards
- Arabic (right-to-left) and English interface
- Android home screen widget and local notifications
- In-app purchases and rewarded ads

## Engineering notes

**Works offline first.** Progress is saved on the device. Writes that fail for lack of a connection go into an outbox and are retried, so nothing is lost. Sync with the server merges progress level by level instead of overwriting it.

**The economy is tested by simulation.** A test plays 1,000 virtual players of five types through 30 days on the real game engines, then checks that nobody goes broke or gets rich too fast. See the [latest report](test/simulation/report.md).

**Level data is validated in tests**, including the difficulty curve and bonus words, so a bad level can't ship unnoticed.

**Row-level security in the database.** The Supabase schema in [`supabase/`](supabase) defines who can read and write each table.

The suite has 900+ automated tests covering game rules, layout, accessibility, ads policy and sync.

## Stack

Flutter, Riverpod, Supabase (PostgreSQL), RevenueCat, AdMob, PostHog

## Project layout

```
lib/config/         balance values for the game economy
lib/data/           repositories, engines, sync, ads, analytics
lib/presentation/   screens, widgets, providers
supabase/           database schema and policies
test/               unit, widget, layout and simulation tests
```

## Run it

```bash
flutter pub get
flutter test
flutter run
```

Without Supabase keys the game runs offline, and social features stay off.

There is no open-source license on this repository: the code is here to read, not to reuse.
