# Table with pagination

This stanza shows your data as a table. Users can search, sort and filter the rows, move between pages, and download the data.

## Quick start

Set these three parameters in the "Parameters" tab.

| Parameter   | What to set                                         |
| ----------- | --------------------------------------------------- |
| `data-url`  | The URL of your data                                |
| `data-type` | `json`, `csv`, `tsv` or `sparql-results-json`       |
| `columns`   | The columns to show, in JSON format (example below) |

For example, your data has three keys and a URL:

```json
[
  {
    "name": "Alpha",
    "group": "A",
    "score": 12,
    "page": "https://example.com/alpha"
  },
  {
    "name": "Bravo",
    "group": "B",
    "score": 5,
    "page": "https://example.com/bravo"
  }
]
```

Write one object for each column. `id` is the key in your data, and `label` is the column name in the table.

```json
[
  { "id": "name", "label": "Name", "link": "page" },
  { "id": "group", "label": "Group", "type": "category" },
  { "id": "score", "label": "Score", "type": "number" }
]
```

The table looks like this:

| Name                               | Group | Score |
| ---------------------------------- | ----- | ----- |
| [Alpha](https://example.com/alpha) | A     | 12    |
| [Bravo](https://example.com/bravo) | B     | 5     |

The columns are shown in the order you write them.

## Column options

\* Required

| Option       | What it does                                                                    | Values                                                         | Example                |
| ------------ | ------------------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------- |
| `id` \*      | Chooses the data to show                                                        | A key in your data                                             | `"id": "name"`         |
| `label` \*   | Sets the column name in the table                                               | Any text                                                       | `"label": "Name"`      |
| `type`       | Changes how users search the column (see "Search types" below)                  | Not set (text, default), `number`, `category`                  | `"type": "number"`     |
| `link`       | Adds a link to the text                                                         | The key that has the URL                                       | `"link": "page"`       |
| `target`     | Chooses where the link opens                                                    | `blank` (new tab, default), `self` (same tab), `parent`, `top` | `"target": "self"`     |
| `escape`     | Shows the text as HTML when it is `false`. Use `false` only with data you trust | `true` (default), `false`                                      | `"escape": false`      |
| `align`      | Sets the text position                                                          | Not set (left, default), `center`, `right`                     | `"align": "right"`     |
| `sprintf`    | Changes the format of numbers. In this example, `0.00123` becomes `1.23e-3`     | A [sprintf format](https://www.npmjs.com/package/sprintf-js)   | `"sprintf": "%.2e"`    |
| `char-clamp` | Cuts long text. It does not work with `"escape": false`                         | The maximum number of characters                               | `"char-clamp": 20`     |
| `rowspan`    | Merges cells when the rows below have the same value                            | `true`, `false` (default)                                      | `"rowspan": true`      |
| `class`      | Adds a class name to the cells, for your own CSS                                | Any class name                                                 | `"class": "my-column"` |

### Search types

The box above the table searches all columns. To search one column, click the search icon in its header.

| `type`       | How users search                                                           |
| ------------ | -------------------------------------------------------------------------- |
| (not set)    | Type text                                                                  |
| `"number"`   | Choose a range of numbers                                                  |
| `"category"` | Type text, or click the filter icon in the column header and choose values |

Text search is case-sensitive: `alpha` does not find `Alpha`.

## Use different values for display, search and sort

A cell can have three values. Each one is used at a different time.

| Key       | Used when users...                   | Example           |
| --------- | ------------------------------------ | ----------------- |
| `display` | look at the table                    | **High** (in red) |
| `search`  | search, filter or download the table | `High`            |
| `sort`    | sort the column                      | `1`               |

Write them in your data like this. This works when `data-type` is `json`.

```json
{
  "status": {
    "display": "<strong style=\"color: red\">High</strong>",
    "search": "High",
    "sort": 1
  }
}
```

To show HTML like this, also set `"escape": false` for the column.

People who view the table do not need to set anything.

### When do I need `search`?

Use it when `display` has HTML. Without `search`, the HTML tags are searched too: typing `strong` finds this cell. With `"search": "High"`, only `High` is searched.

### When do I need `sort`?

Use it when alphabetical order is not the order you want. `sort` is a number that sets the order. It is not shown in the table.

|                                                | Order                              |
| ---------------------------------------------- | ---------------------------------- |
| Without `sort`                                 | High → Low → Middle (alphabetical) |
| With `sort` (High: `1`, Middle: `2`, Low: `3`) | High → Middle → Low                |

### Can I keep using my current data?

Yes. You do not need to change it. If a cell has only one value, such as `"status": "High"`, that value is used for display, search, sort and download.

You can also leave out `search` or `sort`. Then the `display` value is used instead.

Write link URLs as one value, too.

### Try it

Set these values in the "Parameters" tab.

`data-url`

```
https://togostanza.github.io/metastanza-devel/pagination-table/assets/new-format-sample.json
```

`columns`

```json
[
  { "id": "id", "label": "ID" },
  { "id": "name", "label": "Name", "escape": false },
  { "id": "status", "label": "Status", "escape": false, "type": "category" },
  { "id": "score", "label": "Score", "type": "number", "sprintf": "%.2e" }
]
```

- Sort by Status: the order is High → Middle → Low, not alphabetical.
- Search for `strong`: no rows are found, because the HTML tags are not searched.

## Tips

| I want to...                                  | How                                                                                                                     |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Keep the left columns in view while scrolling | Set the number of columns in the `fixed-columns` parameter                                                              |
| Show more lines of text in a cell             | Change `--togostanza-line_clamp` in the "Styles" tab                                                                    |
| Sort numbers correctly                        | In JSON, write numbers without quotes (`12`, not `"12"`). If the column uses `sprintf`, also write the number in `sort` |
