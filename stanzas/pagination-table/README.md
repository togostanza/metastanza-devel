# Table with pagination

## MetaStanza の表データにおけるカラム設定

MetaStanza の[Pagination table](https://togostanza.github.io/metastanza/pagination-table.html)において、表データのカラムの設定をするためには「columns」の Parameter を設定します。

columns は、以下のように JSON 形式で設定します。

```
[
  {
    "id": "id",
    "label": "Accession",
    "link": "uniprot",
  },
  {
    "id": "mnemonic",
    "label": "Mnemonic"
  },
  {
    "id": "name",
    "label": "Proteinname",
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
    "label": "Subcellularlocation",
    "link": "location_uniprot",
    "target": "blank",
    "type": "category",
    "rowspan": true,
    "lineClamp": 1
  }
]
```

各オブジェクトが、ひとつのカラムに該当します。

Pagination table において上記のようにカラムを指定した場合、以下のように表示されます。

columns に設定する JSON をカスタマイズすることで、以下の項目を指定することができます。

### カラムの表示順番

オブジェクトが記載された順番で、Pagination table のカラムが並びます。

### 各カラムの設定

Pagination table の各カラムにおいて、以下の項目を設定することができます。

- `id` （必須）
  - 該当のカラムに割り当てたいプロパティの Key 名を記載します。
- `label` （必須）
  - カラムの表示名を記載します。
- `link` （任意）
  - カラムの文字上にリンクを貼りたい場合に設定します。リンク情報を持つプロパティの Key 名を記載します。
- `target` （任意）
  - カラムにリンクを貼る場合の、target 属性を設定することができます。先頭の `_` を付けずに書きます（スタンザが `_` を付けます。例：`blank` → `_blank`）。target が指定されていない場合は、`blank` が適用されます。
    - `blank` ：常に名前無しのウィンドウを新規に開いて、そこに表示します。
    - `self` ：自分自身のウィンドウ(フレーム)に表示します。
    - `top` ：ウィンドウがフレームに分割されていれば、分割を全て解除して、そこに表示します。
    - `parent` ：ウィンドウがフレームに分割されていれば、1 段だけ分割を解除して、その親フレームに表示します。
- `class` （任意）
  - カラムに任意の class 名を付与したい場合に、その class 名を設定します。
- `type` （任意）
  - カラムのデータ型を記載します。指定できるデータ型は以下のとおりです。指定されるデータ型に応じて、カラムごとの検索 UI が適切なものに変わります。
    - 文字列 (デフォルト)
      - type が記載されていない場合は、文字列データとして解釈されます。文字列データが格納されるカラムの検索 UI は、以下のようなテキスト検索になります。
    - `number` 数値
      - 数値データが格納されるカラムの検索 UI は、以下のように数値の範囲指定可能なスライダーになります。テキストによって範囲指定を行うこともできます。
    - `category` カテゴリカルデータ
      - カテゴリーの集まりからなるデータが想定される場合など、カテゴリカルデータの場合に指定します（例：血液型、性別など）。カテゴリカルデータが格納されるカラムにおいては、以下のようにチェックボックスによるフィルター機能が使用できます。
- `escape` （任意）
  - カラムのテキストをエスケープする・しないを boolean によって設定します。
    - 該当カラムのテキストを html タグとして解釈させたい場合、false を記載します。
    - escape が指定されていないカラムは、デフォルト値の true が適用されます。
- `rowspan` （任意）
  - 任意のカラムにおいて、同じ値が上下に並ぶ際にセルを結合することができます。
    - セルの結合（rowspan）する・しないを boolean で設定します。rowspan が指定されていないカラムは、デフォルト値の false が適用されます。
- `lineClamp`（任意）
  - カラムの文字を省略したい場合に設定します。最大行数を指定し、省略箇所は「…」クリックで開閉できます。
- `charClamp`（任意）
  - カラムの文字を省略したい場合に設定します。最大文字数を指定し、省略箇所は「…」クリックで開閉できます。
- `align`（任意）
  - 任意のカラムにおいて、横方向の配置を設定できます。
    - 左揃え（デフォルト）
    - `center` ：中央揃え
    - `right` ：右揃え
- `fixed`
  - 固定したいカラム数を指定できます。指定した場合、一番左から指定した数分のカラムが固定されます。
- `sprintf`（任意）
  - 指定に合わせて目的のフォーマットに変換したい場合に設定します。詳細な設定項目は[こちら](https://www.npmjs.com/package/sprintf-js)をご確認ください。

## 表示・検索・ソート用データの分離

`data-type` が `json` の場合、セルの値に、表示用・検索用・ソート用のデータを別々に指定できます。

### セルの書き方

| 書き方                       | 例                                                                            | 意味                                         |
| ---------------------------- | ----------------------------------------------------------------------------- | -------------------------------------------- |
| 文字列・数値（従来の形式）   | `"Pathogenic"`                                                                | 表示・検索・ソートのすべてに同じ値を使います |
| `display` を持つオブジェクト | `{ "display": "<span>Pathogenic</span>", "search": "Pathogenic", "sort": 1 }` | 表示・検索・ソートに別々の値を使います       |

- `display`（必須）：表示に使う値です。`escape: false` の列では HTML として表示されます。
- `search`（任意）：検索（全列検索・列ごとの検索・数値の範囲・カテゴリのフィルター）に使う値です。省略すると `display` の値を使います。
- `sort`（任意）：ソートに使う値です。省略すると `display` の値を使います。
- 従来の形式の JSON も、変更なしでそのまま使えます。1 つの列の中で、従来の形式と新しい形式を混ぜて書くこともできます。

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

この JSON に合わせる `columns` の例です。`status` の列は `type: "category"` なので、見出しにフィルター（▼）が表示されます。

```json
[
  { "id": "name", "label": "Name" },
  { "id": "status", "label": "Status", "escape": false, "type": "category" },
  { "id": "score", "label": "Score", "type": "number", "sprintf": "%.2e" }
]
```

### サンプルデータで試す

このページの「Parameters」タブで、`data-url` と `columns` を次の値にすると、サンプルデータで動きを確認できます。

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

次のように動きます。

| 操作                             | 結果                                                      |
| -------------------------------- | --------------------------------------------------------- |
| Status の見出しのフィルター（▼） | 一覧に `High` / `Middle` / `Low` が表示される（`search`） |
| Status のソート                  | `sort` の値の順（High → Middle → Low）に並ぶ              |
| Score のソート                   | `sort` の数値の順に並ぶ                                   |
| 検索欄に `strong`                | 0 件になる（HTML のタグは検索の対象外）                   |
| 検索欄に `Delta`                 | Delta の行が表示される（`name` の `search`）              |

### 注意点

- カテゴリ（`type: "category"`）のフィルターの一覧には、`search` の値が表示されます。
- `sprintf` は `display` の値にだけ適用されます。`search` / `sort` を省略した場合は、`sprintf` を適用した後の表示用の値が検索・ソートに使われます。数値の順に正しく並べたい場合は、`sort` に数値を指定してください。
- `link` で指定するリンク先の項目には、URL を文字列で書くことをおすすめします（オブジェクトで書いた場合は `display` の値を使います）。
- データのダウンロード（JSON / CSV / TSV）では、新しい形式のセルは `search` の値（省略した場合は `display` の値）で出力されます。
