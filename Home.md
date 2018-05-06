# Welcome to the calibre-plugin-remove-extension wiki!

## Why does it exist?

I was looking for ways how to extract ebooks from [Safari books online](http://techbus.safaribooksonline.com/) so i can read them on other devices. _Please note this is the OLD portal and not the NEW [O'Reilly Safari](https://www.safaribooksonline.com/)!_

During my research, i found that there is a way how to export the files on your phone and then turn it into retail ebooks with little effort. This page explains step-by-step how to do this and how this plugin fits in the whole picture.

## Requirements

* [Safari books online](http://techbus.safaribooksonline.com/) account/subscription
* Rooted Android phone
* [Safari To Go app v1.9.1](https://play.google.com/store/apps/details?id=com.safaribooksonline)
* [ES File Explorer File Manager v1.1.2](https://play.google.com/store/apps/details?id=com.estrongs.android.pop)
* [safari2go.sh](https://gist.github.com/luckylittle/42c71d1f7b701aa964919148b1805795) - you'll need to have `xmllint`, `sed`, `wget`, `find`
* [Calibre v3.21](https://github.com/kovidgoyal/calibre/releases)
* My plugin [calibre-plugin-remove-extension v0.0.2](https://github.com/luckylittle/calibre-plugin-remove-extension) (To install go to Preferences → Advanced → Plugins → Load plugin from file)
* [Sigil-Ebook v0.9.9](https://github.com/Sigil-Ebook/Sigil/releases)
* Bash

# !DO NOT SHARE THESE EBOOKS IN THE PUBLIC, THE PICTURES CONTAIN UNIQUE WATERMARKS!

## Instructions

1. First of all, in your Safari android app, download/add the desired book to your `Offline Bookbag`. _Note: You can only have three at a time!_

<img src="https://i.imgur.com/CFVarCE.jpg" width="300">

<br><br>

2. Use ES File Explorer to copy folder `/data/media/0/Android/data/com.safaribooksonline/files/zips/<USERID?>-<EBOOKID>-xhtml/` (that is where the offline book is stored) from your Android phone to a different folder and then to your computer. There are many ways how to do it: i typically highlight the bookbag folder inside `../zips/`, select `Copy to`, choose `Downloads` folder on my phone. Once it is copied, i then go to `Downloads`, highlight the folder again, select `Compress` and zip it up. I transfer this zip file to my network share within the same app. Nice and easy, i don't even need USB cable. I then delete `Offline Bookbag` in the Safari app.

<br><br>

3. Use [this](https://gist.github.com/luckylittle/42c71d1f7b701aa964919148b1805795) bash script to prepare files for import to Calibre. Copy and run this script inside the `<USERID?>-<EBOOKID>-xhtml/` folder:

a) The folder structure looks like this at the beginning:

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

b) Execute the script:

```bash
lmaly@lmaly  ~/Downloads/1234567-9781457191435-xhtml  ./safari2go.sh
```

c) You should end up with:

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

<br><br>

4. Run `ebook-edit` (Calibre binary), then go to **Calibre** -> **File** - **Create new, empty book**.

a) Ebook editor looks like this:

![Calibre ebook editor](https://i.imgur.com/kY63j4E.png)

b) Look up author(s) and title in `metadata.opf` file. Enter it in the next step:

<img src="https://i.imgur.com/a5MxTSg.png" width="300">

<br><br>

5. Import all `xhtml`/`html` files and remove the default `start.xhtml` (comes with empty ebook by default) - **File** - **Import files into book**:

a) Main window:

![Imported text](https://i.imgur.com/ApXXnvE.png)

b) Open `metadata.opf` in **Miscellaneous** and replace everything between `<manifest>` and `</manifest>` with what is in generated `spine.xml` file.

<br><br>

6. Use [my plugin](https://github.com/luckylittle/calibre-plugin-remove-extension) to remove the extensions of the Text files (rename back to `_xhtml` and `_html` - no extension).

_Note: This step will ensure chapters are in the correct order._

a) After extension removal and sorting:

![After extension removal and sorting](https://i.imgur.com/7HLZExd.png)

b) Now import `images`, `css` style(s), `fonts` - **File** - **Import files into book**

<br><br>

7. Then go to **Tools** - **Arrange into folders** and use the same structure as the folder structure (step `3. c)`):

![Arrange into folders](https://i.imgur.com/Myg0oj2.png)

_Note: Step 7 will ensure pictures will be correctly linked in `xhtml`/`html` files & chapters and hyperlinks between `xhtml`/`html` are correct._

<br><br>

8. Right-click on the cover - usually first `xhtml` and select `Mark [____] as cover page`.

<br><br>

9. Press `F7` to check/validate the book. Ignore warnings `Invalid id` and `mimetype does not match its extension`. All other errors could be a problem and you might need to fix it manually. Save the ebook.

<br><br>

10. Go to Calibre, import the file and make sure the ebook has a visible cover (if it does not, you did something wrong). Open the book and visually check if everything is correct - are the links working? Can you see the images? Is the TOC working? Eventually you can also download missing metadata (`Ctrl+D`):

![Calibre](https://i.imgur.com/B8v3gDx.png)

<br><br>

[_Optional_] 11. You can now **Right-click** - **Convert books** - **Convert individually** and turn your `epub` to `mobi` and `pdf`. Once again validate if the other format(s) are correctly converted. Are the links working? Can you see the images? Is the TOC working?

<br><br>

[_Optional_] 12. Open the `epub` in Sigil, press `F7` to validate everything, save the new `epub` to make it compatible with Google Play Books (which sometimes have problems with ebooks from Calibre):

![Sigil](https://i.imgur.com/1RgdsBP.png)

_Note: I don't know what Sigil does differently (apart from different structure - e.g. `Text/`, `Styles/`, `Images/`, `Fonts/`, `Audio/`, `Video/`, `Misc/`, `toc.ncx`, `content.opf`), but it works better with Google Play Books._

<br><br>

## Contributions

See the [Case study / comparison](https://github.com/luckylittle/calibre-plugin-remove-extension/wiki/Case-study---comparison) on this Wiki to understand what are the differences between retail Packt Publishing eBook and Safari eBook that was exported using this method. More improvements to [safari2go.sh](https://gist.github.com/luckylittle/42c71d1f7b701aa964919148b1805795) could be done in the future, as a result of this comparison.

# !DO NOT SHARE THESE EBOOKS IN THE PUBLIC, THE PICTURES CONTAIN UNIQUE WATERMARKS!

# SUPPORT THE AUTHORS IF YOU LIKE THEIR BOOKS!

***