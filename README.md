# quarto-connect-announcement

This repository serves as API endpoint of Quarto Connect app's announcement.

API hosted on [GitHub Pages](https://lintramax.github.io/quarto-connect-announcement/), append path `api/[variant]/announcement_v1.json` and it becomes app endpoints.


## API JSON scheme

![](docs/res/v1_scheme.png)

- `bannerText {string}` - Title [1] of the announcement banner.
- `dialogTitle {string || null}` - Title of the dialog [2] 
- `dialogBody {string || null}` - Body of the dialog [3], supports multilines `\n`.
- `startOn {string}` - Announcement only appears after this date, format `yyyy-MM-dd HH:mm:ss` (UTC)
- `endOn {string}` - Announcement dissapear after this date, format `yyyy-MM-dd HH:mm:ss` (UTC)
- `minVersionCodeToDisableAnnouncement {string}` - The banner shows only on app versions **below** this version code, e.g. `"2611002"` for v2026.11.002. **Required:** if it is missing, the banner never shows.
- `minVersionCodeToEnableMasterSyncReminder {string || null}` - Asks users to run a master sync once they are on this version code or newer, until they have master synced on it. Leave it out for no reminder.

** Strings are UTF-8 encoded. The banner has no translations: it is shown as written.

### When does the banner show?

All of these must be true:

1. `dialogTitle` and `dialogBody` are both filled in.
2. The current time is between `startOn` and `endOn`.
3. The app's version code is **below** `minVersionCodeToDisableAnnouncement`.

So the banner suits messages for users who have **not** updated yet, such as "please update to v2026.11.002". Users already on that version or newer do not see it, so it disappears once they update. When a newer version comes out, raise the number (e.g. to `"2611003"`) to cover everyone older.

To show a message to every version (e.g. planned maintenance), set the number above the newest released version code.

```json
{
  "bannerText": "Please update to v2026.11.002 (fixes a crash).",
  "dialogTitle": "Update available",
  "dialogBody": "v2026.11.002 fixes a crash. Please update the app.",
  "startOn": "2026-11-02 00:00:00",
  "endOn": "2026-11-16 00:00:00",
  "minVersionCodeToDisableAnnouncement": "2611002"
}
```

There is only one banner at a time: a new message replaces the current one, so combine them if you need both.

**Banner or announcement list?** The banner is for users on **older** versions ("please update"). The [announcement list](#announcement-list-announcement_list_v1json) is for users who **have** a version ("what's new"): its entries show only on their own version and newer.

![](docs/res/announcement_sample.png)

## How to make new announcement for QC app?

1. Under this repo find `announcement_v1.json` in desired variant. e.g `api/release`
2. Update the json content accordingly.

App users will receive the announcement in their app once the update is reflected on GitHub Pages.

## When will app check for new announcement?

The checking is done at function `onResume()` of MainActivity.java.

## Announcement list (`announcement_list_v1.json`)

Every announcement users can read back from **Announcements** in the app's side panel. It sits next to `announcement_v1.json` in each variant folder (`api/[variant]/announcement_list_v1.json`). The app caches the last good copy, so the list still opens offline.

```json
{
  "announcements": [
    {
      "id": "v202611_newest_first_list",
      "versionCode": 2611005,
      "title": { "en": "...", "ms": "...", "in": "..." },
      "body": { "en": "...", "ms": "...", "in": "..." }
    }
  ]
}
```

- `id {string}` - Unique key of the announcement. Never reuse one.
- `versionCode {number}` - The app version the announcement belongs to, as a version code: `2611005` for v2026.11.005. The app groups the list under a header per version (`v2026.11.005`), newest version on top, and hides announcements from app versions below this code. Within one version, entries keep their order in this file.
- `title`, `body {object}` - Text per app language: `en` (English), `ms` (Malay), `in` (Indonesian; `id` also accepted). A missing language falls back to `en`, so `en` is required. `body` supports multilines `
`.

An entry missing `id`, `versionCode` or the English `title`/`body` is skipped. Invalid JSON makes the whole file unreadable, so the app keeps showing its last cached copy - validate the JSON before pushing.

### Editing the announcement list: one source file, four generated files

This section is only about the **announcement list** (`announcement_list_v1.json`, the side panel). The banner/dialog in `announcement_v1.json` is separate, has no translations, and is still edited by hand.

**Do not edit `api/*/announcement_list_v1.json` by hand.** They are generated from a single source file, [`src/announcement_list.json`](src/announcement_list.json), where each entry also lists the variants it is published to:

```json
{
  "id": "v2611020_sync_fix",
  "versionCode": 2611020,
  "variants": ["debug", "qa"],
  "title": { "en": "...", "ms": "...", "in": "..." },
  "body": { "en": "...", "ms": "...", "in": "..." }
}
```

`variants` is only used to generate the files. The app files contain exactly the fields above (`id`, `versionCode`, `title`, `body`), at the same paths, so the app needs no change. To promote an announcement from qa to release, add `"release"` to its `variants`.

**With the editor (recommended)** - [Announcement List Editor](https://lintramax.github.io/quarto-connect-announcement/list-editor/)

1. Open the editor in Chrome or Edge: use the link above, or double-click `list-editor/index.html` in your clone. Click **Open repo folder** and pick the root of your local clone (the folder that contains `src` and `api`). Chrome remembers it, so next time it is one **Reconnect** click. When opened from disk the list stays empty until you pick the folder, because browsers block a local page from reading other local files. (The Claude desktop app's preview pane shows a static copy of local files, so the editor can't run there.)
2. Edit the entries. The table shows which environments each announcement is in: click a square to publish to that environment or remove it from there. The square on a version row changes all of that version's entries at once. English, Malay and Indonesian sit side by side, and missing translations are flagged.
3. Click **Save to repo** (Ctrl+S). It writes `src/announcement_list.json` and the four variant files.
4. Review and commit in GitHub Desktop, then push.

Without opening a folder, the editor shows the published data read-only. **Download source** saves the edited `announcement_list.json` so you can build it by hand (below).

**By hand**

1. Edit `src/announcement_list.json`.
2. Run `node scripts/build.js`. It validates the source and rewrites the four variant files. Nothing is written if there are errors.
3. Commit the source and the generated files together.

The *Check announcement list* GitHub Action runs `node scripts/build.js --check` on every push and pull request. It fails if the source is invalid or the generated files were not rebuilt or were edited by hand.

