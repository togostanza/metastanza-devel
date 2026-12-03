# Table with pagination

## Column settings

Use the `columns` parameter to set the columns of the table. Write it in JSON format, as in this example:

```json
[
  {
    "id": "id",
    "label": "Accession",
    "link": "uniprot"
  },
  {
    "id": "mnemonic",
    "label": "Mnemonic"
  },
  {
    "id": "name",
    "label": "Protein name",
    "escape": false
  },
  {
    "id": "mass",
    "label": "Mass",
    "type": "number",
    "class": "num"
  },
  {
    "id": "location_name",
    "label": "Subcellular location",
    "link": "location_uniprot",
    "target": "blank",
    "type": "category",
    "rowspan": true
  }
]
```

Each object is one column. The columns are shown in the order of the objects.

### Column options

- `id` (required)
  - The key of the data to show in the column.
- `label` (required)
  - The column name shown in the table header.
- `link` (optional)
  - Adds a link to the text in the column. Set the key of the data that has the link URL.
- `target` (optional)
  - Where to open the link. Write the value without the leading `_` (the stanza adds it: `blank` becomes `_blank`). The default is `blank`.
    - `blank`: a new tab or window
    - `self`: the same frame as the table
    - `parent`: the parent frame, when the page is inside an iframe
    - `top`: the whole tab, when the page is inside an iframe
- `class` (optional)
  - A class name to add to the cells in the column.
- `type` (optional)
  - The data type of the column. The search UI of the column changes with the type.
    - Not set (default): text. You can search the column with a text box.
    - `number`: numbers. You can set a range with a slider or by typing the values.
    - `category`: data with a limited set of values, such as blood type. In addition to the text box, you can filter the values with checkboxes. Click the filter icon in the column header.
- `escape` (optional)
  - Set `false` to show the text as HTML. The default is `true`.
- `rowspan` (optional)
  - Set `true` to merge cells when the same value continues in the rows below. The default is `false`.
- `char-clamp` (optional)
  - The maximum number of characters to show. Longer text is cut with "…". Click the text to show or hide the rest. This does not cut text in columns with `"escape": false`.
- `align` (optional)
  - The horizontal position of the text: `center` or `right`. The default is left.
- `sprintf` (optional)
  - The format of numbers, such as `%.2e`. See [sprintf-js](https://www.npmjs.com/package/sprintf-js) for details.

### Settings outside `columns`

- To fix columns on the left side, use the `fixed-columns` parameter. For example, `2` fixes the first two columns.
- To change the maximum number of lines in a cell, use the `--togostanza-line_clamp` style.

## Separate values for display, search and sort

When `data-type` is `json`, a cell can have separate values for display, search and sort.

### Cell format

| Format                    | Example                                                                       | Meaning                                                |
| ------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------ |
| String or number          | `"Pathogenic"`                                                                | The same value is used for display, search and sort    |
| Object that has `display` | `{ "display": "<span>Pathogenic</span>", "search": "Pathogenic", "sort": 1 }` | Different values are used for display, search and sort |

- `display` (required): the value to show. In columns with `"escape": false`, it is shown as HTML.
- `search` (optional): the value used for the search box, column search, number range and category filter. If it is not set, the `display` value is used.
- `sort` (optional): the value used for sorting. If it is not set, the `display` value is used.

Existing JSON data works without any changes. You can also use both formats in the same column.

```json
[
  {
    "name": "Alpha",
    "status": {
      "display": "<strong>High</strong>",
      "search": "High",
      "sort": 1
    },
    "score": { "display": 0.00123, "sort": 0.00123 }
  }
]
```

This is an example of `columns` for the data above. The `status` column has `"type": "category"`, so a filter icon is shown in its header.

```json
[
  { "id": "name", "label": "Name" },
  { "id": "status", "label": "Status", "escape": false, "type": "category" },
  { "id": "score", "label": "Score", "type": "number", "sprintf": "%.2e" }
]
```

### Try it with sample data

To try this feature, set the following values in the "Parameters" tab of this page.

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

| Action                          | Result                                                          |
| ------------------------------- | --------------------------------------------------------------- |
| Click the filter icon of Status | The list shows `High`, `Low` and `Middle` (the `search` values) |
| Sort by Status                  | The rows are sorted by the `sort` values (High, Middle, Low)    |
| Sort by Score                   | The rows are sorted by number                                   |
| Type `strong` in the search box | No rows are found, because HTML tags are not searched           |
| Type `Delta` in the search box  | The Delta row is found (the `search` value of `name`)           |

### Notes

- The category filter shows the `search` values.
- `sprintf` changes only the `display` value. If `search` or `sort` is not set, the formatted value is used for it. To sort by number, set a number in `sort`.
- We recommend writing link URLs (the data set in `link`) as strings. If a URL is written as an object, its `display` value is used.
- In downloaded data (JSON, CSV and TSV), a cell in the object format is saved as its `search` value, or its `display` value if `search` is not set.
