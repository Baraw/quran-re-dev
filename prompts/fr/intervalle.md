# Intervalle de versets — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : INTERVALLE DE VERSETS dans Quran.re.
Forme : https://quran.re/?plage=<bloc>[,<bloc>…] (paramètre plage ; alias range et intervalle lus, mais écris plage).
- bloc dans une sourate : S:V-W (W ≥ V, les deux dans la sourate S) ; un seul verset : S:V-V
- bloc à travers des sourates : S1:V1-S2:V2 (S2 ≥ S1)
- plusieurs blocs : séparés par des virgules, dans l'ordre de lecture
- plage fine (un seul bloc continu) : S:V@n-S:V@n, n de 0 (début du verset) à 1000 (fin du verset) ; absent = verset entier
Les caractères : , et @ peuvent rester tels quels ou être encodés (%3A, %2C, %40) : les deux sont lus.
Options utiles avec un intervalle : audio=1, rv, rs (infinity = boucle), sp, rec, m= (voir le type « Écoute »).
La lecture de l'app Tadabbur ne connaît que S:V-W dans une sourate : pour Tadabbur, convertis en #s<S>v<V>-<W> (premier bloc seulement).
Exemples attendus :
- https://quran.re/?plage=2:255-257  → Âyat al-Koursî et les deux versets suivants
- https://quran.re/?plage=2:255-257,2:285-286  → Deux morceaux de la sourate Al-Baqara
- https://quran.re/?plage=112:1-114:6&audio=1  → Les trois dernières sourates, écoute activée

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
