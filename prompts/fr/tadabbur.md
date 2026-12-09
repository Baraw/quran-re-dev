# Quran.re Tadabbur — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : QURAN.RE TADABBUR (étude du texte).
Forme : https://tadabbur.re/#<référence>[&clé=valeur…] — tout dans le fragment, la référence en premier.
Références : #s<S>v<V> (verset), #s<S>v<V>-<W> (plage dans une sourate, W ≥ V), #s<S>v<V>w<N> (mot N, mode mot à mot), #s<S> (sourate = verset 1). N'utilise pas #p<N> (page interne de Tadabbur) pour un lien venu d'ailleurs.
Cibles (rubrique à ouvrir ; ajoute leurs paramètres exacts après la référence ; une cible « prévu » : n'écris que la référence) :
- ref : Ce passage → (référence seule)
- verset.fiche : Fiche du verset → &d=dialogVerset
- verset.traductions : Traductions du verset → &d=dialogVerset&t=dialogTrad
- verset.qiraat : Qirâʾât du verset → &d=dialogVerset&t=dialogQuirate
- verset.tafsir : Tafsir du verset → &d=dialogVerset&t=dialogTafsir
- mot.fiche : Fiche du mot → (référence seule) (mot ; aff=mam)
- mot.sens : Sens du mot → &o=sens (mot ; aff=mam)
- mot.morphologie : Morphologie du mot (ṣarf) → &o=morpho (mot ; aff=mam)
- mot.grammaire : Grammaire du mot (naḥw) → &o=grammaire (mot ; aff=mam)
- mot.occurrences : Occurrences du mot → &o=occ (mot ; aff=mam)
- mot.lectures : Lectures du mot (qirâʾât) → &o=lectures (mot ; aff=mam)
- mot.tout : Tout sur le mot → &o=tout (mot ; aff=mam)
- mot.conjugaison : Conjugaison du mot → &o=conjugaison (mot ; aff=mam) [prévu]
Mode : aff=verset ou aff=mam (mot à mot) ; une cible de mot impose aff=mam.
Options d'écoute : rv (0-10), rs (0-10), sp (0.5-2), rec (identifiant de récitateur) ; save=1 seulement si la personne veut ENREGISTRER ces réglages ; st=1 = sous-titres.
Un lien invalide (sourate hors 1-114, verset hors sourate, plage inversée) est refusé par Tadabbur : ne le produis pas.
Pour un lien vers Quran.re du même verset : https://quran.re/?sourate=<S>&verset=<V> (jamais de page).
Exemples attendus :
- https://tadabbur.re/#s2v255  → Âyat al-Koursî dans Tadabbur
- https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTafsir  → Tafsir d'Âyat al-Koursî
- https://tadabbur.re/#s1v2w2&o=grammaire&aff=mam  → Grammaire du 2e mot de 1:2

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
