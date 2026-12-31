<p align="center"><img src="docs/icon.png" width="112" alt="Cytloro logo"></p>
<h1 align="center">Cytloro</h1>
<p align="center">A free reference manager that keeps your papers on your own computer.<br>For Mac and Windows. No account needed.</p>

![The Cytloro library](docs/library.png)

## Download

| Your computer | Download |
| --- | --- |
| **Mac with Apple silicon** (M1 or newer) | [**Cytloro-mac-apple-silicon.zip**](https://github.com/dr-jawad-ahmad/Cytloro/releases/latest/download/Cytloro-mac-apple-silicon.zip) |
| **Mac with an Intel processor** | [**Cytloro-mac-intel.zip**](https://github.com/dr-jawad-ahmad/Cytloro/releases/latest/download/Cytloro-mac-intel.zip) |
| **Windows** (64-bit) | [**Cytloro-windows.zip**](https://github.com/dr-jawad-ahmad/Cytloro/releases/latest/download/Cytloro-windows.zip) |

Not sure which Mac you have? Open the Apple menu and choose **About This Mac**. If the chip is called Apple M1, M2 and so on, take the first one.

All versions are on the [releases page](https://github.com/dr-jawad-ahmad/Cytloro/releases).

## Install on a Mac

Needs macOS 13 or newer.

1. **Install Python** (free, one time). Download it from [python.org/downloads](https://www.python.org/downloads/) and run the installer.
2. **Download** the Cytloro zip for your Mac and double-click it to unpack it.
3. **Move** `Cytloro` into your **Applications** folder and double-click it.
4. **The first time, macOS blocks it**, because the app isn't signed with a paid Apple developer account. Click **Done**, then open **System Settings → Privacy & Security**, scroll down to the message about Cytloro and click **Open Anyway**.

After that, Cytloro opens like any other app.

## Install on Windows

Needs 64-bit Windows 10 or newer.

1. **Install Python** (free, one time). Download it from [python.org/downloads](https://www.python.org/downloads/) and run the installer. If you see a box called **Add python.exe to PATH**, tick it.
2. **Download** `Cytloro-windows.zip`, right-click it and choose **Extract All**.
3. **Move** the `Cytloro` folder somewhere permanent, such as Documents. Keep everything in the folder together.
4. **Double-click** `Cytloro.exe`. The first time, Windows may show "Windows protected your PC", because the app isn't signed. Click **More info**, then **Run anyway**.

## What it does

- **Collect papers.** Add them by DOI, drop in PDFs, or search for papers from inside the app. The built-in browser saves any PDF you open.
- **Bring your library with you.** Import from Zotero, including folders, tags, notes and PDF highlights, or from BibTeX and RIS files.
- **Read and annotate.** Highlight, underline, draw and add notes in the PDF reader, and view two papers side by side.
- **Stay organised.** Use folders, tags, star ratings and a reading status, and search the full text of your PDFs.
- **Cite.** Make a bibliography in APA, IEEE, Nature, Vancouver and more than 30 other styles, or add any [CSL style](https://www.zotero.org/styles).
- **Cite in Microsoft Word.** In Cytloro, choose **File → Microsoft Word Plugin → Install Word Plugin…**. Keep Cytloro open while you cite.
- **Summarise.** A free built-in summary works offline. You can also connect a local AI model through LM Studio or Ollama.

![Highlighting in the PDF reader](docs/reader.png)

![Creating a bibliography](docs/cite.png)

## Where your data is

Your library is in a folder called `Cytloro` inside your user folder. It holds the database and your PDFs, so backing up that folder backs up everything. To use the same library on a Mac and a PC, open **Settings → Library location** and pick a folder in Google Drive, OneDrive, iCloud or Dropbox. Use it on one computer at a time.

Cytloro goes online to look up papers, find free PDFs and open web pages. Those lookups use services such as Crossref and OpenAlex.

## If something goes wrong

- **Cytloro says it couldn't start, or asks for Python:** install Python as in step 1, then open Cytloro again.
- **Anything else:** [open an issue](https://github.com/dr-jawad-ahmad/Cytloro/issues) and say whether you use Mac or Windows.

This is an early version. The Word plugin, the Windows app and the Intel Mac app haven't been tested on real computers yet, so reports are welcome.

## Licence

Cytloro is free to download and use, at home and at work. Please don't sell it or publish changed versions. See the [licence](LICENSE.txt). Included software and citation styles keep [their own licences](THIRD_PARTY.md).
