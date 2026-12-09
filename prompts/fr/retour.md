# Retour vers votre app — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : RETOUR VERS UNE APP PARTENAIRE (Quran.re affiche un bouton pour revenir).
- Paramètre : `retour=<valeur>`
- Valeurs acceptées :
  - `hifz` : Application de hifz (sabaq du professeur) — https://mufradat.fr/hifz/ — bouton « Envoyer comme sabaq »
- statut : disponible
- Note : Le lien porte un MOT de cette liste, jamais une adresse (aucune redirection ouverte). En mode Sélection et sur un passage ouvert (plage=), Quran.re affiche le bouton ; il ouvre <adresse>?plage=<plage> (même grammaire que plage=, plage fine « @ » comprise : l’application partenaire peut ignorer ce qui suit « @ »). Nouveau partenaire : accord du propriétaire, puis une entrée ici et dans RETOURS (js/gestion_url.js de Quran.re).
- Exemple : `https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30`
N'écris jamais d'adresse de retour libre : seules les valeurs listées sont acceptées par Quran.re.
Exemples attendus :
- https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
