# Links to Quran.re and Quran.re Tadabbur

[Version française](README.md)

This repository explains how to **open Quran.re or Quran.re Tadabbur in a precise state with a plain link**: a verse, a
passage to revise, listening ready to go (reciter, repetitions), a memorisation session, a quiz… from a website, an app, a QR
code or a message.

- **Quran.re**: the Qur'an as scanned page images (13- and 15-line mushafs), verse-by-verse listening, memorisation, quiz.
  Web: https://quran.re/ — Android, iOS.
- **Quran.re Tadabbur**: study of the text (translations, tafsir, qira'at, word by word, grammar). Web: https://tadabbur.re/

> **Permanent reference: https://quran.re/dev/links.md** — this address will never change; the file is updated in place, with its changelog at
> the top (in French; parameter names and examples are universal). A copy is in this repository: [`links.md`](links.md).
> Explanatory page with examples and prompts to copy: https://quran.re/dev/

## Get started in 1 minute

1. Open a verse in Quran.re: `https://quran.re/?sourate=2&verset=255`
2. Restrict reading and listening to a passage: `https://quran.re/?plage=78:1-16&audio=1`
3. Open the same verse in Tadabbur: `https://tadabbur.re/#s2v255`
4. Let the person choose the app: `https://quran.re/ouvrir?s=2&v=255`

That's all: **no key, no sign-up, no API**. A link is an ordinary web address; it opens in the app when installed (depending
on the platform, see [platforms](docs/plateformes.md), in French), otherwise in the browser.

## What you can open

- **Open a passage** — A verse, a surah, a juz or a page, in the person's own mushaf or in an imposed mushaf.
- **Range of verses** — Restrict reading and listening to a few verses: revision, homework, memorisation.
- **Listening** — Open listening ready to go: reciter, repetitions of each verse, loop, speed, translation.
- **Memorisation** — Open a memorisation (hifz) session ready on a passage.
- **Quiz** — Start a quiz on a passage, or join a group game.
- **Back to your app** — After reading or listening, offer a button to come back to the partner app.
- **Quran.re Tadabbur** — Open a verse or a word in the study app: translations, tafsir, qira'at, word by word, grammar.
- **Let people choose the app** — A neutral link: the person picks Quran.re or Tadabbur, and installs the app if needed.
- **Other links** — Tajweed booklet, reading group, app screens, language, short links.

## Contents

- [`links.md`](links.md): full reference (copy of https://quran.re/dev/links.md).
- [`docs/`](docs/): building each link type, platforms, what is possible or not, stability, code examples
  (JavaScript, Kotlin, Swift), FAQ — in French; the code examples are language-neutral.
- [`prompts/en/`](prompts/en/): one full prompt per link type, to give to an AI or a developer.
- [`CHANGELOG.md`](CHANGELOG.md).

## The 5 golden rules

1. Between two apps, always pass a **verse** (`surah:verse`), never a page number.
2. An unknown or out-of-range value is ignored by Quran.re: the link still opens. Tadabbur refuses an invalid link and reports it.
3. A link never changes the person's saved settings.
4. Always `https://quran.re/` or `https://tadabbur.re/` (never `www.`, never another address).
5. No secret and no personal data in a link.

## Staying up to date

Check https://quran.re/dev/links.md (or this repository) again: every change is dated. Published link forms are **read for life**: a link shared
today will work tomorrow.

## Contact

A question, a mistake in the documentation, or an app to add to the return list (`retour=`): open an issue on this repository.

## Licence

Documentation under [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE.md); code snippets may be copied without
conditions (CC0 1.0). Quran.re and Quran.re Tadabbur are distinct apps; this repository contains **no source code** of them.
