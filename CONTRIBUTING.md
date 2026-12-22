# How to add or edit a meme

## With the form

1. Download `index.html` and open it in your browser.
2. Paste a [GitHub token](https://github.com/settings/personal-access-tokens/new) limited to this repository, with **Contents** and **Pull requests** read and write permissions. It is stored only in your browser.
3. Choose "Add a new meme" or a meme to edit, fill in the fields and draw the boxes on the image.
4. Press the button: it opens a pull request, to be reviewed and merged.

The form needs write access to the repository. If you don't have it, fork the repository, edit the files by hand and open a pull request.

## By hand

Each meme has two files with the same name, lowercase with hyphens: `templates/<name>.json` and `images/<name>.<extension>`.

```json
{
  "name": "Drake Yes No",
  "aliases": ["drake", "drakeposting"],
  "description": "What the picture shows.",
  "usage": "When to use it, in plain words.",
  "image": { "file": "images/drake-yes-no.png", "width": 446, "height": 698 },
  "boxes": [
    { "role": "the rejected option", "x": 0, "y": 0, "w": 1, "h": 0.2 },
    { "role": "the preferred option", "x": 0, "y": 0.8, "w": 1, "h": 0.2 }
  ]
}
```

- `boxes` are listed in reading order. `x` and `y` are the top left corner, `w` and `h` the size, all as fractions of the image (0 to 1).
- `role` says what to write there.
- Name, aliases, description, usage and roles are written in **English**.
- `aliases` is optional, all the other fields are required.

## What not to include

Text copied from other sites: write description and usage in your own words.
