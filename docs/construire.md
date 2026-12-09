# Construire chaque type de lien

> Référence complète et à jour : https://quran.re/dev/links.md. Les exemples ci-dessous sont générés depuis le registre officiel des liens.

Rappels : Quran.re lit ses paramètres après `?` (`https://quran.re/?clé=valeur&…`) ; Tadabbur lit tout après `#`
(`https://tadabbur.re/#s2v255&clé=valeur`). Encodez les valeurs avec un encodeur d'URL standard. N'écrivez que ce qui est
demandé : un paramètre absent = le comportement habituel de l'application.

## Ouvrir un passage

_Un verset, une sourate, un djouz ou une page, dans le moushaf de la personne ou dans un moushaf imposé._

Le plus simple : sourate et verset. Quran.re ouvre la page du moushaf qui contient ce verset. Sans m=, chacun le voit dans SON moushaf préféré : c'est le meilleur choix pour partager.

Ajoutez m= pour imposer un moushaf précis (par exemple l'édition Tadjwîd 13 lignes) et mode=2p pour la double page.

Un numéro de page ne vaut que pour un moushaf donné (la page 50 n'a pas le même texte en 13 et en 15 lignes) : un lien de page porte donc toujours m=.

C'est exactement ce que produit la fenêtre « Partager » de l'app : « Cette page », « À partir de ce verset » ou « Cet intervalle », avec ou sans « Imposer le moushaf ».

**Exemples**

- https://quran.re/?sourate=2&verset=255  → Âyat al-Koursî, dans le moushaf de la personne
- https://quran.re/?sourate=36  → Début de la sourate Yâ-Sîn
- https://quran.re/?m=13lcolored&mode=2p&sourate=18&verset=1  → Sourate Al-Kahf, moushaf Tadjwîd 13 lignes imposé, double page
- https://quran.re/?juz=30  → Début du djouz 30
- https://quran.re/?m=15lmadinah&page=50  → Page 50 du moushaf de Médine 15 lignes

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/passage.md`](../prompts/fr/passage.md)

## Intervalle de versets

_Limiter la lecture et l'écoute à quelques versets : révision, devoir, mémorisation._

plage=2:255-257 ouvre l'app en mode Intervalle : on ne sort pas de ces versets, l'écoute s'y arrête ou y boucle.

Plusieurs morceaux : séparez-les par une virgule (2:255-257,2:285-286). Un intervalle peut traverser des sourates (67:1-68:52).

Plage fine : @ suivi d'un nombre de 0 à 1000 coupe un verset (position en millièmes du texte du verset) ; c'est ce que produit le « mode personnalisé » du Sélecteur.

L'écoute et le surlignage des versets demandent un moushaf à versets touchables (voir la liste des moushafs).

**Exemples**

- https://quran.re/?plage=2:255-257  → Âyat al-Koursî et les deux versets suivants
- https://quran.re/?plage=2:255-257,2:285-286  → Deux morceaux de la sourate Al-Baqara
- https://quran.re/?plage=112:1-114:6&audio=1  → Les trois dernières sourates, écoute activée

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/intervalle.md`](../prompts/fr/intervalle.md)

## Écoute

_Ouvrir l'écoute prête : récitateur, répétitions de chaque verset, boucle, vitesse, traduction._

audio=1 active le mode Écoute ; trad=1 affiche la traduction. rv répète chaque verset, rs répète tout le passage (infinity = en boucle), sp règle la vitesse, rec choisit le récitateur.

Ces réglages valent pour cette ouverture seulement : les préférences enregistrées de la personne ne changent jamais.

À combiner avec un verset ou un intervalle (plage=) : c'est l'usage le plus fréquent pour réviser une portion.

**Exemples**

- https://quran.re/?plage=1:1-7&audio=1&rv=3  → Al-Fâtiha, chaque verset 3 fois
- https://quran.re/?plage=78:1-16&audio=1&rs=infinity&rec=houssary  → Début de An-Naba' en boucle, récitateur Al-Housary
- https://quran.re/?sourate=2&verset=255&audio=1&trad=1&sp=0.75  → Âyat al-Koursî, lente, avec traduction

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/ecoute.md`](../prompts/fr/ecoute.md)

## Mémorisation

_Ouvrir une séance de mémorisation (hifz) prête sur un passage._

Les liens de mémorisation ouvrent l'outil de mémorisation de Quran.re directement réglé sur un passage.

En attendant, vue=memorisation ouvre l'écran de réglage de la mémorisation, et un intervalle avec écoute en boucle (type « Écoute ») sert déjà à réviser.

**Exemples**

- https://quran.re/?vue=memorisation  → Écran de mémorisation
- https://quran.re/?outil=memo.v.c&plage=78:1-30  → Séance de mémorisation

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

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/memo.md`](../prompts/fr/memo.md)

## Quiz

_Lancer un quiz sur un passage, ou rejoindre une partie en groupe._

Rejoindre une partie de quiz en groupe : quiz= suivi du code à 6 chiffres affiché par l'animateur.

vue=quiz ouvre l'écran du quiz. Les liens qui lancent un quiz réglé sur un passage sont décrits ci-dessous dès qu'ils sont disponibles.

**Exemples**

- https://quran.re/?vue=quiz  → Écran du quiz
- https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30  → Quiz sur le passage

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

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/quiz.md`](../prompts/fr/quiz.md)

## Retour vers votre app

_Après la lecture ou l'écoute, proposer un bouton pour revenir dans l'application partenaire._

Une application partenaire déclarée peut demander à Quran.re d'afficher un bouton « Revenir à … » qui ramène la personne chez elle.

Pour des raisons de sécurité, seules les destinations inscrites dans la liste officielle sont acceptées : une adresse quelconque n'est jamais suivie. Pour être ajouté, contactez Quran.re.

**Exemples**

- https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30

- Paramètre : `retour=<valeur>`
- Valeurs acceptées :
  - `hifz` : Application de hifz (sabaq du professeur) — https://mufradat.fr/hifz/ — bouton « Envoyer comme sabaq »
- statut : disponible
- Note : Le lien porte un MOT de cette liste, jamais une adresse (aucune redirection ouverte). En mode Sélection et sur un passage ouvert (plage=), Quran.re affiche le bouton ; il ouvre <adresse>?plage=<plage> (même grammaire que plage=, plage fine « @ » comprise : l’application partenaire peut ignorer ce qui suit « @ »). Nouveau partenaire : accord du propriétaire, puis une entrée ici et dans RETOURS (js/gestion_url.js de Quran.re).
- Exemple : `https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30`

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/retour.md`](../prompts/fr/retour.md)

## Quran.re Tadabbur

_Ouvrir un verset ou un mot dans l'app d'étude : traductions, tafsir, qirâʾât, mot à mot, grammaire._

Tadabbur lit tout après le # : d'abord la référence (#s2v255, une plage #s2v255-257, un mot #s2v255w3), puis des options &clé=valeur.

Les « cibles » ouvrent directement une rubrique : la fiche du verset, ses traductions, son tafsir, ou la grammaire d'un mot.

Un lien Tadabbur invalide est refusé et signalé ; l'app s'ouvre alors normalement. save=1 est le seul moyen d'enregistrer des réglages d'écoute chez la personne.

**Exemples**

- https://tadabbur.re/#s2v255  → Âyat al-Koursî dans Tadabbur
- https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTafsir  → Tafsir d'Âyat al-Koursî
- https://tadabbur.re/#s1v2w2&o=grammaire&aff=mam  → Grammaire du 2e mot de 1:2

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/tadabbur.md`](../prompts/fr/tadabbur.md)

## Laisser choisir l'app

_Un lien neutre : la personne choisit Quran.re ou Tadabbur, et installe l'app si besoin._

https://quran.re/ouvrir affiche le passage et propose les deux applications, avec leur lien d'installation.

app= saute le choix ; c= demande une rubrique (cible) ; m=verset ou m=mot demande un mode (ici m n'est PAS un moushaf).

**Exemples**

- https://quran.re/ouvrir?s=2&v=255  → Choisir l'app pour Âyat al-Koursî
- https://quran.re/ouvrir?s=2&v=255&c=verset.tafsir  → Tafsir si l'app le propose

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/universel.md`](../prompts/fr/universel.md)

## Autres liens

_Livret de Tadjwîd, groupe de lecture, écrans de l'app, langue, liens courts._

tadjwid= ouvre le livret de Tadjwîd sur un chapitre (tadjwid=sommaire : le livret entier, sur son sommaire) ; khatm= rejoint un groupe de lecture (code donné par l'app) ; vue= ouvre un écran ; lang= choisit la langue de l'interface.

partage= ouvre la recherche avec un texte déjà saisi, par exemple « 2:255 » ou un nom de sourate.

Liens courts publics, figés : quran.re/3, quran.re/7, quran.re/ligne, quran.re/memo, quran.re/revision, quran.re/tadjwid (livret de Tadjwîd). Les liens de séance (quran.re/l#s=…) sont fabriqués par l'app seulement.

**Exemples**

- https://quran.re/?tadjwid=sommaire  → Livret de Tadjwîd, sur son sommaire
- https://quran.re/?tadjwid=qalqala  → Livret de Tadjwîd : la qalqala
- https://quran.re/?vue=recherche&lang=en  → Recherche, interface en anglais
- https://quran.re/?partage=2%3A255  → Recherche pré-remplie « 2:255 »

Prompt complet à donner à une IA ou à un développeur : [`prompts/fr/autres.md`](../prompts/fr/autres.md)
