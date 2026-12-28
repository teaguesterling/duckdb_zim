# Build a ZIM archive from a query

Use this to publish a table as pages that an offline reader can open and search.

## Install

```sql
INSTALL zim FROM community;
LOAD zim;
INSTALL webbed FROM community;
LOAD webbed;
```

## Make the input

No files. The query creates its own data.

## Query

```sql
CREATE TABLE plants (slug VARCHAR, name VARCHAR, note VARCHAR);
INSERT INTO plants VALUES
  ('basil', 'Basil', 'Needs sun and warm soil.'),
  ('sorrel', 'Sorrel', 'Grows in part shade.');

COPY (
  SELECT slug AS path, name AS title, 'text/html' AS mimetype,
         format('<html><body><h1>{}</h1><p>{}</p></body></html>', name, note) AS content
  FROM plants
  UNION ALL
  SELECT 'index', 'Index', 'text/html',
         '<html><body><ul>' ||
         string_agg(format('<li><a href="{}">{}</a></li>', slug, name), '' ORDER BY slug) ||
         '</ul></body></html>'
  FROM plants
) TO 'plants.zim' (FORMAT zim, TITLE 'Plants', LANGUAGE 'eng', INDEX true, MAIN_PATH 'index');

SELECT zim_main_entry('plants.zim') AS main_page;
SELECT path, title,
       html_extract_text(content::HTML, '//p')[1] AS note
FROM read_zim('plants.zim', content_as_varchar := true, include_content := true)
WHERE mimetype = 'text/html' AND path <> 'index'
ORDER BY path;
SELECT path FROM zim_search('plants.zim', 'shade');
```

## Output

```text
┌───────────┐
│ main_page │
├───────────┤
│ index     │
└───────────┘
┌────────┬────────┬──────────────────────────┐
│  path  │ title  │           note           │
├────────┼────────┼──────────────────────────┤
│ basil  │ Basil  │ Needs sun and warm soil. │
│ sorrel │ Sorrel │ Grows in part shade.     │
└────────┴────────┴──────────────────────────┘
┌────────┐
│  path  │
├────────┤
│ sorrel │
└────────┘
```

## Notes and limits

- The input columns are `path`, `content`, and optionally `title` and `mimetype`.
- Set `mimetype` to `text/html`. A text column defaults to `text/plain`.
- Escape values from real data before you put them in HTML. This page uses fixed text.
- `INDEX true` builds the full-text index. `MAIN_PATH` names the start page.

Combines with: `webbed`, which parses the HTML when you read it back.

Tested on DuckDB 2.0.1, zim 0.9.4, webbed 2.18.0 (community builds).
