# Laisser choisir l'app — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : LIEN UNIVERSEL (la personne choisit l'application).
Base : https://quran.re/ouvrir — paramètres : `s` (sourate), `v` (verset), `fin` (fin), `w` (mot), `c` (cible), `m` (mode), `app` (app), plus les options d’écoute (rv, rs, sp, rec).
Exemple : https://quran.re/ouvrir?s=2&v=255
app= : tad | qre (saute le choix). c= : une parmi ref, verset.fiche, verset.traductions, verset.qiraat, verset.tafsir, mot.fiche, mot.sens, mot.morphologie, mot.grammaire, mot.occurrences, mot.lectures, mot.tout, mot.conjugaison, memo, quiz. m= : verset | mot (mode d’affichage, PAS un moushaf). La page affiche le passage, propose chaque application avec son lien d’installation, et refuse une référence invalide.
Exemples attendus :
- https://quran.re/ouvrir?s=2&v=255  → Choisir l'app pour Âyat al-Koursî
- https://quran.re/ouvrir?s=2&v=255&c=verset.tafsir  → Tafsir si l'app le propose

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
