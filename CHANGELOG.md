# Changelog

## 1.8.29

- Going back from a movie to the list keeps the scroll position, and the details start at the top.
- The details of a movie and the preview of a search result have an IMDb button. For movies you already track it appears after the next data refresh.

## 1.8.28

- The watched status in tiles and lists is now a compact ✓ on the same line as year and rating (#7).

## 1.8.27

- Movies that are marked as watched show a small "✓ Watched" label in the tiles and lists, in the watchlist as well as in the archive. "Watched" and "Archive" stay two separate states (#7).

## 1.8.26

- Sorting ignores everything in front of the first letter or digit (quotes, brackets, spaces, invisible characters), so such titles no longer end up after "Z" (#5).

## 1.8.25

- Titles starting with an accented letter ("Éclair", "Östlich") are now sorted with their base letter instead of after "Z" (#5).
- The search stays after you add a result, so several hits can be added one after another (#6).

## 1.8.24

- The TMDB user score (for example "★ 72 %") now also shows in the watchlist and
  archive tiles and in the search, cinema and streaming lists. The tooltip shows
  the number of votes. Movies without votes show no score.

## 1.8.23

- The "In theaters" tab is now called "New". A filter row at the top offers
  "Cinema" and each of your configured streaming services. A service shows the
  newest movies (by release date) that run on it in your region as a
  subscription. TMDB does not know when a movie was added to a service, so
  "new" means newly released and available there.

## 1.8.22

- Fix: the one-item preview now really applies in the "Add card" dialog only. In 2.5.26/1.8.21 it was keyed to Home Assistant's `preview` flag, which is also set for the real cards while you edit a dashboard, so they showed a single movie there.

## 1.8.21

- The preview in the "Add card" dialog now shows exactly one movie (with its persons) and no filter or column switch.

## 1.8.20

- The card now shows a live preview in the dashboard's "Add card" dialog instead of only the name and description.

## 1.8.19

- The blueprints are simpler: you pick the notification target (a `notify` entity, for example your phone) and the blueprint sends the message with `notify.send_message`. The separate "Actions" field is gone, the text and the title have defaults. Re-import the blueprints from the README buttons; automations created from the first version need to be created again.

## 1.8.18

- The blueprint files are now named `ha_moviesdb_*.yaml`, so that the blueprints of HA SeriesDB and HA MoviesDB no longer overwrite each other when both are imported (both had an `available.yaml`). They also declare a minimum Home Assistant version (2024.10) and an author. Import them again from the README buttons.

## 1.8.17

- New: a ready-made blueprint for the event `ha_moviesdb_available` with a one-click import button in the README: pick the actions, the text and optionally a person, no YAML needed.
- The German README now documents the event too.

## 1.8.16

- The streaming block in the movie detail view and in the preview is more
  compact: the category (Stream, Rent, Buy) and its logos share one line
  instead of stacking, as in HA SeriesDB.

## 1.8.15

- New: the event `ha_moviesdb_available` for automations that work for *all*
  movies on the watchlist, without hard-coding a movie. It fires when the
  background refresh finds that a movie became available with one of your own
  streaming providers, and carries the movie's id, title, sensor, the
  providers, the archive and watched flags and the tagged persons. Nothing is
  reported the first time a movie is seen (add, import, update), so there are
  no false alerts after this update.
- The README has a ready-to-use example (#9).

## 1.8.14

- Adding a movie from its preview now returns to the search results automatically. The results stay in place and the movie is marked as added, instead of the search being cleared.

## 1.8.13

- The movie preview (from the search and the cinema lists) now also shows the
  runtime, the TMDB user score, the genres and where the movie can be
  streamed. The description is collapsed to four lines when it is long, and the
  poster can be enlarged. Nothing is stored until you add the movie.

## 1.8.12

- Fix: the export dialog showed "Translation error: INVALID_TAG" since 1.8.11. The download link is now inserted as a placeholder, so the dialog opens again and the link opens in a new tab.

## 1.8.11

- Fix: the export download link in the settings dialog did nothing (Home Assistant treated it as a page inside the app). It now opens in a new tab and downloads the file. The link stays valid for five minutes instead of working only once.

## 1.8.10

- The detail view now shows the TMDB user score as a percentage and the genres
  as chips. The description moved below the poster and is collapsed to four
  lines with a "More" toggle when it is long.
- New: export and import of your data, in the integration settings (Settings ->
  Devices & services -> HA MoviesDB -> Configure). The export is a small JSON
  file with your tracked movies, watched status, archive status and people
  tags. It contains no API key. The download link works once and expires after
  five minutes.
- The import merges and never deletes: missing movies are added, existing ones
  get their watched status and people tags added. Movie details are loaded
  from TMDB in the background, and a notification reports the result. People
  who are not selected on the target instance are skipped.
- The settings dialog now opens with a menu (Settings, Export, Import).
- Genres and score of existing movies are filled in by the next refresh after
  the update.

## 1.8.9

- The "Back to overview" link in the detail view is now a proper button, easier
  to hit on a phone.
- "Remove from watchlist" now asks for confirmation in a small dialog, so an
  accidental tap no longer removes a movie.

## 1.8.8

- The card measures where it sits in the window and grows exactly down to the
  bottom edge, instead of using a guessed fixed cap. No empty space below the
  card and no extra page scroll in sections views with "adjust height to
  content"; in panel views the card fills the window down to the TMDB footer.
  The measurement is repeated after the dashboard has loaded and when the
  window changes size. The height limit now includes the content padding.
- Removed the dotted decoration line below the tabs to save space.

## 1.8.7

- The card now uses the available window height instead of stopping at a fixed
  520 px, so there is no empty space below it.

## 1.8.6

- New card option `show_header` (also a switch in the card editor): hides the
  title bar with logo and name; the tabs stay.
- The list filter and the search field have an "x" button to clear them.
- Movies without a poster get a placeholder image in the list, in search
  results and in the detail view.

## 1.8.5

- Faster start: the TMDB refresh runs in the background after Home Assistant
  has started, requests run in parallel (up to 5) and the storage is written
  once per refresh instead of once per movie.

## 1.8.4

- French translation for the card and the setup/options dialogs. Thanks to
  Glin76 for the contribution (#4).

## 1.8.3

- Person filter: selecting several people now shows only movies tagged with
  all of them (AND).

## 1.8.2

- In the 1-column list view, clicking the poster opens it full size (click or
  Escape to close). Clicking the rest of the tile still opens the details.

## 1.8.1

- Column switcher above the lists (Auto, 1, 2, 3), remembered per browser.
  1 column is a list view with poster and description.
- Card option `columns` (also in the card editor) sets the default.

## 1.8.0

- Card option `poster_size` (`small`, `medium`, `large`) for the thumbnails in
  the watchlist and archive, also selectable in the card editor.
- Larger poster in the detail view; click it to open the poster full size.

## 1.7.0

- Tag movies for people: choose up to 4 Home Assistant persons in the
  integration options. Their avatars appear on each poster (grey = not tagged,
  colored = tagged, click to toggle) and in the detail view. Shown only when
  more than one person is selected.
- Avatar row above the lists to filter the watchlist/archive by person.
- New `persons` sensor attribute and `ha_moviesdb.set_persons` service.

## 1.6.2

- Bumped the card resource version so browsers reload the updated card instead
  of serving a cached copy.

## 1.6.1

- The title filter in the Watchlist and Archive tabs is only shown when a list
  has more than 20 movies (or while a filter text is active).

## 1.6.0

- Search field in the Watchlist and Archive tabs: filters the poster list by
  title as you type (case-insensitive). Requested in #2.

## 1.5.0

- "Coming soon" list in the cinema tab: two buttons under "In theaters" switch
  between Now playing (default) and Coming soon. The upcoming list is sorted by
  the cinema start in your region and uses the same filters. Details, trailer
  link and "add to watchlist" work from both lists.

## 1.4.2

- "In theaters" tab: movies whose title TMDB only knows in Arabic or Asian
  scripts are no longer listed (skipped if your own language uses such a
  script).

## 1.4.1

- "In theaters" tab: only movies with an original release within the last 120
  days (instead of 270) are listed.
- Entries with neither poster nor description (unfinished TMDB records) are no
  longer shown.

## 1.4.0

- Movie details in the "In theaters" tab: description and, if TMDB knows one, a
  link to the trailer on YouTube (opens on click only). Works for search
  results too, and you can add the movie to your watchlist from the detail view.
- The "In theaters" list no longer shows re-releases of old movies, is sorted
  newest first, and hides movies with Arabic titles.

## 1.3.0

- "In theaters" tab: lists the movies currently playing in cinemas in your
  configured region (TMDB `now_playing`, cached for 6 hours). Every movie can
  be added to the watchlist with one click.
- The "Added" state in search and cinema lists now always follows the current
  watchlist.
- The tab bar scrolls horizontally instead of wrapping its labels on narrow
  cards.

## 1.2.2

- The TMDB attribution logo is now loaded from
  `<config>/www/ha_moviesdb/tmdb-logo.svg` (or `.png`), outside
  `custom_components`, so it survives HACS updates. The old location still
  works as a fallback.

## 1.2.1

- Reauthentication flow: if themoviedb.org rejects the stored API key, Home
  Assistant offers a dialog to enter a new key instead of requiring the
  integration to be removed and re-added.

## 1.2.0

- Titles, descriptions and posters are requested from TMDB in the Home
  Assistant language instead of always German (e.g. `en` -> `en-US`).
- If the language differs from what was stored, tracked movies are re-fetched
  once in the new language after the next restart/reload.

## 1.1.0

- The card UI is available in English and German and follows the language of
  the logged-in Home Assistant user. Other languages fall back to English.
- Further languages can be added without code changes via a `<lang>.json` file
  in `custom_components/ha_moviesdb/www/translations/`.
- Backend errors are shown in the card's language.

## 1.0.0 - 1.0.4

- Initial releases: movie watchlist with themoviedb.org as data source,
  streaming availability, archive and Lovelace card.
