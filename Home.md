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
* [My plugin](https://github.com/luckylittle/calibre-plugin-remove-extension)
* Bash

# !DO NOT SHARE THESE EBOOKS, THE PICTURES CONTAIN UNIQUE WATERMARKS!

## Instructions

1. In your Safari android app, download/add the book to `Offline Bookbag`. You can only have three at a time!

![Add to...](https://i.imgur.com/CFVarCE.jpg)

2. Use ES File Explorer to copy folder `/data/media/0/Android/data/com.safaribooksonline/files/zips/<USERID?>-<EBOOKID>-xhtml/` (That is where the offline book is stored) from your Android phone to a different folder and then to your computer.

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

b) You should end up with:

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

4. Use `ebook-edit` Calibre binary, go to **Calibre** -> **File** - **Create new, empty book**.

a)

![Calibre ebook editor](https://i.imgur.com/kY63j4E.png)

b) Look up author and title in `metadata` file. Enter it here:

![Create a new book](https://i.imgur.com/a5MxTSg.png)

5. Import all `xhtml`/`html` files, import `css` file, import all images:

a)

![Imported text](https://i.imgur.com/ApXXnvE.png)

b) Remove default `start.xhtml`

6. Then go to **Tools** - **Arrange into folders** and use the same structure as the folder structure:

![Arrange into folders](https://i.imgur.com/Myg0oj2.png)

7. Use my plugin to remove the extensions of the Text files (rename back to `_xhtml` and `_html` without real extension).Sort files based on the metadata (look at `<spine>` section) (so chapters are in the correct order). Unfortunately this is manual step:

![After extension removal and sorting](https://i.imgur.com/7HLZExd.png)

_Note: Step 7 will ensure pictures will be correctly linked in `xhtml` files._

8. Go back to **Tools** - **Arrange into folders** and remove the Text section:

![Arrange into folders #2](https://i.imgur.com/W3i8CJZ.png)

_Note: Step 8 will ensure chapters and links between `xhtml` are correct._

9. Right-click on the cover - usually first `xhtml` and select `Mark [____] as cover page`. Save the ebook.

10. Go to Calibre, import the file and make sure the ebook has a visible cover (if it does not, you did something wrong) and eventually you can also download missing metadata (`Ctrl+D`):

![Calibre](https://i.imgur.com/B8v3gDx.png)

[Optional] 11. You can now **Right-click** - **Convert books** - **Convert individually** and turn your `epub` to `mobi` and `pdf`.

[Optional] 12. Open the `epub` in Sigil, press `F7` to validate everything, save the new `epub` to make it compatible with Google Play Books (which sometimes have problems with ebooks from Calibre):

![Sigil](https://i.imgur.com/1RgdsBP.png)

_Note: I don't know what Sigil does differently (apart from different structure - e.g. `Text`, `Styles`, `Images`, `Fonts`, `Audio`, `Video`, `Misc`, `toc.ncx`, `content.opf`), but it works better with Google Play Books._

# !DO NOT SHARE THESE EBOOKS, THE PICTURES CONTAIN UNIQUE WATERMARKS!

***

To do:

* Add screenshots

* Add more details to instructions

***

[_v1.1_]