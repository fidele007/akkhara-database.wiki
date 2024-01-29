## Database Structure

The Akkhara all-in-one dictionary app currently accepts `.sqlite` database files with the following table structure : 
1. `entry` table for the word definition data with the following columns:
    - `id` (`primary key`): unique identifier key for each entry
    - `keyword`: keyword of the definition
    - `pronunciation`: pronunciation of the keyword
    - `part_of_speech`: part of speech of the keyword
    - `definition`: definition of the keyword
    - `example`: example of the definition if needed
2. `info` for the dictionary database metadata with columns:
    - `key`: metadata key
    - `value`: metadata value

The database can be created by running the following query:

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

## `info` table

This table is reserved for the metadata of the database itself, including:
- `displayName`: display name of the dictionary in the Akkhara app
- `keywordLanguage`: language of the source keyword. This metadata is important for determining the pronunciation audio of the keyword.

> [!TIP]
> If you're looking for a GUI tool for viewing and editing `sqlite` files, I recommend the cross-platform program **DB Browser for SQLite**: https://sqlitebrowser.org.

## P.S.

That's it! I'm looking forward to seeing what you guys create! 💪

Feel free to contact me by [opening an issue here](https://github.com/fidele007/akkhara-database/issues) or via my e-mail forcefidele@protonmail.com if you need any assistance or if you want to upload your own dictionary to our cloud dictionary collection.

Peace! ✌️