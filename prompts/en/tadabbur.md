# Quran.re Tadabbur — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: QURAN.RE TADABBUR (study of the text).
Form: https://tadabbur.re/#<reference>[&key=value…] — everything in the fragment, reference first.
References: #s<S>v<V> (verse), #s<S>v<V>-<W> (range within one surah, W ≥ V), #s<S>v<V>w<N> (word N, word-by-word mode), #s<S> (surah = verse 1). Do not use #p<N> (Tadabbur's internal page) for a link coming from elsewhere.
Targets (section to open; add their exact parameters after the reference; a “planned” target: only write the reference):
- ref : This passage → (référence seule)
- verset.fiche : Verse sheet → &d=dialogVerset
- verset.traductions : Verse translations → &d=dialogVerset&t=dialogTrad
- verset.qiraat : Verse qira'at → &d=dialogVerset&t=dialogQuirate
- verset.tafsir : Verse tafsir → &d=dialogVerset&t=dialogTafsir
- mot.fiche : Word sheet → (référence seule) (mot ; aff=mam)
- mot.sens : Word meaning → &o=sens (mot ; aff=mam)
- mot.morphologie : Word morphology (sarf) → &o=morpho (mot ; aff=mam)
- mot.grammaire : Word grammar (nahw) → &o=grammaire (mot ; aff=mam)
- mot.occurrences : Word occurrences → &o=occ (mot ; aff=mam)
- mot.lectures : Word readings (qira'at) → &o=lectures (mot ; aff=mam)
- mot.tout : Everything on the word → &o=tout (mot ; aff=mam)
- mot.conjugaison : Word conjugation → &o=conjugaison (mot ; aff=mam) [planned]
Mode: aff=verset or aff=mam (word by word); a word target imposes aff=mam.
Listening options: rv (0-10), rs (0-10), sp (0.5-2), rec (reciter identifier); save=1 only if the person wants to SAVE these settings; st=1 = subtitles.
An invalid link (surah outside 1-114, verse outside the surah, reversed range) is refused by Tadabbur: do not produce it.
For a Quran.re link to the same verse: https://quran.re/?sourate=<S>&verset=<V> (never a page).
Expected examples:
- https://tadabbur.re/#s2v255  → Ayat al-Kursi in Tadabbur
- https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTafsir  → Tafsir of Ayat al-Kursi
- https://tadabbur.re/#s1v2w2&o=grammaire&aff=mam  → Grammar of the 2nd word of 1:2

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
