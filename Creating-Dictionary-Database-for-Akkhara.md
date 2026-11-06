## Database Structure

The Akkhara all-in-one dictionary app accepts SQLite database files with the extensions `.db`, `.sqlite`, `.sqlite3` or `.db3`. You only need to create the following base tables (`entry` and `info`, plus the optional `entry_alias`); Akkhara takes care of the rest (see [What Akkhara adds to your database](#what-akkhara-adds-to-your-database)):
1. `entry` table for the word definition data with the following columns:
    - `id` (`primary key`): unique identifier key for each entry
    - `keyword`: keyword of the definition
    - `pronunciation`: pronunciation of the keyword
    - `part_of_speech`: part of speech of the keyword
    - `definition`: definition of the keyword
    - `example`: example of the definition if needed
2. `entry_alias` table (optional) for alternate spellings or forms of a keyword, see [below](#entry_alias-table)
3. `info` for the dictionary database metadata with columns:
    - `key`: metadata key
    - `value`: metadata value

The base tables can be created by running the following query:

```sql
CREATE TABLE IF NOT EXISTS entry (
        id INTEGER NOT NULL,
        keyword TEXT COLLATE NOCASE NOT NULL,
        pronunciation TEXT,
        part_of_speech TEXT,
        definition TEXT COLLATE NOCASE NOT NULL,
        example TEXT COLLATE NOCASE,
        PRIMARY KEY("id" AUTOINCREMENT)
);
CREATE TABLE IF NOT EXISTS info (
        key TEXT NOT NULL UNIQUE,
        value TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS entry_alias (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        entry_id INTEGER NOT NULL REFERENCES entry(id),
        alias TEXT NOT NULL
);
```

> [!IMPORTANT]
> A template database is also [available here](https://raw.githubusercontent.com/fidele007/akkhara-database/main/template.sqlite3) to easily get you going.

## `entry` table

After creating the database, you can start inserting your data, for example with the following query:

```sql
INSERT INTO entry (keyword, pronunciation, part_of_speech, definition, example) VALUES('a', '[eɪ]', 'noun', 'a grade rating a student''s work as superior in quality', 'She got an A in Biology.')
```

The data structure is as following: a keyword has a pronunciation and one or more parts of speech. For each part of speech, there is a definition and clarifying examples. It is strongly recommended to keep parts of speech for each distinct keyword **unique**; if a keyword's part of speech contains multiple definitions, they should be combined into a single row/entry in the database.

The `definition` column value can also be moderately styled for beautiful display in the Akkhara app with simple markdown syntax or HTML tags with inline styles.

### Supported Mardown Syntaxes

Presently, the following markdown syntaxes are supported:
- `*` at the beginning of a line signifies a bullet point
- `*TEXT*` italicizes the text, e.g. *italic text*
- `**TEXT**` bolds the text, e.g. *bold text*
- `***TEXT***` emphasizes the text with bold and italics, e.g. ***bold and italic text***

### HTML Styling

For more complicated styling, you can make use of the basic inline HTML styling. For instance:

- Data:

```html
The color is <span style="color:red">RED</span>.
```

- Display text:

The color is $\color{red}\text{RED}$.

## `entry_alias` table

Optional. Each row links an alternate keyword (e.g. a variant spelling or an inflected form) to an entry. Aliases are shown with the entry and are matched by the "contains" search (see [How search works](#how-search-works)); exact, starts-with and ends-with searches only look at `entry.keyword`:

```sql
INSERT INTO entry_alias (entry_id, alias) VALUES (1, 'aye');
```

> [!NOTE]
> Older databases stored aliases in an `entry.alt_keyword` column, separated by `; `. Akkhara automatically converts that column into `entry_alias` rows and drops it the first time it opens the database, so new databases should use `entry_alias` directly.

## `info` table

This table is reserved for the metadata of the database itself, including:
- `displayName`: display name of the dictionary in the Akkhara app
- `keywordLanguage`: language of the source keyword. This metadata is important for determining the pronunciation audio of the keyword.

> [!TIP]
> If you're looking for a GUI tool for viewing and editing `sqlite` files, I recommend the cross-platform program **DB Browser for SQLite**: https://sqlitebrowser.org.

## What Akkhara adds to your database

The first time Akkhara opens an imported database it upgrades it in place to the current schema (`PRAGMA user_version = 2`). You don't need to do any of this yourself, but you should know about it:

- Two columns are added to `entry`: `normalized_keyword` (the keyword in a simplified, search-friendly form) and `rev_keyword` (that form reversed, used for "ends with" searches), along with the indexes `idx_norm_kw` and `idx_rev_kw`.
- Full-text search tables are created: `fts_entry` (definitions and examples), `fts_trigram` (keywords) and `fts_def_trigram` (definitions and examples, for partial matches), together with the triggers `entry_ai`, `entry_au` and `entry_ad` that keep them in sync when `entry` rows change.
- The legacy `alt_keyword` column and `fts_keyword` table are removed if present.

> [!WARNING]
> Leave `PRAGMA user_version` at its default of `0` in the database you import. Akkhara only runs the upgrade when `user_version` is lower than 2, so a database that already claims version 2 or higher is used as-is, without the search columns and indexes, and searches will fail or return nothing. The file must also be writable, and `entry` must contain at least the `keyword` and `definition` columns, otherwise the upgrade fails.

Because of this:

- The database file will grow after the first open, since the search indexes are stored inside it.
- The upgrade runs inside Akkhara (it relies on functions provided by the app), so you can't reproduce it with an external tool such as DB Browser for SQLite. Keep your own copy as a plain base-table database and let the app upgrade the imported copy.
- Rows inserted into an already-upgraded database by an external tool will have an empty `normalized_keyword`/`rev_keyword`, so they won't show up in searches. Edit your original base-table copy and re-import it instead.

## How search works

Knowing how Akkhara searches helps you structure your data so entries are easy to find.

### Keyword matching

Keywords are normalized before they are compared, on both sides: diacritics are removed, non-breaking and zero-width spaces are dropped, hyphens and en/em dashes become spaces, and the text is uppercased. So `café`, `CAFE` and `Cafe` are equivalent, and `well-known` matches `well known`. You don't need to store extra variants for these cases.

The search types are:
- **Exact**: the normalized keyword equals the query.
- **Starts with** and **Ends with**: matched against `entry.keyword` only (ends-with uses the `rev_keyword` column).
- **Contains**: matched against `entry.keyword` and every `entry_alias.alias`. Queries of 3 or more characters use the `fts_trigram` index; shorter ones fall back to a slower scan.
- **In definition**: matched against `definition` and `example`. ASCII queries use `fts_entry` (accent-insensitive, whole-word); non-ASCII queries (e.g. Khmer) use `fts_def_trigram` for substring matching when 3 or more characters long, and a slower scan otherwise.

In the "All" mode, results are grouped by type from best to worst match and an entry is not repeated in a lower group.

### What this means for your data

- Put the main form of the word in `keyword`. Anything that must be found by exact or prefix search needs to be in `keyword` itself, since aliases are only searched by "contains".
- Put searchable text in `definition` and `example`; these are the only columns searched by "in definition". `pronunciation` and `part_of_speech` are not searched.
- Very large databases are fine, but expect the file to grow after the first open because of the search indexes.

## P.S.

That's it! I'm looking forward to seeing what you guys create! 💪

Feel free to contact me by [opening an issue here](https://github.com/fidele007/akkhara-database/issues) or via my e-mail forcefidele@protonmail.com if you need any assistance or if you want to upload your own dictionary to our cloud dictionary collection.

Peace! ✌️