# Plateformes : ce qui s'ouvre où

Un lien Quran.re ou Tadabbur est une adresse `https://` ordinaire. Il fonctionne partout où l'on peut ouvrir une adresse web.
Ce qui change d'une plateforme à l'autre, c'est **qui l'ouvre** : l'application installée ou le navigateur.

## Navigateur et application web (PWA)

- Sur ordinateur et sur téléphone sans l'application, le lien ouvre le site, qui est l'application complète (Quran.re et
  Tadabbur sont des applications web installables).
- Une application web déjà installée sur l'écran d'accueil peut s'ouvrir à la place d'un onglet selon le navigateur et le
  système : ce n'est pas garanti, le lien fonctionne dans les deux cas.

## Android (application Quran.re)

- L'application revendique les adresses `https://quran.re/` (« App Links » vérifiés) pour ces chemins exacts : `/`,
  `/index.html`, `/app.html`, `/l`, `/3`, `/7`, `/ligne`, `/memo`, `/revision`, `/download`. Un lien `https://quran.re/?sourate=2&verset=255`
  (chemin `/`) s'ouvre donc **dans l'application** si elle est installée, sinon dans le navigateur.
- Restent dans le navigateur : `https://quran.re/ouvrir…` (page de choix de l'application), `https://quran.re/dev/…` et
  les anciennes adresses `https://quran.re/liens…` (documentation), et tout autre chemin.

## iOS / iPadOS (application Quran.re)

- L'application revendique `https://quran.re/` (« liens universels ») **sauf** `/ouvrir`, `/dev…`, `/liens…` et les
  pages de Tadabbur (`/tadabbur…`), qui restent dans le navigateur.
- Comme partout sur iOS : un lien touché dans une application (Messages, Mail, WhatsApp, Notes…) ouvre l'application ; une
  adresse **tapée** dans la barre de Safari ouvre le site. Un appui long sur le lien propose les deux.

## Quran.re Tadabbur

- Les liens `https://tadabbur.re/#…` ouvrent l'application web de Tadabbur. L'ouverture directe dans l'application native
  Tadabbur n'est pas garantie à ce jour : le lien fonctionne dans le navigateur dans tous les cas.

## Applications tierces (votre application)

- Ouvrez le lien avec le mécanisme **standard du système** (Android : `Intent.ACTION_VIEW` ; iOS : `UIApplication.open`),
  pas dans une vue web intégrée : c'est ce qui permet au système de choisir l'application installée. Voir
  [exemples de code](exemples-code.md).
- Il n'existe aucun schéma propriétaire (`quranre://…`) : utilisez toujours `https://`.
- Votre application ne peut pas savoir si Quran.re est installée ; ce n'est pas nécessaire, le lien fonctionne dans les deux cas.
- Pour revenir vers votre application après la lecture, voir le type « Retour vers votre app » (liste officielle).

## QR codes et documents imprimés

- Tout lien peut devenir un QR code. Préférez les liens **courts** (un verset, une plage simple, sans options inutiles) :
  le QR code est plus petit et plus lisible.
- Sans `m=`, chacun voit le passage dans son moushaf : c'est le meilleur choix pour un document distribué.
- Les liens imprimés restent valides à vie (formes lues à vie).

## Messageries et réseaux sociaux

- Le lien s'affiche avec un aperçu (titre et image du site). Une invitation à un quiz en groupe a son propre aperçu.
- Les raccourcisseurs (bit.ly…) fonctionnent : ils redirigent vers l'adresse complète, qui est lue normalement. Sur iOS,
  un lien raccourci passe d'abord par le navigateur.

## Intégration dans une page web

- Un simple `<a href="https://quran.re/?sourate=2&verset=255">` suffit. Ajoutez `target="_blank" rel="noopener"` pour ouvrir
  dans un nouvel onglet.
- L'affichage de Quran.re **dans un cadre** (`<iframe>`) d'un autre site est refusé par le site : ouvrez un lien à la place.
