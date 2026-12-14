# Table with pagination

This stanza shows your data as a table. Users can search, sort and filter the rows, move between pages, and download the data.

## Quick start

Set these three parameters in the "Parameters" tab.

| Parameter   | What to set                                         |
| ----------- | --------------------------------------------------- |
| `data-url`  | The URL of your data                                |
| `data-type` | `json`, `csv`, `tsv` or `sparql-results-json`       |
| `columns`   | The columns to show, in JSON format (example below) |

For example, your data looks like this:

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

The columns are shown in the order you write them. `page` is not a column here, because it is only used for the links in `Name`.

## Column options

\* Required

| Option       | What it does                                                                                     | Values                                                         | Example                |
| ------------ | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------- | ---------------------- |
| `id` \*      | Chooses the data to show                                                                         | A key in your data                                             | `"id": "name"`         |
| `label` \*   | Sets the column name in the table                                                                | Any text                                                       | `"label": "Name"`      |
| `type`       | Changes how users search the column (see "Search types" below)                                   | Not set (text, default), `number`, `category`                  | `"type": "number"`     |
| `link`       | Adds a link to the text                                                                          | The key that has the URL                                       | `"link": "page"`       |
| `target`     | Chooses where the link opens                                                                     | `blank` (new tab, default), `self` (same tab), `parent`, `top` | `"target": "self"`     |
| `escape`     | Set `false` when the data has HTML, such as colors or bold text. Use it only with data you trust | `true` (default), `false`                                      | `"escape": false`      |
| `align`      | Sets the text position                                                                           | Not set (left, default), `center`, `right`                     | `"align": "right"`     |
| `sprintf`    | Changes the format of numbers. In this example, `0.00123` becomes `1.23e-3`                      | A [sprintf format](https://www.npmjs.com/package/sprintf-js)   | `"sprintf": "%.2e"`    |
| `char-clamp` | Cuts long text. With `"escape": false`, the cut text is shown without HTML                       | The maximum number of characters                               | `"char-clamp": 20`     |
| `rowspan`    | Merges cells when the rows below have the same value                                             | `true`, `false` (default)                                      | `"rowspan": true`      |
| `class`      | Adds a class name to the cells, for your own CSS                                                 | Any class name                                                 | `"class": "my-column"` |

### Search types

The box above the table searches all columns. To search one column, click the search icon in its header.

| `type`       | How users search                                                           |
| ------------ | -------------------------------------------------------------------------- |
| (not set)    | Type text                                                                  |
| `"number"`   | Choose a range of numbers                                                  |
| `"category"` | Type text, or click the filter icon in the column header and choose values |

## Data format

### Basic: one value in each cell

This is all you need to use the table.

```json
[
  { "name": "Alpha", "status": "High" },
  { "name": "Bravo", "status": "Low" }
]
```

`name` and `status` are only examples. You can use any key names. Set the same names as `id` in `columns`.

### Advanced: add `display`, `search` and `sort`

To decorate the text (for example, with colors) or to choose the sort order, write an object with `display`, `search` and `sort` instead of one value. You can use it for any key, but only where you need it.

This works only when `data-type` is `json`.

```json
[
  {
    "name": "Alpha",
    "status": {
      "display": "<strong style=\"color: red\">High</strong>",
      "search": "High",
      "sort": 1
    }
  }
]
```

If `display` has HTML, **also set `"escape": false` in `columns`**. Without it, the tags are shown as text.

```json
[
  { "id": "name", "label": "Name" },
  { "id": "status", "label": "Status", "escape": false }
]
```

| Key       | Used to...                  | When to write it                                                              | Example           |
| --------- | --------------------------- | ----------------------------------------------------------------------------- | ----------------- |
| `display` | show the text in the table  | Always                                                                        | **High** (in red) |
| `search`  | search, filter and download | When `display` has HTML                                                       | `High`            |
| `sort`    | sort the column             | When `display` has HTML, or when alphabetical order is not the order you want | `1`               |

If you do not write `search` or `sort`, the `display` value is used.

- In a column with `"type": "number"`, write a number in `search` (for example, `12`, not `"N/A"`). When users choose a range, rows with other values are not shown.
- In one column, write `sort` in all rows, or in none of them. When you sort, numbers come first, then the other values, then empty values.

For example, `sort` changes the order like this:

|                                                | Order                              |
| ---------------------------------------------- | ---------------------------------- |
| Without `sort`                                 | High → Low → Middle (alphabetical) |
| With `sort` (High: `1`, Middle: `2`, Low: `3`) | High → Middle → Low                |

### Try the advanced format

This example shows the elements in the human body and uses all the column options. Set these values in the "Parameters" tab.

`data-url`

```
https://togostanza.github.io/metastanza-devel/pagination-table/assets/sample-advanced.json
```

`columns`

```json
[
  { "id": "name", "label": "Element", "link": "url", "target": "blank" },
  { "id": "symbol", "label": "Symbol", "align": "center", "class": "symbol" },
  {
    "id": "amount",
    "label": "Amount in the body",
    "type": "category",
    "rowspan": true,
    "escape": false
  },
  {
    "id": "number",
    "label": "Atomic number",
    "type": "number",
    "align": "right"
  },
  {
    "id": "mass",
    "label": "Atomic mass",
    "type": "number",
    "align": "right",
    "sprintf": "%.2f"
  },
  { "id": "electrons", "label": "Electrons", "escape": false },
  { "id": "role", "label": "Role in the body", "char-clamp": 30 }
]
```

Sort by "Amount in the body": the order is High → Middle → Low, not alphabetical.

## Tips

| I want to...                                  | How                                                        |
| --------------------------------------------- | ---------------------------------------------------------- |
| Keep the left columns in view while scrolling | Set the number of columns in the `fixed-columns` parameter |
| Keep the header row in view while scrolling   | Set `--togostanza-canvas-height` in the "Styles" tab       |
| Show more lines of text in a cell             | Change `--togostanza-line_clamp` in the "Styles" tab       |
| Sort numbers correctly                        | Set `"type": "number"` in `columns` (see below)            |

### Sort numbers correctly

Without `"type": "number"`, numbers in quotes (`"12"`) and numbers changed by `sprintf` are sorted as text: `"10"` comes before `"9"`.

With `"type": "number"`, they are sorted as numbers. This also works with CSV and TSV, where all values are text. Values that are not numbers (for example, `"N/A"`) come after the numbers, and empty values come last.

Write numbers without commas or units: `1234`, not `"1,234"` or `"12%"`. Values with them are not numbers, so they come after the numbers, and they are not shown when users choose a range.

So when you use `sprintf`, also set `"type": "number"`:

```json
{ "id": "score", "label": "Score", "type": "number", "sprintf": "%.2e" }
```
