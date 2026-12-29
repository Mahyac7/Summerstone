<div align="center">

<br/>

# Summerstone

### An aesthetic YouTube Music client for Android

<br/>

[![Latest release](https://img.shields.io/github/v/release/PoetraTesy/Summerstone?style=for-the-badge&labelColor=0d1117)](https://github.com/PoetraTesy/Summerstone/releases)
[![License](https://img.shields.io/github/license/PoetraTesy/Summerstone?style=for-the-badge&labelColor=0d1117)](https://github.com/PoetraTesy/Summerstone/blob/main/LICENSE)
[![Downloads](https://img.shields.io/github/downloads/PoetraTesy/Summerstone/total?style=for-the-badge&labelColor=0d1117)](https://github.com/PoetraTesy/Summerstone/releases)

[**Download**](#download) · [**Features**](#features) · [**Contributing**](#contributing) · [**Disclaimer**](#disclaimer) · [**License**](#license)

</div>

> [!IMPORTANT]
> Summerstone is not affiliated with, endorsed by, or connected to YouTube or Google. Use it at your own discretion.

> [!NOTE]
> Summerstone is a GPLv3 fork of [BitChord](https://github.com/TeamBitChord/BitChord). All original authorship and copyright notices are kept in the source. Server-backed features (Listen Together, in-app update checks, live stats) point at infrastructure Summerstone does not own and need your own deployment of the `backend/` module to work.

---

<div align="center">
<h1><a id="features"></a>Features</h1>
</div>

**Playback**
- Search, browse, and play anything on YouTube Music.
- Hi-Res lossless audio (FLAC/ALAC) from a configured module source, with YouTube Music as the fallback.
- Gapless playback with true crossfade, adjustable from 0 to 12 seconds.
- Automix (Beta): DJ-style transitions with beat-matching and tempo-stretching.
- Offline downloads with embedded metadata.
- Local music library integration.
- Background playback through a proper foreground media session.
- Apple-style lyrics animation, credit to [binimum](https://github.com/binimum/am-lyrics).

**Connectivity and accounts**
- Sign in with your Google account for personalized content.
- Spotify integration: play your playlists and Liked Songs.
- Discord Rich Presence with in-app login, live track, artist, album, and progress.
- Scrobbling to Last.fm and ListenBrainz.
- Pluggable sources: add, edit, test, and health-check module sources.
- Proxy support for HTTP and SOCKS5, with optional authentication and per-source overrides. See [docs/PROXY.md](docs/PROXY.md).

**Experience**
- Animated album canvas: motion artwork on the now-playing screen.
- Word-synced lyrics with word and syllable-level highlighting from multiple providers.
- Lyrics providers: [lrc.red](https://lrc.red), [BiniLyrics](https://github.com/binimum), [BetterLyrics](https://github.com/better-lyrics/better-lyrics), [LyricsPlus](https://github.com/ibratabian17/YouLyPlus), [SimpMusic](https://github.com/maxrave-dev/SimpMusic), [Unison](https://unison.boidu.dev), [Megalobiz](https://www.megalobiz.com), [KuGou](https://www.kugou.com), [LRCLIB](https://lrclib.net), and [Genius](https://genius.com).
- Dynamic theming: a Material palette extracted from the album art.
- Frosted-glass UI with translucent bars via Haze and Material 3.

**Controls and tweaks**
- Per-network audio quality, with separate ceilings for Wi-Fi and mobile data.
- Playback speed control (0.5× to 2.0×) and skip silence.
- Sleep timer: fixed presets or "stop after this track".
- System equalizer integration.
- Bit-perfect USB exclusive output: sends lossless tracks to a USB DAC unchanged, at each track's own rate and bit depth. Thanks to [Mornye](https://github.com/mornyeapp/Mornye) for the reference.
- Stats for nerds: codec, bit depth, sample rate, and more on the now-playing screen.

---

<div align="center">
<h1><a id="download"></a>Download</h1>

### [⬇ Download Summerstone.apk](https://github.com/PoetraTesy/Summerstone/releases/latest/download/Summerstone.apk)

</div>

The link above downloads the APK directly, no zip to extract. It installs on any Android phone (Android 8.0 / API 26 or newer).

- **[Summerstone.apk](https://github.com/PoetraTesy/Summerstone/releases/latest/download/Summerstone.apk)** — universal build, works on every phone.
- **[Summerstone-arm64.apk](https://github.com/PoetraTesy/Summerstone/releases/latest/download/Summerstone-arm64.apk)** — smaller, for modern 64-bit phones.

Sideloading needs "Install unknown apps" enabled for whichever app you open the APK with. Every push to `main` rebuilds and replaces these files automatically through GitHub Actions.

---

<div align="center">
<h1><a id="contributing"></a>Contributing</h1>
</div>

Contributions are welcome. Please read the [Contributing Guide](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before opening a pull request.

[Contributing Guide](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Maintainers](MAINTAINERS.md) · [Additional Docs](ADDITIONAL.md)

---

<div align="center">
<h1><a id="disclaimer"></a>Disclaimer and Legal Notice</h1>
</div>

Summerstone is an independent, community-driven third-party audio player and client. It is **not** associated with Google LLC, YouTube Music, Deezer, Telegram, or any of their parent companies.

- **No media hosting.** Summerstone does not host, upload, or store copyrighted music files. It only scans local device storage or streams media directly from public, public-facing, or user-authenticated APIs.
- **Fair use and API usage.** This software is for personal research, educational, and fair-use purposes. You are responsible for making sure your usage follows your local copyright laws and the YouTube Terms of Service.
- **No ad-blocking guarantee.** Summerstone does not guarantee any permanent bypass or modification of commercial third-party platform conditions.
- **Copyleft.** Summerstone is free software under the GPLv3. The license does not let anyone stop others from selling or redistributing copies, but any distribution must include the Corresponding Source under the same license.

---

<div align="center">
<h1><a id="license"></a>License</h1>
</div>

Summerstone is licensed under the **GNU General Public License v3.0 (GPLv3)**. See the [LICENSE](LICENSE) file for the full text.

Summerstone is a fork of [BitChord](https://github.com/TeamBitChord/BitChord) (© the BitChord Project), used under the GPLv3. As the license requires, the Corresponding Source is published here under the same license, and the original copyright and authorship notices are preserved.
