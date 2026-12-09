# Memorisation — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: MEMORISATION in Quran.re.
- `memo` — Memorisation session (available) : `https://quran.re/?outil=memo.v.c&plage=78:1-30` — Ouvre la mémorisation déjà réglée sur le passage (outil=memo.<codes>). Valeur = l’outil puis des codes séparés par des points (alias du paramètre : o). Code absent = réglage enregistré de la personne ; code inconnu ou valeur hors liste = ignoré ; le lien n’enregistre JAMAIS rien. Portion = plage= (sinon sourate= / verset=, sinon la portion habituelle). Codes lus à vie : on en ajoute, on n’en retire pas.
  - `r` : type : révéler au toucher
  - `v` : type : un verset à la fois
  - `c` : cumul : oui
  - `c0` : cumul : non
  - `p` : dévoiler peu à peu : oui
  - `p0` : dévoiler peu à peu : non
  - `d2 d3 d4 d6` : morceaux par ligne (dévoiler peu à peu)
  - `f1 f2 f3 f4` : flou : léger, moyen, fort, masque
  - `i` : indices de début
  - `i2` : indices de début et de fin
  - `i0` : sans indices
  - `a` : aperçu du verset suivant : oui
  - `a0` : aperçu du verset suivant : non
  - `z` : révéler la partie touchée
  - `z0` : révéler le verset entier
  - `g` : laisser révélé : oui
  - `g0` : laisser révélé : non
  - `s1 s2 s3 s5 s8 s15` : secondes de révélation
Fallback always valid: https://quran.re/?vue=memorisation (settings screen) or a range with looping listening: https://quran.re/?plage=<S:V-W>&audio=1&rs=infinity.
Expected examples:
- https://quran.re/?vue=memorisation  → Memorisation screen
- https://quran.re/?outil=memo.v.c&plage=78:1-30  → Memorisation session

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
