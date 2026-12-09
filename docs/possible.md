# Ce que l'on peut faire, ce que l'on ne peut pas faire

## On peut

- Ouvrir un verset, une sourate, un djouz (et un quart de hizb), ou une page d'un moushaf donné.
- Limiter la lecture et l'écoute à un intervalle (plusieurs morceaux, à travers des sourates, ou au milieu d'un verset).
- Préparer l'écoute : récitateur, répétitions de chaque verset, répétition du passage (y compris en boucle), vitesse, traduction.
- Imposer un moushaf et la double page, ou au contraire laisser chacun dans le sien.
- Ouvrir une séance de mémorisation ou un quiz seul déjà réglés sur un passage, ou rejoindre un quiz en groupe avec son code.
- Ouvrir le livret de Tadjwîd sur un chapitre, un écran de l'application, la recherche pré-remplie, une langue d'interface.
- Ouvrir un verset ou un mot dans Tadabbur sur une rubrique (traductions, tafsir, qirâʾât, grammaire…).
- Laisser la personne choisir l'application avec `https://quran.re/ouvrir`.
- Faire revenir la personne vers une application partenaire **inscrite** sur la liste officielle (`retour=`).

## On ne peut pas

- **Pas d'API ni de serveur** : un lien ne renvoie aucune donnée (texte, images, audio, progression) au site ou à
  l'application qui l'a créé. Il ouvre l'application, rien de plus.
- **Pas de données personnelles** : un lien ne lit ni n'écrit les signets, la progression ou les réglages de la personne ;
  il ne les modifie jamais (Tadabbur : seulement avec `save=1`, si la personne le veut).
- **Pas de page entre applications** : une page Quran.re n'a pas de sens dans Tadabbur (et inversement) ; on passe par le verset.
- **Pas d'adresse de retour libre** : `retour=` n'accepte qu'un mot de la liste officielle, jamais une adresse.
- **Pas d'affichage dans un cadre** (`<iframe>`) d'un autre site.
- **Pas de schéma propriétaire** (`quranre://`) ni de `www.` : seulement `https://quran.re/` et `https://tadabbur.re/`.
- **Pas de lien de séance de lecture fabriqué à la main** : `https://quran.re/l#s=…` est produit par l'application seulement.
- **Pas de garantie d'ouverture dans l'application native** : cela dépend du système (voir [plateformes](plateformes.md)) ;
  le lien fonctionne toujours dans le navigateur.

## Formes refusées ou ignorées

- Quran.re : sourate hors 1-114, verset hors de la sourate, page hors des limites du moushaf, valeur hors bornes (`rv`,
  `rs`, `sp`), récitateur ou moushaf inconnu → la valeur est **ignorée**, le reste du lien s'applique.
- Tadabbur : référence invalide, plage inversée ou hors de la sourate → le lien est **refusé** et signalé ; l'application
  s'ouvre normalement.
- Code de mémorisation ou de quiz inconnu → ignoré (le réglage habituel de la personne s'applique).
