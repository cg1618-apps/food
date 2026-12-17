# What the app does

What is built, feature by feature. The pages are in `frontend.md`, the schema in
`data-model.md`, the routes in `api.md`, and what is still to build in
`to-do-next.md`.

## What it is for

**food** is a kitchen database. What it is meant to hold, in the owner's
words:

- an **ingredient library** — what an ingredient is, how to pick a good one,
  how to preserve it;
- **dishes** (料理) and **sauces** (醬料) — a dish in general, or a sauce or
  base used inside other dishes rather than eaten on its own — and their
  **recipes**, each one specific way of making the dish;
- a library of **what can be cooked**, with notes;
- the **cooking schedule** — a weekly plan, Saturday to Friday as the
  owner's sheet runs it: per day what to buy, what to thaw, four meals and
  the fruit;
- **what is in the kitchen right now**, with notes on each thing;
- a **dessert library** — cookies, candies, sweets — carrying health
  information;
- a **random picker**, for when nothing suggests itself;
- a **restaurant library**;
- **加熱** — how to heat or reheat a food: a frozen toast, a sausage,
  something for the microwave;
- **TBD** — a page of loose notes, a name and links each, related to nothing
  else in the app.

Two shapes run through that list and are worth naming early: most of it is a
**catalogue of entities with notes**, and a little of it — the schedule, what
is in the kitchen — is **state that changes daily**. They pull in different
directions, and the second is the one that makes this app more than a
reference work.

## What is built

Modules 1 and 2, with dishes, kitchen notes, the weekly schedule, 加熱 and TBD.

- **Ingredients** - names and aliases, a category tree, varieties under a
  parent, rating, labels, storage as a state x method grid with day ranges, a
  heating guide, links, galleries, the 待補 (`needs_detail`) stub backlog,
  and merge.
- **Category notes** - a category's own `description`, the family's notes
  (how to pick fresh chicken, how long it keeps), edited on 未來固定設定 and shown
  above the ingredient library when that category is chosen.
- **A name is a category or an ingredient, never both** - an ingredient
  saved under a category's name offers to convert the category into it (one
  transaction, previewed and fingerprinted); a category under an
  ingredient's name, or a recipe stub under a category's, is refused.
- **自製版** - an ingredient's homemade version, `homemade_dish_id` naming
  the dish that makes it (油蔥酥 the sauce for 油蔥酥 and 紅蔥油); the dish
  lists those ingredients as 市售版. Deleting the dish unlinks them.
- **Dishes** - a dish (料理) or a sauce (醬料) in general: names and aliases,
  kind, course, region, labels, serves-as, a description and a gallery; its
  recipes, and "used in" - the recipes whose lines or line alternatives
  name it, 替代 marking the alternative-only ones. A dish with recipes, one a
  line or an alternative names, or one a meal item on the schedule names
  cannot be deleted.
- **Recipes** - each one way of making a dish, with an optional name of its
  own and 其他版本 (the dish's other recipes); lines naming an ingredient, a
  dish, or a new stub or dish made by the save, each with any number of
  alternatives (或 - 雞腿 或 雞胸肉) naming the same kinds of target with
  their own amount and note, and steps (each a 步驟, 可省略
  or 備註), each in groups (a 未來固定設定 材料分組 / 步驟分組 value or a one-off name,
  rows dragged within and between them), sources with an author picked or
  made by the save, a status, an optional 難易度, methods, equipment, 保存 / 加熱 / 筆記 notes,
  galleries, "used in" for
  ingredients, and 常用 chips above the lines, under their 常用食材 groups'
  headings, that add an ungrouped line in a tap. A new
  recipe starts blank or as a copy of another recipe.
- **Authors** - a library of its own, 作者 in the nav beside 食譜 (`/authors`, searched by
  name, covers or a table with 食譜數): each author's page shows a gallery,
  the names, links (a name and a url each, in the owner's order), a 備註
  and the recipes whose sources name them, with a link to the recipe
  library filtered to them; one form edits all of it. Still a vocabulary
  underneath - 設定's 作者 tab adds, renames and deletes, and links each
  row to the form - and a delete is refused while a source names the
  author. A source's author on a recipe links to the author's page.
- **Kitchen notes** - bookmarks with a title, a kind, a link, a body, labels
  and a gallery.
- **The weekly schedule (排程)** - per date, four meals (早, 中, 下午, 晚),
  水果, the true-or-false marks 要買? / 早退冰? / 中退冰? / 晚退冰?, and 備註;
  each meal free text and any number of items, each a dish and optionally
  one of that dish's recipes; read two weeks at a time at `/schedule` (a
  table on a desktop, a card per day on a phone, a mark shown only when
  true) and edited a day at a time at `/edit/schedule`.
- **加熱** - a standalone page of heating notes, each a name and how to heat
  it, in the owner's order; read at `/heating`, edited in place at
  `/edit/heating`.
- **TBD** - a standalone page of entries, each an optional name and any
  number of links, in the owner's order; read at `/tbd`, edited in place at
  `/edit/tbd`.
- **搜尋, the universal search** - one box in the top bar (an icon that
  opens a full-width row on a phone) finding dishes, recipes, ingredients,
  notes, authors, 加熱 and TBD by their libraries' own matching, ranked
  exact, prefix, contains; a dropdown grouped by kind, and `/search` with
  every row's 編輯 link - which is how any entry is edited quickly, in place
  of media-style modify hubs.
- **The notebook UI** - 料理 · 食譜 · 作者 · 食材 · 筆記 · 加熱 · 排程 · TBD · 設定: the five libraries
  (search and filters in the URL, a sidebar or a
  phone drawer, covers or a table), the 搜尋 box in the top bar and its
  `/search` page, their detail pages, their add and edit forms with the gallery
  picker, one delete dialog, ingredient merge, 設定 for the vocabularies
  the owner keeps growing (labels, regions, source platforms, authors,
  equipment) and 圖片, the image library; and 未來固定設定 for the system
  options expected to become fixed (categories, 常用食材 - the recipe
  form's chips, an ordered pick of ingredients, ungrouped or in named
  groups dragged within and between - courses, recipe statuses, recipe
  difficulties (難易度), 材料分組, 步驟分組, cooking methods).

**The starting ingredient list is loaded by `i3import`**: 194 names from the
recipe document's ingredient lists, approved by the owner, read from
`alembic/import/ingredients.csv` and inserted as 待補 stubs, skipping any name
already in the library.
