# Quiz — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

Link type: QUIZ in Quran.re.
- Join a group game: https://quran.re/?quiz=<6-digit code> (the code comes from the host; never invent one).
- Open the quiz screen: https://quran.re/?vue=quiz
- `quiz` — Quiz on the passage (available) : `https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30` — Lance un quiz SEUL déjà réglé sur le passage (outil=quiz.<codes>). Rien à voir avec quiz=<code> (partie en groupe). Valeur = l’outil puis des codes séparés par des points (alias du paramètre : o). Code absent = réglage enregistré de la personne ; code inconnu ou valeur hors liste = ignoré ; le lien n’enregistre JAMAIS rien. Portion = plage= (sinon sourate= / verset=, sinon la portion habituelle). Codes lus à vie : on en ajoute, on n’en retire pas.
  - `ou quel suite mt alea` : type : où est ce verset, quel est ce verset, la suite, moutachabihât, aléatoire
  - `n1 n2 n3 n4` : niveau : facile, moyen, difficile, hafez
  - `ej eq ejq es ev esv` : à trouver (plusieurs possibles) : djouz, quart, djouz + quart, sourate, n° du verset, sourate + verset
  - `mo mc` : moutachabihât : d’où vient ce verset, complète
  - `sa sp` : la suite : verset suivant, verset précédent
  - `at ai am` : affichage : texte, image, sur le moushaf
  - `xd xv xf xa` : ce qui est montré : début, verset, fin, écoute
  - `k0 k` : réponse : propositions, saisie
  - `c2 c3 c4` : nombre de propositions
  - `ph pp pm` : fausses propositions : au hasard, proches, avec moutachabihât
  - `ft fq fr fs` : versets choisis : tous, débuts de quart, de roukou, de sourate
  - `oh oc` : ordre : au hasard, ordre du Coran
  - `q5 q10 q20 q30 q0` : nombre de questions (q0 = sans fin)
  - `t0 t10 t15 t20` : secondes par question (t0 = sans minuterie)
Expected examples:
- https://quran.re/?vue=quiz  → Quiz screen
- https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30  → Quiz on the passage

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
```
