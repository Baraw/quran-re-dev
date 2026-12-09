# Quiz — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : QUIZ dans Quran.re.
- Rejoindre une partie en groupe : https://quran.re/?quiz=<code à 6 chiffres> (le code vient de l'animateur ; n'en invente jamais).
- Ouvrir l'écran du quiz : https://quran.re/?vue=quiz
- `quiz` — Quiz sur le passage (disponible) : `https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30` — Lance un quiz SEUL déjà réglé sur le passage (outil=quiz.<codes>). Rien à voir avec quiz=<code> (partie en groupe). Valeur = l’outil puis des codes séparés par des points (alias du paramètre : o). Code absent = réglage enregistré de la personne ; code inconnu ou valeur hors liste = ignoré ; le lien n’enregistre JAMAIS rien. Portion = plage= (sinon sourate= / verset=, sinon la portion habituelle). Codes lus à vie : on en ajoute, on n’en retire pas.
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
Exemples attendus :
- https://quran.re/?vue=quiz  → Écran du quiz
- https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30  → Quiz sur le passage

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
