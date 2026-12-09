# Back to your app — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: BACK TO A PARTNER APP (Quran.re shows a button to come back).
- Parameter : `retour=<valeur>`
- Accepted values :
  - `hifz` : Hifz app (teacher’s sabaq) — https://mufradat.fr/hifz/ — “Send as sabaq” button
- statut : disponible
- Note : The link carries a WORD from this list, never an address (no open redirect). In Selection mode and on an opened range (plage=), Quran.re shows the button; it opens <address>?plage=<range> (same grammar as plage=, including the fine range “@”: the partner app may ignore what follows “@”). New partner: owner’s approval, then an entry here and in RETOURS (Quran.re js/gestion_url.js).
- Example : `https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30`
Never write a free return address: only the listed values are accepted by Quran.re.
Expected examples:
- https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
