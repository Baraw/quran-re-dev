# Open a passage — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: OPEN A PASSAGE in Quran.re.
Inputs: surah (1-114), optional verse, OR juz (1-30) and optional quarter (1-4), OR page + mushaf; optional mushaf; optional double page.
Forms:
- verse: https://quran.re/?sourate=<S>&verset=<V>
- surah alone: https://quran.re/?sourate=<S>
- juz: https://quran.re/?juz=<J>[&quart=<Q>]
- page: https://quran.re/?m=<mushaf>&page=<N> (displayed page of THAT mushaf; m= required)
- imposed mushaf: add m=<id>; double page: add mode=2p (otherwise mode=simple or nothing).
Without m=, the person keeps their mushaf: only add it when asked.
Mushafs (m=), with their valid displayed pages:
- 13lcolored : Tajweed (13 lines, pages 4-852, touchable verses, double page)
- 13lashiqeen : Color Tajweed (Ashiqeen) (13 lines, pages 4-851, touchable verses, double page)
- 13lclassic : Classic (13 lines, pages 2-848, touchable verses, double page)
- 13l : Bold (13 lines, pages 2-848, touchable verses, double page)
- 13lvert : Deeniyat (13 lines, pages 2-848, touchable verses, double page)
- 13lQC : QC (13 lines, pages 2-851, touchable verses, double page)
- 13lenglish : English (13 lines, pages 2-850, double page)
- 13lsabah : 7 variants القراءات السبع (Photo) (13 lines, pages 2-848)
- 13ltrois : 3 variants القراءات الثلاثة (Photo) (13 lines, pages 2-848)
- 13ltrois_aslam : 3 variants القراءات الثلاثة (Digital) (in progress) (13 lines, pages 2-364)
- 13lsabah_aslam : 7 variants القراءات السبع (Digital) (13 lines, pages 2-848)
- 13lsabah_aim : 7 variants القراءات السبع (Another version) (in progress) (13 lines, pages 5-28)
- 15ltadjwid : Tajweed (15 lines, pages 2-621, double page)
- 15lmadinah_indopak : IndoPak (15 lines, pages 2-611, double page)
- 15lvert : Green (15 lines, pages 2-621, double page)
- 15lmadinah : Madinah (15 lines, pages 1-604, double page)
- 15ldigital : Digital (15 lines, pages 2-620, double page)
Expected examples:
- https://quran.re/?sourate=2&verset=255  → Ayat al-Kursi, in the person's mushaf
- https://quran.re/?sourate=36  → Start of surah Ya-Sin
- https://quran.re/?m=13lcolored&mode=2p&sourate=18&verset=1  → Surah Al-Kahf, 13-line Tajweed mushaf imposed, double page
- https://quran.re/?juz=30  → Start of juz 30
- https://quran.re/?m=15lmadinah&page=50  → Page 50 of the 15-line Madinah mushaf

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
