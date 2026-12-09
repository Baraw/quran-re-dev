# Other links — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: OTHER Quran.re LINKS.
- Tajweed booklet: https://quran.re/?tadjwid=<chapter>, or https://quran.re/?tadjwid=sommaire (whole booklet, on its contents; equivalent short link: https://quran.re/tadjwid); chapters:
- aadaab : The Aadaab of reciting the Holy Qur’an
- makharij : The place of origin of the Arabic letters
- tajwid : Definition of Tajweed
- qalqala : Rule of Qalqala
- noun-mim-mouchaddada : Rule of Noon & Meem Mushaddadah
- lam : Rule of letter Laam
- mim-sakin : Rule of Meem Saakin
- ikhfa : Rule of Ikhfa — Noon Saakin & Tanween
- izhar : Rule of Ithaar — Noon Saakin & Tanween
- idgham : Rule of Idghaam — Noon Saakin & Tanween
- idgham-mithlayn : Rule of Idghaam Mithlayn
- idgham-moutaqaribayn : Rule of Idghaam Mutaqaaribayn
- idgham-moutajanisayn : Rule of Idghaam Mutajaanisayn
- iqlab : Rule of Iqlaab — The Alteration
- ra : Rule of the letter Raa
- madd : Rule of Madd
- madd-asli : Maddul Asli
- madd-muttasil : Maddul Muttasil
- madd-munfasil : Maddul Munfasil
- madd-lazim : Maddul Laazim
- madd-aridh : Maddul Aaridh
- shamsiyya : The Sun letters
- qamariyya : The Moon letters
- waqf : Rules of stopping
- signes-waqf : Symbols denoting pauses
- sajda : Prostration is to be made...
- index : INDEX (Surahs of THE HOLY QUR’AN)
- App screen: https://quran.re/?vue=<signets|recherche|parametres|groupe|allerA|memorisation|quiz|khatm>
- Pre-filled search: https://quran.re/?partage=<encoded text, 200 characters max>
- Interface language: lang=<fr|en|es|ar|ur|bn|hi|id> (can be combined with any link)
- Reading group: https://quran.re/?khatm=<invitation code given by the app> (never invent one)
Expected examples:
- https://quran.re/?tadjwid=sommaire  → Tajweed booklet, on its contents
- https://quran.re/?tadjwid=qalqala  → Tajweed booklet: qalqala
- https://quran.re/?vue=recherche&lang=en  → Search, interface in English
- https://quran.re/?partage=2%3A255  → Search pre-filled with “2:255”

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
