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
  }
}
```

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

## Rules

- Name, aliases, description, usage and roles are written in **English**.
- `aliases` is optional, all the other fields are required.

## What not to include

Text copied from other sites: write description and usage in your own words.
