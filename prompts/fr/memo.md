# Mémorisation — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : MÉMORISATION dans Quran.re.
- `memo` — Séance de mémorisation (disponible) : `https://quran.re/?outil=memo.v.c&plage=78:1-30` — Ouvre la mémorisation déjà réglée sur le passage (outil=memo.<codes>). Valeur = l’outil puis des codes séparés par des points (alias du paramètre : o). Code absent = réglage enregistré de la personne ; code inconnu ou valeur hors liste = ignoré ; le lien n’enregistre JAMAIS rien. Portion = plage= (sinon sourate= / verset=, sinon la portion habituelle). Codes lus à vie : on en ajoute, on n’en retire pas.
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
Repli toujours valable : https://quran.re/?vue=memorisation (écran de réglage) ou un intervalle avec écoute en boucle : https://quran.re/?plage=<S:V-W>&audio=1&rs=infinity.
Exemples attendus :
- https://quran.re/?vue=memorisation  → Écran de mémorisation
- https://quran.re/?outil=memo.v.c&plage=78:1-30  → Séance de mémorisation

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
