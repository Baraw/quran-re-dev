# Liens vers Quran.re et Quran.re Tadabbur

[English version](README.en.md)

Ce dépôt explique comment **ouvrir Quran.re ou Quran.re Tadabbur dans un état précis avec un simple lien** : un verset,
un passage à réviser, une écoute prête (récitateur, répétitions), une séance de mémorisation, un quiz… depuis un site, une
application, un QR code ou un message.

- **Quran.re** : le Coran en images de pages scannées (moushafs 13 et 15 lignes), écoute verset par verset, mémorisation, quiz.
  Web : https://quran.re/ — Android, iOS.
- **Quran.re Tadabbur** : l'étude du texte (traductions, tafsir, qirâʾât, mot à mot, grammaire). Web : https://tadabbur.re/

> **Référence définitive : https://quran.re/dev/links.md** — cette adresse ne changera jamais ; le fichier est mis à jour en place, avec son
> journal des changements en tête. Une copie est dans ce dépôt : [`links.md`](links.md).
> Page explicative avec exemples et prompts à copier : https://quran.re/dev/

## Démarrage en 1 minute

1. Pour ouvrir un verset dans Quran.re : `https://quran.re/?sourate=2&verset=255`
2. Pour limiter la lecture et l'écoute à un passage : `https://quran.re/?plage=78:1-16&audio=1`
3. Pour ouvrir le même verset dans Tadabbur : `https://tadabbur.re/#s2v255`
4. Pour laisser la personne choisir l'application : `https://quran.re/ouvrir?s=2&v=255`

C'est tout : **pas de clé, pas d'inscription, pas d'API**. Un lien est une adresse web ordinaire ; il s'ouvre dans
l'application si elle est installée (selon la plateforme, voir [plateformes](docs/plateformes.md)), sinon dans le navigateur.

## Ce que l'on peut ouvrir

- **Ouvrir un passage** — Un verset, une sourate, un djouz ou une page, dans le moushaf de la personne ou dans un moushaf imposé.
- **Intervalle de versets** — Limiter la lecture et l'écoute à quelques versets : révision, devoir, mémorisation.
- **Écoute** — Ouvrir l'écoute prête : récitateur, répétitions de chaque verset, boucle, vitesse, traduction.
- **Mémorisation** — Ouvrir une séance de mémorisation (hifz) prête sur un passage.
- **Quiz** — Lancer un quiz sur un passage, ou rejoindre une partie en groupe.
- **Retour vers votre app** — Après la lecture ou l'écoute, proposer un bouton pour revenir dans l'application partenaire.
- **Quran.re Tadabbur** — Ouvrir un verset ou un mot dans l'app d'étude : traductions, tafsir, qirâʾât, mot à mot, grammaire.
- **Laisser choisir l'app** — Un lien neutre : la personne choisit Quran.re ou Tadabbur, et installe l'app si besoin.
- **Autres liens** — Livret de Tadjwîd, groupe de lecture, écrans de l'app, langue, liens courts.

## Sommaire

| Document | Contenu |
|---|---|
| [`links.md`](links.md) | Référence complète : tous les paramètres, valeurs, moushafs, récitateurs (copie de https://quran.re/dev/links.md) |
| [`docs/construire.md`](docs/construire.md) | Construire chaque type de lien, avec exemples |
| [`docs/plateformes.md`](docs/plateformes.md) | Web, PWA, Android, iOS, applications tierces, QR codes, messageries : ce qui s'ouvre où |
| [`docs/possible.md`](docs/possible.md) | Ce que l'on peut faire et ce que l'on ne peut pas faire |
| [`docs/stabilite.md`](docs/stabilite.md) | Stabilité, rétrocompatibilité, versions |
| [`docs/exemples-code.md`](docs/exemples-code.md) | Exemples courts : JavaScript, Kotlin (Android), Swift (iOS), lecture d'un lien collé |
| [`docs/faq.md`](docs/faq.md) | Questions fréquentes |
| [`prompts/`](prompts/) | Un prompt complet par type de lien (fr, en), à donner à une IA ou à un développeur |
| [`CHANGELOG.md`](CHANGELOG.md) | Journal des changements |

## Les 5 règles d'or

1. Entre deux applications, on transmet toujours un **verset** (`sourate:verset`), jamais un numéro de page.
2. Une valeur inconnue ou hors limites est ignorée par Quran.re : le lien s'ouvre quand même. Tadabbur, lui, refuse un lien
   invalide et le signale.
3. Un lien ne modifie jamais les réglages enregistrés de la personne.
4. Toujours `https://quran.re/` ou `https://tadabbur.re/` (jamais `www.`, jamais une autre adresse).
5. Aucun secret ni donnée personnelle dans un lien.

## Rester à jour

Revérifiez https://quran.re/dev/links.md (ou ce dépôt) : chaque changement y est daté. Les formes de lien publiées sont **lues à vie** : un lien
diffusé aujourd'hui fonctionnera demain.

## Contact

Une question, une erreur dans la documentation, ou une application à ajouter à la liste des retours (`retour=`) :
ouvrez une *issue* sur ce dépôt.

## Licence

Documentation sous licence [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE.md) ; les extraits de code peuvent être
copiés sans condition (CC0 1.0). Quran.re et Quran.re Tadabbur restent des marques et des applications distinctes de ce dépôt,
qui ne contient **aucun code source** des applications.
