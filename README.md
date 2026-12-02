<img src="banner.png" alt="Jutsu Studio: small open-source apps for manga, the Mac and Apple Health" width="100%">

Jutsu Studio makes small open-source apps and command-line tools: a manga reader with the server and translators around it, Mac utilities for people who work with AI coding agents, and a way to get your Apple Health data off the phone.

- **Reading.** Mangaki reads manga, manhwa and webtoons on iPhone and iPad, from local files or your own Komga server. tanaki is a tiny server it can read from.
- **Translation.** Command-line tools that translate manga pages and web novels on your own machine, with any OpenAI-compatible model.
- **Mac.** A pixel desktop cat that shows what Claude Code is doing, and a terminal disk cleaner for build output and agent leftovers.
- **Apple Health.** Export the whole HealthKit history from the iPhone, or turn Apple's export.zip into a SQLite database.

**Most starred:** [Purrminal](https://github.com/jutsustudio/Purrminal), a pixel desktop cat that shows what Claude Code and other AI coding agents are doing.

Everything here is free and MIT-licensed. Mangaki and Health Export are on the App Store, and neither asks for an account or collects analytics.

### iPhone and iPad

<table>
<tr>
<td align="center" width="72"><img src="https://raw.githubusercontent.com/jutsustudio/mangaki/main/docs/logo.png" width="56" alt=""></td>
<td><a href="https://github.com/jutsustudio/mangaki"><b>Mangaki</b></a> <a href="https://github.com/jutsustudio/mangaki/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/mangaki?style=social" alt="Stars" align="absmiddle"></a><br>A calm manga, manhwa and webtoon reader for iPhone and iPad. Local CBZ, EPUB and PDF files or your own Komga server, in 13 languages, with no ads. iOS 17 or later.</td>
<td nowrap><a href="https://apps.apple.com/app/id6770254474">App Store</a> · <a href="https://mangaki.app/">Site</a></td>
</tr>
<tr>
<td align="center" width="72"><img src="https://raw.githubusercontent.com/jutsustudio/apple-health-export/main/docs/icon.png" width="56" alt=""></td>
<td><a href="https://github.com/jutsustudio/apple-health-export"><b>Health Export</b></a> <a href="https://github.com/jutsustudio/apple-health-export/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/apple-health-export?style=social" alt="Stars" align="absmiddle"></a><br>Export your whole Apple Health history to CSV, NDJSON, Apple's XML and SQLite, including libraries too large for the Health app's own export. Incremental exports and optional upload to WebDAV, such as Nextcloud.</td>
<td nowrap><a href="https://apps.apple.com/app/id6808153529">App Store</a> · <a href="https://getnexis.app/health-export/">Site</a></td>
</tr>
</table>

### Mac

<table>
<tr>
<td align="center" width="72"><img src="https://raw.githubusercontent.com/jutsustudio/Purrminal/main/docs/logo.png" width="56" alt=""></td>
<td><a href="https://github.com/jutsustudio/Purrminal"><b>Purrminal</b></a> <a href="https://github.com/jutsustudio/Purrminal/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/Purrminal?style=social" alt="Stars" align="absmiddle"></a><br>A pixel desktop cat for Claude Code and other AI coding agents. It naps while the agent is idle, types while it works, waves when it needs you and cries when a tool fails. macOS 13 or later.</td>
<td nowrap><a href="https://github.com/jutsustudio/Purrminal/releases/latest">Download</a></td>
</tr>
<tr>
<td align="center" width="72"><img src="https://raw.githubusercontent.com/jutsustudio/mac-dev-cleanup/main/assets/logo.png" width="56" alt=""></td>
<td><a href="https://github.com/jutsustudio/mac-dev-cleanup"><b>mac-dev-cleanup</b></a> <a href="https://github.com/jutsustudio/mac-dev-cleanup/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/mac-dev-cleanup?style=social" alt="Stars" align="absmiddle"></a><br>Free up disk space from the terminal: Xcode DerivedData, node_modules, Rust target, Docker, and Claude Code and Codex leftovers. It shows what deleting each item costs and deletes nothing without <code>--yes</code>.</td>
<td nowrap><a href="https://github.com/jutsustudio/mac-dev-cleanup/releases/latest">Download</a></td>
</tr>
</table>

mac-dev-cleanup also installs with Homebrew: `brew install jutsustudio/tap/mac-dev-cleanup`

### Self-hosted

<table>
<tr>
<td align="center" width="72"><img src="https://raw.githubusercontent.com/jutsustudio/tanaki/main/docs/logo.png" width="56" alt=""></td>
<td><a href="https://github.com/jutsustudio/tanaki"><b>tanaki</b></a> <a href="https://github.com/jutsustudio/tanaki/stargazers"><img src="https://img.shields.io/github/stars/jutsustudio/tanaki?style=social" alt="Stars" align="absmiddle"></a><br>A tiny server for a folder of CBZ files that speaks Komga's API, so Mangaki and other Komga clients read from it unchanged. A 4 MB static binary that idles at 12 MB of RAM.</td>
<td nowrap><a href="https://github.com/jutsustudio/tanaki#quickstart">Docker</a> · <a href="https://mangaki.app/tanaki/">Site</a></td>
</tr>
</table>

### Command-line tools

- **[manga-translate](https://github.com/jutsustudio/manga-translate)** · Translate manga and manhwa pages on your own machine: finds the speech bubbles, reads Japanese or Korean, translates with any OpenAI-compatible API and letters the text back. Runs on CUDA, Apple silicon or CPU. [Site](https://mangaki.app/manga-translate/)
- **[novel-translate](https://github.com/jutsustudio/novel-translate)** · Translate web novels chapter by chapter with any OpenAI-compatible chat model: glossary-locked names, paragraph-count checks and an optional critic pass. [Site](https://mangaki.app/novel-translate/)
- **[healthkit-rs](https://github.com/jutsustudio/healthkit-rs)** · Convert Apple Health's export.zip into a SQLite database of daily steps, heart rate, sleep, workouts and activity rings. A 176 MB export becomes a 696 KB database in under a second.

Guides for manga readers and self-hosters: **[mangaki.app](https://mangaki.app/blog/)**

If one of these saves you time, a ⭐ on its repo is how other people find it. To hear about new versions, open the repo and choose **Watch › Custom › Releases**.
