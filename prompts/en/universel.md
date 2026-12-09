# Let people choose the app — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: UNIVERSAL LINK (the person chooses the app).
Base: https://quran.re/ouvrir — parameters: `s` (sourate), `v` (verset), `fin` (fin), `w` (mot), `c` (cible), `m` (mode), `app` (app), plus the listening options (rv, rs, sp, rec).
Example: https://quran.re/ouvrir?s=2&v=255
app= : tad | qre (skips the choice). c= : one of ref, verset.fiche, verset.traductions, verset.qiraat, verset.tafsir, mot.fiche, mot.sens, mot.morphologie, mot.grammaire, mot.occurrences, mot.lectures, mot.tout, mot.conjugaison, memo, quiz. m= : verset | mot (display mode, NOT a mushaf). The page shows the passage, offers each app with its install link, and refuses an invalid reference.
Expected examples:
- https://quran.re/ouvrir?s=2&v=255  → Choose the app for Ayat al-Kursi
- https://quran.re/ouvrir?s=2&v=255&c=verset.tafsir  → Tafsir if the app offers it

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
