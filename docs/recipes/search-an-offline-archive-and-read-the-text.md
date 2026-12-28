# Search an offline archive and read the matching text

Use this with a Kiwix or other ZIM archive, when you want the best articles for a phrase.

## Install

```sql
INSTALL zim FROM community;
LOAD zim;
```

## Make the input

No files. The query creates its own data.

## Query

```sql
-- A small French archive, so that this page runs with no download.
-- With your own archive, start at the search.
COPY (
  SELECT * FROM (VALUES
    ('maisons', 'Maisons', 'text/html', '<html><body><p>Les maisons du village sont anciennes.</p></body></html>'),
    ('jardin',  'Jardin',  'text/html', '<html><body><p>Le jardin donne sur la rivière.</p></body></html>'),
    ('pont',    'Pont',    'text/html', '<html><body><p>Un pont de pierre près de la maison.</p></body></html>')
  ) t(path, title, mimetype, content)
) TO 'village.zim' (FORMAT zim, TITLE 'Village', LANGUAGE 'fra', INDEX true);

SELECT path, title FROM zim_search('village.zim', 'maison') ORDER BY path;
SELECT path, zim_get_text('village.zim', path) AS html
FROM zim_search('village.zim', 'rivière');
SELECT zim_metadata('village.zim', 'Language') AS language;
```

## Output

```text
┌─────────┬─────────┐
│  path   │  title  │
├─────────┼─────────┤
│ maisons │ Maisons │
│ pont    │ Pont    │
└─────────┴─────────┘
┌────────┬──────────────────────────────────────────────────────────────────┐
│  path  │                               html                               │
├────────┼──────────────────────────────────────────────────────────────────┤
│ jardin │ <html><body><p>Le jardin donne sur la rivière.</p></body></html> │
└────────┴──────────────────────────────────────────────────────────────────┘
┌──────────┐
│ language │
├──────────┤
│ fra      │
└──────────┘
```

## Notes and limits

- `zim_search` uses the full-text index that the archive carries. On an archive without an index, `zim_search` returns no rows and no error.
- The index is stemmed for the archive language: a search for `maison` also finds `maisons` here.
- `zim_get_text` returns the stored bytes as text. For HTML, pass the result to the `webbed` extension to get plain text.

Combines with: `webbed` for HTML (not needed on this page).

Tested on DuckDB 2.0.1, zim 0.9.4 (community build).
