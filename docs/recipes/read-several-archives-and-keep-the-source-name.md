# Read several archives and keep the source of each row

Use this to compare or combine archives in one query.

## Install

```sql
INSTALL zim FROM community;
LOAD zim;
```

## Make the input

No files. The query creates its own data.

## Query

```sql
COPY (SELECT 'tea' AS path, 'Tea' AS title, 'text/html' AS mimetype,
             '<p>Tea is a drink made from leaves.</p>' AS content)
TO 'kitchen.zim' (FORMAT zim, TITLE 'Kitchen', LANGUAGE 'eng', INDEX true);
COPY (SELECT path, title, 'text/html' AS mimetype, content FROM (VALUES
        ('tea',  'Tea',  '<p>The tea plant is an evergreen shrub.</p>'),
        ('mint', 'Mint', '<p>Mint grows fast and makes a drink.</p>')) t(path, title, content))
TO 'garden.zim' (FORMAT zim, TITLE 'Garden', LANGUAGE 'eng', INDEX true);

SELECT parse_filename(file_path) AS archive, path, title
FROM read_zim(['kitchen.zim', 'garden.zim'], include_filepath := true)
ORDER BY archive, path;

SELECT parse_filename(file) AS archive, path
FROM zim_search(['kitchen.zim', 'garden.zim'], 'drink')
ORDER BY archive, path;
```

## Output

```text
┌─────────────┬──────┬───────┐
│   archive   │ path │ title │
├─────────────┼──────┼───────┤
│ garden.zim  │ mint │ Mint  │
│ garden.zim  │ tea  │ Tea   │
│ kitchen.zim │ tea  │ Tea   │
└─────────────┴──────┴───────┘
┌─────────────┬──────┐
│   archive   │ path │
├─────────────┼──────┤
│ garden.zim  │ mint │
│ kitchen.zim │ tea  │
└─────────────┴──────┘
```

## Notes and limits

- `read_zim` adds `file_path` when you pass `include_filepath := true`.
- `zim_search` over a list adds a `file` column by itself.
- On zim 0.9.4, text stored as `text/plain` is listed but not found by `zim_search`. Store searchable pages as `text/html`.
- Each archive ranks its own hits. Do not compare `score` values between archives.

Combines with: None.

Tested on DuckDB 2.0.1, zim 0.9.4 (community build).
