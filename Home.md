# Welcome to the calibre-plugin-remove-extension wiki!

## Why does it exist?

I was looking for ways how to extract ebooks from [Safari books online](http://techbus.safaribooksonline.com/).

During my research, i found that there is a way how to export the books on your phone and then turn it into retail `*.epub` quite easily. This page explains step-by-step how to do this and how this plugin fits in the whole picture.

## Requirements

* [Safari books online](http://techbus.safaribooksonline.com/) subscription
* Rooted android phone
* [Safari To Go app](https://play.google.com/store/apps/details?id=com.safaribooksonline)
* [ES File Explorer File Manager](https://play.google.com/store/apps/details?id=com.estrongs.android.pop)
* [Calibre](https://github.com/kovidgoyal/calibre/releases)
* [Sigil-Ebook](https://github.com/Sigil-Ebook/Sigil/releases)
* This plugin
* Bash

## Instructions

1. In your Safari app, download the book to `Offline Bookbag`. You can only have three at a time.
2. Copy folder `/data/media/0/Android/data/com.safaribooksonline/files/zips/<USERID?>-<EBOOKID>-xhtml/` from your Android phone to your computer.
3. Use the bash script on the bottom to prepare files for import to Calibre.
4. Use `ebook-edit` binary, go to **Calibre** -> **File** - **Create new, empty book**.
5. Go to **Tools** - **Arrange into folders** and use the same structure as the above zip/folder!
6. Import (x)html and images.
7. Use my plugin to remove the extensions (rename back to `_xhtml` and `_html`).
8. Sort files based on the metadata (so chapters are in the correct order).
9. Right-click on the cover image and select `This is ebook cover`.
10. Export this ebook to `epub`, `pdf` and `mobi`.
11. Open the `epub` in Sigil to make it compatible with Google Play Books.

```bash
#!/bin/bash

bookid=$(find . -maxdepth 1 -regextype sed -regex ".*/[0-9]\+" | tr -d './')

echo "Fix the font's URL of ${bookid}..."
sed -i -e 's#\/getfile#http:\/\/my.safaribooksonline.com\/getfile#g' publisher-style.css

echo "Download the fonts for ${bookid}..."
mkdir -p fonts
mkdir -p css
rm jquery.js

for i in $(sed -ne 's#.*\(http[^"]*\).*);#\1#p' publisher-style.css | tr -d '\r')
do
    wget -d ${i} -O fonts/${i##*/} | tr -d '\r' 
done

mv publisher-style.css css/style.css

echo "Rename _xhtml and _html in ${bookid}..."
find . -name "*_xhtml" -exec sh -c 'mv "$1" "${1%_xhtml}.xhtml"' _ {} \;
find . -name "*_html" -exec sh -c 'mv "$1" "${1%_html}.html"' _ {} \;
find . -name '*_html_2' -exec rename -v _html_2 _2.html {} \;

echo "Remove javascript from (x)html files..."
# This:
# <a href="javascript:___MoveTo('9781457191435/07_foreword_1_xhtml','')" data-ajax="1">
# or
# <a href="javascript:___MoveTo('9780134771922/ch11_xhtml','ch11')" data-ajax="1">
# Will need to become:
# <a href="07_foreword_1_xhtml">
sed -i -e "s#javascript:___MoveTo('${bookid}/##g" ${bookid}/*.*html
sed -i -e "s#','.*')\"#\"#g" ${bookid}/*.*html
sed -i -e "s# data-ajax=\"1\"##g" ${bookid}/*.*html

echo "Beautify XML metadata of ${bookid}..."
#sudo yum install -y libxml2
xmllint --format metadata > metadata.xml
mv metadata.xml metadata

echo "Create cover page"
cat <<'EOF' >> cover.xhtml
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <title>Cover</title>
    <style type="text/css"> img { max-width: 100%; } </style>
  </head>
  <body>
    <div id="cover-image">
      <img src="cover.jpg" alt="Cover"/>
    </div>
  </body>
</html>
EOF

echo "Done!"
```




***
To do:
* Add screenshots
* Add more details to instructions