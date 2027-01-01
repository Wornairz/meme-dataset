# How to add or edit a meme

## With the page

The [meme page](https://wornairz.github.io/meme-dataset/) lets you browse and search every meme, and add or edit one. It has two modes:

- **This computer** (Chrome, Edge or another Chromium browser): open `index.html` from your clone, choose the repository folder once, and saving writes `templates/<name>.json` and the image straight into it. Commit them with git afterwards. No token needed.
- **GitHub**: the default on the published page. Reading needs nothing; saving commits to `main`, which needs write access and a [GitHub token](https://github.com/settings/personal-access-tokens/new) limited to this repository, with **Contents** read and write permission. The token is stored only in your browser.

To add a meme, press "Add a meme", drop the image, fill in the fields and say where the text goes. To edit or remove one, open it and press "Edit" or "Delete".

If you don't have write access to the repository, fork it, use the page in "This computer" mode on your fork (or edit the files by hand) and open a pull request.

## By hand

Each meme has two files with the same name, lowercase with hyphens: `templates/<name>.json` and `images/<name>.<extension>`.

```json
{
  "name": "Drake Yes No",
  "aliases": ["drake", "drakeposting"],
  "description": "What the picture shows.",
  "usage": "When to use it, in plain words.",
  "image": { "file": "images/drake-yes-no.png", "width": 446, "height": 698 },
  "layout": {
    "boxes": [
      { "role": "the rejected option", "x": 0, "y": 0, "w": 1, "h": 0.2 },
      { "role": "the preferred option", "x": 0, "y": 0.8, "w": 1, "h": 0.2 }
    ]
  },
  "origin": { "date": null }
}
```

## Origin

`origin.date` records the earliest documented use of this particular meme format.
The source photo, film or illustration may be older, and the meme may have gone viral later.
Use `YYYY-MM-DD`, `YYYY-MM` or `YYYY` according to the precision the evidence supports.

**`origin.documentedBy` means the meme already existed by the specified year.**
Use this optional field when a dated record, such as a catalog entry, confirms
the format existed but its first use is unknown. Keep `date` set to `null`.

| Example | What we know |
| --- | --- |
| `"origin": { "date": "2014" }` | The earliest documented use dates to 2014. The month and day are unknown. |
| `"origin": { "date": null, "documentedBy": "2014" }` | The meme existed in 2014 and may have originated years earlier. |
| `"origin": { "date": null }` | We have no reliable date or year for the format. |

Use the earliest year you can confirm for `documentedBy` (`YYYY`). For example,
if a meme appears in catalogs from 2014 and 2019, use `"2014"`. You can include
it in a search for memes known to exist by the end of 2014. Exclude it from
counts of memes that originated in 2014.

In the editor, choose **First documented use**, **Documented by** or **Unknown**
under **Origin**. New templates start with **Unknown**. Saving keeps only the
selected value. When editing JSON by hand, remove `documentedBy` when you fill
in `date` with a documented first use.

Sorting by date uses `date` when available, otherwise `documentedBy`. Templates
with neither value count as the oldest. A year sorts before specific dates in
that year in ascending order, with alphabetical order for ties.

## Layout

`layout` says where the text goes. It has `ttbt`, `boxes`, or both when the meme works either way.

`ttbt` (top text, bottom text) is the classic caption: no coordinates, the text is placed at the top and at the bottom of the image. Say what goes on each line. If the meme only uses one line, leave out the other.

```json
"layout": {
  "ttbt": { "top": "the setup", "bottom": "the punchline" }
}
```

`boxes` is for text that belongs in a specific spot: on a person, a sign, a panel.

- They are listed in reading order. `x` and `y` are the top left corner, `w` and `h` the size, all as fractions of the image (0 to 1).
- `role` says what to write there.
- `angle` (optional) tilts the box around its center, in degrees, counterclockwise: use it for text on a tilted sign or sheet. Keep the box inside the surface the text is written on.

## Pictures

`pictures` is optional. It says where a user's own picture can go, on memes where that makes sense.

```json
"pictures": [
  {
    "role": "Drake",
    "kind": "face",
    "boxes": [
      { "x": 0.08, "y": 0.11, "w": 0.09, "h": 0.14 },
      { "x": 0.25, "y": 0.6, "w": 0.1, "h": 0.14, "angle": 12 }
    ]
  }
]
```

- One entry per picture the user can give, with one box for each panel where that character appears.
- `kind` is `face` (the picture replaces that face) or `object` (the picture is placed in an empty spot, standing on the bottom of the box).
- A face box goes from the forehead to the chin. `angle` (optional) is how tilted the head is, in degrees, counterclockwise.
- Coordinates are fractions of the image, like text boxes.

## Rules

- Name, aliases, description, usage and roles are written in **English**. The one exception is the name and aliases of a local meme: see below.
- `aliases`, `pictures` and `language` are optional, all the other fields are required.

## Local memes

Some memes only work in one language, usually because they are a quote. They have a `language` field with its two-letter code (`it`, `es`, `pt`, ...), and they keep their original words:

- `name` is the original one, as people write it (`No lo sé Rick, parece falso`). The file name is the same name without accents or punctuation.
- `aliases` holds the other ways people call it, in the original language, and an English translation of the name.
- `description`, `usage` and roles are in English, like everywhere else.

In the page's editor, choose it under **Language**. Memes known across languages have no `language` field: leave **All languages**.

## What not to include

Text copied from other sites: write description and usage in your own words.
