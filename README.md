# undrian.com

This is the original iWeb site, rebuilt so it can be edited. Every page is at its old address
(`bdt_camp.html`, `pen_index.html`, ...), with the same words, pictures and links, and the same layout.
On a phone, each page turns into one column.

GitHub Pages builds the site from these files. Nothing needs installing.

## Editing a page

Each page is one file, named like the page (`bdt_camp.html`).

- The lines between the two `---` at the top are the page settings: the browser tab title,
  the page height, and the buttons at the bottom (`nav`: each button's label and the page it opens).
- Under them, each piece of the page is one line or block:
  - `<div class="e t" ...>` holds text. Edit the words between `<p>` and `</p>`.
  - `<span class="e im" ...>` or `<a class="e im" ...>` holds a picture (`<a>` when it is a link).
  - `<div class="e embed" ...>` holds a video or sound player.
- `--x`, `--y`, `--w`, `--h` are where the piece sits and how big it is,
  in the pixels of the old 1000-pixel-wide page. Change them to move or resize it.

Pictures for a page are in the folder of the same name (`bdt_camp_files/`).

## Adding a page

Copy a page that looks like the one you want, give the copy a new name, change its words, pictures
and buttons, and link to it from another page (`<a href="new_page.html">`).

## Removing a page

Delete its file and its `_files` folder, and remove the links to it from other pages.

## post-CVA work

`post-cva-work.html` shows the pieces listed in `_data/post_cva_work.yml`, newest first.
Each line has the title, the file name from the Google Drive folder "post-CVA work",
and the file's Drive id. A picture with that file name in the `post-cva-work/` folder is shown
from the site; any other is shown from Google Drive. To add a piece: put the picture in
`post-cva-work/` and add a line for it.

## Fonts

The pages ask for Century Gothic, as the iWeb site did. Where it isn't installed they use
URW Gothic (in `assets/fonts/`, see `URW-LICENSE.txt`), which has the same letter widths.
