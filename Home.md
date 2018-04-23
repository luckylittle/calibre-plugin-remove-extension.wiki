# Welcome to the calibre-plugin-remove-extension wiki!

## Why does it exist?

I was looking for ways how to extract ebooks from [Safari books online](http://techbus.safaribooksonline.com/).

During my research, i found that there is a way how to export the books on your phone and then turn it into retail `*.epub` quite easily. This page explains step-by-step how to do this and how this plugin fits in the whole picture.

## Requirements

* [Safari books online](http://techbus.safaribooksonline.com/) subscription
* Rooted Android phone
* [Safari To Go app](https://play.google.com/store/apps/details?id=com.safaribooksonline)
* [ES File Explorer File Manager](https://play.google.com/store/apps/details?id=com.estrongs.android.pop)
* [safari2go.sh](https://gist.github.com/luckylittle/42c71d1f7b701aa964919148b1805795)
* [Calibre](https://github.com/kovidgoyal/calibre/releases)
* [Sigil-Ebook](https://github.com/Sigil-Ebook/Sigil/releases)
* This plugin
* Bash

## Instructions

1. In your Safari android app, download/add the book to `Offline Bookbag`. You can only have three at a time!

2. Copy folder `/data/media/0/Android/data/com.safaribooksonline/files/zips/<USERID?>-<EBOOKID>-xhtml/` from your Android phone to your computer. That is where the offline book is stored.

3. Use [this](https://gist.github.com/luckylittle/42c71d1f7b701aa964919148b1805795) bash script to prepare files for import to Calibre. Run this script inside the `<USERID?>-<EBOOKID>-xhtml/` folder:

a)

```bash
.
├── 9781457191435
└── images
    └── 9781457191435
        └── assets
            └── images
metadata
publisher-style.css
safari2go.sh
```

b)

You should end up with:

```bash
.
├── 9781457191435
├── css
├── fonts
└── images
    └── 9781457191435
        └── assets
            └── images
cover.xhtml
metadata
safari2go.sh
```

4. Use `ebook-edit` binary, go to **Calibre** -> **File** - **Create new, empty book**.

a)

![Calibre ebook editor](https://i.imgur.com/kY63j4E.png)

b)

![Create a new book](https://i.imgur.com/a5MxTSg.png)

5. Go to **Tools** - **Arrange into folders** and use the same structure as the above zip/folder!

6. Import (x)html and images.

7. Use my plugin to remove the extensions (rename back to `_xhtml` and `_html`).

8. Sort files based on the metadata (so chapters are in the correct order).

9. Right-click on the cover image and select `This is ebook cover`.

10. Export this ebook to `epub`, `pdf` and `mobi`.

11. Open the `epub` in Sigil to make it compatible with Google Play Books.

***

To do:

* Add screenshots

* Add more details to instructions

***

[_v1.0_]