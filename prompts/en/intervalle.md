# Range of verses — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: RANGE OF VERSES in Quran.re.
Form: https://quran.re/?plage=<block>[,<block>…] (parameter plage; aliases range and intervalle are read, but write plage).
- block within a surah: S:V-W (W ≥ V, both within surah S); a single verse: S:V-V
- block across surahs: S1:V1-S2:V2 (S2 ≥ S1)
- several blocks: separated by commas, in reading order
- fine range (a single continuous block): S:V@n-S:V@n, n from 0 (start of the verse) to 1000 (end of the verse); absent = whole verse
Characters : , and @ may stay as they are or be encoded (%3A, %2C, %40): both are read.
Useful options with a range: audio=1, rv, rs (infinity = loop), sp, rec, m= (see the “Listening” type).
The Tadabbur app only reads S:V-W within one surah: for Tadabbur, convert to #s<S>v<V>-<W> (first block only).
Expected examples:
- https://quran.re/?plage=2:255-257  → Ayat al-Kursi and the next two verses
- https://quran.re/?plage=2:255-257,2:285-286  → Two pieces of surah Al-Baqara
- https://quran.re/?plage=112:1-114:6&audio=1  → The last three surahs, listening on

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
