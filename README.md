<a href="https://mangaki.app/"><img src="banner.jpg" alt="Jutsu Studio: Mangaki, a manga reader for iPhone and iPad, and the open-source tools around it" width="100%"></a>

<p align="center">
  <a href="https://github.com/jutsustudio/mangaki"><b>Mangaki</b></a> ·
  <a href="https://github.com/jutsustudio/tanaki">tanaki</a> ·
  <a href="https://github.com/jutsustudio/manga-translate">manga-translate</a> ·
  <a href="https://github.com/jutsustudio/novel-translate">novel-translate</a> ·
  <a href="https://github.com/jutsustudio/chapter-tracker">chapter-tracker</a> ·
  <a href="https://mangaki.app/blog/">Blog</a> ·
  <a href="https://mangaki.app/">mangaki.app</a>
</p>

Jutsu Studio makes Mangaki, a manga reader for iPhone and iPad, and the open-source tools around it: a tiny server for a folder of CBZ files, translators for manga pages and web novels, and a reading list you host yourself. None of them hosts or finds content, and all of them are free and MIT-licensed.

### Mangaki

<table>
<tr>
<td align="center" width="96"><img src="https://raw.githubusercontent.com/jutsustudio/mangaki/main/docs/logo.png" width="80" alt=""></td>
<td><a href="https://github.com/jutsustudio/mangaki"><b>Mangaki</b></a> <a href="https://github.com/jutsustudio/mangaki/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/mangaki?style=social" alt="Stars" align="absmiddle"></a><br>A calm reader for manga, manhwa and webtoons on iPhone and iPad. Import CBZ, EPUB and PDF from the Files app or connect your own Komga server, download chapters for offline reading, in 13 languages. No account, no ads, no analytics. iOS 17 or later.<br><br><a href="https://apps.apple.com/app/id6770254474"><b>App Store</b></a> · <a href="https://mangaki.app/">Website</a> · <a href="https://github.com/jutsustudio/mangaki">Source</a></td>
</tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/jutsustudio/mangaki/main/docs/screenshots/library.jpg" width="24%" alt="Library">
  <img src="https://raw.githubusercontent.com/jutsustudio/mangaki/main/docs/screenshots/series.jpg" width="24%" alt="Series page">
  <img src="https://raw.githubusercontent.com/jutsustudio/mangaki/main/docs/screenshots/reader.jpg" width="24%" alt="Reader">
  <img src="https://raw.githubusercontent.com/jutsustudio/mangaki/main/docs/screenshots/downloads.jpg" width="24%" alt="Downloads">
</p>

### Tools

Each tool works on its own, and together they cover the path from raw pages to the reader: manga-translate writes translated chapters as CBZ, tanaki serves a folder of CBZ files, and Mangaki reads from tanaki as from any Komga server. chapter-tracker remembers where you stopped in every series.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jutsustudio/tanaki"><img src="https://raw.githubusercontent.com/jutsustudio/tanaki/main/docs/hero.png" alt="tanaki"></a><br>
<a href="https://github.com/jutsustudio/tanaki"><b>tanaki</b></a> <a href="https://github.com/jutsustudio/tanaki/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/tanaki?style=social" alt="Stars" align="absmiddle"></a><br>
A tiny server for a folder of CBZ files that speaks Komga's API, so Mangaki and other Komga clients read from it unchanged. A 4 MB static binary that idles at 12 MB of RAM.<br>
<sub>Rust · <a href="https://github.com/jutsustudio/tanaki#quickstart">Docker</a> · <a href="https://mangaki.app/tanaki/">Website</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jutsustudio/manga-translate"><img src="https://raw.githubusercontent.com/jutsustudio/manga-translate/main/docs/hero.jpg" alt="manga-translate"></a><br>
<a href="https://github.com/jutsustudio/manga-translate"><b>manga-translate</b></a> <a href="https://github.com/jutsustudio/manga-translate/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/manga-translate?style=social" alt="Stars" align="absmiddle"></a><br>
Translates manga and manhwa pages on your own machine: finds the speech bubbles, reads Japanese or Korean, translates with any OpenAI-compatible API and letters the text back.<br>
<sub>Python · CUDA, Apple silicon or CPU · <a href="https://mangaki.app/manga-translate/">Website</a></sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/jutsustudio/novel-translate"><img src="https://raw.githubusercontent.com/jutsustudio/novel-translate/main/docs/hero.png" alt="novel-translate"></a><br>
<a href="https://github.com/jutsustudio/novel-translate"><b>novel-translate</b></a> <a href="https://github.com/jutsustudio/novel-translate/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/novel-translate?style=social" alt="Stars" align="absmiddle"></a><br>
Translates web novels chapter by chapter with any OpenAI-compatible chat model, a local one included: glossary-locked names, paragraph-count checks and an optional critic pass.<br>
<sub>Python · <a href="https://mangaki.app/novel-translate/">Website</a></sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/jutsustudio/chapter-tracker"><img src="https://raw.githubusercontent.com/jutsustudio/chapter-tracker/main/docs/hero.jpg" alt="chapter-tracker"></a><br>
<a href="https://github.com/jutsustudio/chapter-tracker"><b>chapter-tracker</b></a> <a href="https://github.com/jutsustudio/chapter-tracker/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/chapter-tracker?style=social" alt="Stars" align="absmiddle"></a><br>
Your own reading list for manga, manhwa, manhua and novels: status, chapter, rating and notes for every series, and a +1 ribbon for the next chapter. One Cloudflare Worker and a D1 database in your own account, on the free plan.<br>
<sub>TypeScript · Cloudflare Workers + D1 · <a href="https://github.com/jutsustudio/chapter-tracker#install">Deploy button</a></sub>
</td>
</tr>
</table>

Guides for manga readers and self-hosters: **[mangaki.app/blog](https://mangaki.app/blog/)**

### Other projects

- **[Purrminal](https://github.com/jutsustudio/Purrminal)** · A pixel desktop cat that shows what Claude Code and other AI coding agents are doing. macOS 13 or later.
- **[mac-dev-cleanup](https://github.com/jutsustudio/mac-dev-cleanup)** · Frees disk space from the terminal: Xcode DerivedData, node_modules, Rust target, Docker, and Claude Code and Codex leftovers.
- **[Health Export](https://github.com/jutsustudio/apple-health-export)** · Exports your whole Apple Health history to CSV, NDJSON, Apple's XML and SQLite. [App Store](https://apps.apple.com/app/id6808153529)
- **[healthkit-rs](https://github.com/jutsustudio/healthkit-rs)** · Turns Apple Health's export.zip into a SQLite database of daily steps, heart rate, sleep and workouts.

If one of these saves you time, a ⭐ on its repo is how other people find it. To hear about new versions, open the repo and choose **Watch › Custom › Releases**.
