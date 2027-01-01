# project-newtab

A new tab page inspired by a certain rhythm game's website. (Made with AI)

**[Open the live page](https://sakaneetot-sketch.github.io/project-newtab/)**

## Features

- **Search bar:** switch between Google, DuckDuckGo and Bing, or add your own search engines.
- **Quick links:** add, edit, reorder and remove links, or restore the defaults.
- **Background:** pick a color or upload an image, and adjust its brightness.
- **Light and dark themes:** follows your system setting.
- **Phones and desktops:** the layout adapts to the screen size.

## Use it

Open the [live page](https://sakaneetot-sketch.github.io/project-newtab/), or download `index.html` and open it in your browser. There is nothing to build or install.

To see it whenever you open your browser, set the page's address as your homepage or startup page in the browser's settings. Some browsers need an extension to replace the new tab page itself.

## Add a search engine

1. Select the pencil button next to the search engines.
2. Select **Add search engine**.
3. Enter a name and the engine's search address, with `{query}` where the search term goes. For example:

   ```
   https://en.wikipedia.org/w/index.php?search={query}
   ```

## Your data

Your search engines, links and background are saved in your browser's local storage. They don't sync between devices, and clearing the site's data removes them.

The page loads its fonts from Google Fonts. Searches go to the search engine you select.

## License

[MIT](LICENSE)
