# meme-dataset

An open catalogue of meme templates, with the metadata needed to search and fill them: name, aliases, description, when to use it, where the text goes and, for some, where a picture of your own can go.

Built for bots and apps that find or create memes from a sentence.

## Layout

```
templates/drake-yes-no.json   # the data of one meme
images/drake-yes-no.png       # its image
index.html                    # page to browse, search, add and edit memes
```

## Reading meme dates

`origin.date` gives the earliest documented use of the meme format. When that date is unknown, `origin.documentedBy` may give a year by which the meme already existed. For example, `"documentedBy": "2014"` means the meme could have originated in 2014 or earlier. See [Origin](CONTRIBUTING.md#origin) for examples.

## Adding or editing a meme

Use the [meme page](https://wornairz.github.io/meme-dataset/): there is nothing to install. It also lets you browse and search every meme. The data format and the details are in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The metadata is released under [CC BY 4.0](LICENSE). The images are **not** covered by this license: see [NOTICE.md](NOTICE.md).
