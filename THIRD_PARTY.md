# Software and data that Cytloro includes

These parts belong to their authors and keep their own licences. Paths are inside the app's `resources/app` folder (on a Mac: `Cytloro.app/Contents/Resources/app`).

| Part | Where | Licence |
| --- | --- | --- |
| [citeproc-js](https://github.com/Juris-M/citeproc-js) 2.5.0, © 2009-2019 Frank Bennett | `static/vendor/citeproc` | CPAL 1.0 (`CPAL-1.0.txt`) |
| [PDF.js](https://github.com/mozilla/pdf.js), © Mozilla | `static/vendor/pdfjs` | Apache 2.0 (`LICENSE`) |
| [node-forge](https://github.com/digitalbazaar/forge), © Digital Bazaar | `electron/vendor` | BSD 3-Clause (`forge-LICENSE.txt`) |
| [CSL citation styles](https://github.com/citation-style-language/styles) and [locales](https://github.com/citation-style-language/locales), by the authors named in each file | `static/styles`, `static/vendor/citeproc` | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| [Electron](https://github.com/electron/electron) and Chromium | the rest of the app | MIT and others (`LICENSE.electron.txt`, `LICENSES.chromium.html`) |

citeproc-js is available under CPAL 1.0 or AGPL 3.0, and Cytloro uses it under CPAL 1.0. Its full source code is in every download, in `static/vendor/citeproc/citeproc.js`. The one change, made in December 2026, is a short wrapper at the start and end of the file so that it loads in a browser. You may use, change and share that file under the CPAL.
