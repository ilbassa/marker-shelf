# My Promarkers

[Italiano](README.md) | **English**

A web app to keep track of the Winsor & Newton Promarkers you own, browse them by colour family, lightness and saturation, and see which purchases would fill a gap in your collection.

It is a single HTML page: no installation, no account, no server. It is available in English and Italian: it follows your browser language, and you can switch with the button at the top.

## Features

- **Catalogue** of 189 colours: tap € if you own one, the heart if you want it.
- **Map** of lightness × saturation, with a family filter, or families × lightness or families × saturation: shows what you own, what is on your wishlist and which cells are still empty.
- **Filters** by family, lightness, saturation, name and code.
- **Wishlist**: tells you whether a colour fills a gap or you already own similar ones. Tap a heart on the map to remove it. The catalogue then shows a "Recently on wishlist" note, which you can dismiss.
- **Colour card**: note, "running low" flag, editable family and lightness.
- **Pairs**: put two of your colours side by side and save the ones that work well together, with a note.
- **Paste list** and **Copy list**: add colours in bulk from their codes or names.
- **Export and import** the whole collection as a `.json` file, from the Info page.

## Getting started

Open the page published with GitHub Pages, or download `index.html` and open it in your browser.

## Where your data is stored

Only in your browser (`localStorage`). Nothing is sent anywhere, and devices do not sync with each other. Clearing your browser data deletes the collection, and some browsers, such as Safari, may delete it if you do not open the page for several days. Export the `.json` file from time to time.

To move to another device: **Info → Export .json file**, transfer the file, then **Info → Import .json file** on the other device. If there is already data there, you can choose to merge or replace it.

## Where the colours come from

- Families and colour values are those of the Winsor & Newton website. The 16 colours the site only labels "New" are placed in the family of the most similar colour.
- Lightness comes from the last digit of the marker code: 7 in `B137`. Saturation is measured from the official colour value and has three levels: soft, normal and vivid. For greys, blacks, Storm Cloud and a few very pale colours, lightness is derived from the colour value. There are three lightness levels: light (8 and 9), medium (6 and 7) and dark (up to 5).
- On-screen colours are only a guide: trust the marker on your paper.

## License

[MIT](LICENSE). This is a hobby project, not affiliated with Winsor & Newton. Winsor & Newton and Promarker are trademarks of their respective owners.
