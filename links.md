# Liens profonds de Quran.re et Quran.re Tadabbur — référence publique

> **Adresse définitive : https://quran.re/dev/links.md** — ce fichier est mis à jour EN PLACE, son adresse ne changera jamais.
> Pour rester à jour, il suffit de revérifier cette même adresse : le journal des changements est juste en dessous.
> Version explicative (non technique, avec exemples et prompts à copier) : https://quran.re/dev/
>
> Version du 2026-12-10, générée depuis le registre commun des deux applications (version v0.36.0). Ne pas recopier les listes
> ci-dessous ailleurs : elles changent ; relire ce fichier.

## Journal des changements

- **2026-12-10** — Nouvelles adresses, internationales : page https://quran.re/dev/, référence https://quran.re/dev/links.md, dépôt https://github.com/Baraw/quran-re-dev. Les anciennes (quran.re/liens/, quran.re/liens.md, quran-re-liens) redirigent pour toujours.
- **2026-12-09** — Livret de Tadjwîd : tadjwid=sommaire ouvre le livret entier sur son sommaire (lien de partage de l'app), et lien court quran.re/tadjwid.
- **2026-12-09** — Première publication de cette référence (formes déjà lues par les apps depuis 2026 : rien ne change pour les liens existants).

## 0. En bref

1. Quran.re (moushaf en images de pages scannées) : `https://quran.re/?clé=valeur&…` — paramètres en **query**.
2. Quran.re Tadabbur (étude du texte) : `https://tadabbur.re/#s2v255&clé=valeur` — tout dans le **fragment**.
3. Entre deux applications on transmet toujours un **verset** (`sourate:verset`), **jamais un numéro de page**.
4. Quran.re ignore une valeur inconnue ou hors limites et ouvre le reste ; Tadabbur refuse un lien invalide et le signale.
5. Un lien ne modifie **jamais** les réglages enregistrés de la personne (Tadabbur : seulement avec `save=1`).
6. Toujours `https://`, jamais `www.`, jamais une autre adresse ; aucun secret ni donnée personnelle dans un lien.

## 1. Applications et adresses

- **Quran.re Tadabbur** (`tad`) : `https://tadabbur.re/`, paramètres en **fragment** (`#…`). Installer : Android https://play.google.com/apps/testing/re.aim.quran, iOS https://testflight.apple.com/join/dBefn1EB.
- **Quran.re** (`qre`) : `https://quran.re/`, paramètres en **query** (`?…`). Installer : Android https://play.google.com/apps/testing/re.baraw.quran, iOS https://testflight.apple.com/join/sXfwRCSH.

Lien neutre qui laisse choisir l'application : `https://quran.re/ouvrir` (§9).

## 2. Référence d'un passage

| Quoi | Quran.re | Tadabbur | Remarque |
|---|---|---|---|
| Verset | `?sourate=2&verset=255` | `#s2v255` | sourate 1-114, verset dans la sourate |
| Sourate seule | `?sourate=114` | `#s114` | = début de la sourate (verset 1) |
| Plage dans une sourate | `?plage=2:255-257` | `#s2v255-257` | fin ≥ début |
| Plusieurs blocs | `?plage=2:255-257,2:285-286` | — | Tadabbur : premier bloc seulement |
| Plage à travers des sourates | `?plage=112:1-114:6` | — | Tadabbur : premier verset |
| Plage fine (dans les versets) | `?plage=2:253@757-2:254@638` | — | `@n` : position de 0 (début du verset) à 1000 (fin) ; Tadabbur : premier verset |
| Mot | — | `#s2v255w3` | mode mot à mot |
| Djouz, quart | `?juz=30`, `?juz=2&quart=3` | — | quart de hizb 1-4 dans le djouz |
| Page | `?m=15lmadinah&page=50` | `#p57` | **jamais entre apps** (§3) |

Encodage : `:`, `,` et `@` peuvent rester tels quels ou être encodés (`%3A`, `%2C`, `%40`) ; les deux sont lus.
Alias lus à vie (n'écrivez que la forme principale) : voir §4.

## 3. Page ou verset ?

Une page n'a de sens que pour UN moushaf : la page 50 n'a pas le même texte en 13 et en 15 lignes, et chaque
moushaf scanné a ses propres pages de garde. Dans Quran.re, `page=` est la page **affichée** du moushaf `m=` (bornes
dans le tableau du §5) : un lien de page porte donc **toujours** `m=`. Dans Tadabbur, `#p` est la page de son propre
texte (2-848). Un lien d'une application vers l'autre passe **toujours par le verset** ; pour une page, prenez son
premier verset.

## 4. Quran.re — tous les paramètres (`?`)

Base : `https://quran.re/` (la page de l'application, `https://quran.re/app.html`, lit les mêmes paramètres).

| Paramètre | Alias lus | Valeurs | Effet |
|---|---|---|---|
| `m` | `moushaf`, `edition` | identifiant de moushaf (voir la liste) | Impose un moushaf. Absent : la personne garde le sien (recommandé pour un verset ou une plage). Obligatoire avec page=. |
| `mode` | — | simple \| 2p | 2p = double page (si le moushaf la propose), simple = une page. |
| `page` | `p` | entier | Page AFFICHÉE du moushaf m= (la numérotation diffère d'un moushaf à l'autre : toujours avec m=). Hors limites : ignorée. |
| `sourate` | `s`, `surah`, `sourat` | 1-114 | Sourate. Seule : ouvre le début de la sourate. |
| `verset` | `v`, `ayah`, `aya` | entier ≥ 1 | Verset de la sourate (avec sourate=) : ouvre la page qui le contient. |
| `juz` | `j`, `djouz`, `jouz` | 1-30 | Début d'un djouz (sipârah). |
| `quart` | `q`, `rub` | 1-4 | Quart de hizb dans le djouz (avec juz=). |
| `plage` | `range`, `intervalle` | S:V-V \| S:V-S:V \| blocs séparés par des virgules \| S:V@n-S:V@n | Intervalle : la lecture et l'écoute restent dans ces versets. Voir la section Intervalles. |
| `trad` | `traduction` | 1 \| 0 | Active (1) ou coupe (0) la traduction pour cette ouverture seulement. |
| `audio` | — | 1 \| 0 | Active (1) ou coupe (0) le mode Écoute pour cette ouverture seulement. |
| `rv` | `repetitions` | 0-10 | Répétitions de chaque verset (écoute). |
| `rs` | `repsel` | 0-10 \| infinity | Répétitions de toute la sélection ; infinity = en boucle. |
| `sp` | `vitesse` | 0.5-2 | Vitesse de lecture audio (1 = normale). |
| `rec` | `recitateur`, `qari` | identifiant de récitateur (voir la liste) | Récitateur pour cette ouverture. Inconnu : ignoré, le reste du lien s'applique. |
| `lang` | `langue` | fr \| en \| es \| ar \| ur \| bn \| hi \| id | Langue de l'interface à l'ouverture. |
| `khatm` | `groupe`, `group` | code d'invitation | Rejoindre un groupe de lecture (code donné par l'app, jamais un mot de passe). |
| `quiz` | `salle` | 6 chiffres | Rejoindre une partie de quiz en groupe (code affiché par l'animateur). |
| `tadjwid` | `tajwid`, `tajweed`, `tadjwide` | identifiant de chapitre (voir la liste), ou sommaire | Ouvre le livret de Tadjwîd sur ce chapitre ; « sommaire » l'ouvre sur son sommaire. |
| `outil` | `o` | memo.<codes> \| quiz.<codes> (voir Mémorisation et Quiz) | Ouvre une séance de mémorisation ou de quiz SEUL déjà réglée, sur la plage du lien. Codes : section Mémorisation / Quiz (registre). Rien à voir avec quiz= (partie en groupe). |
| `retour` | — | mot de la liste officielle (voir Retour) | Affiche un bouton pour renvoyer le passage à une application partenaire déclarée. Jamais une adresse. |
| `vue` | — | signets \| recherche \| parametres \| groupe \| allerA \| memorisation \| quiz \| khatm | Ouvre un écran de l'app (sans position). |
| `partage` | `partage_titre`, `partage_url` | texte (200 caractères max) | Ouvre la recherche avec ce texte déjà saisi (ex. « 2:255 » ou un nom de sourate). |

Donnez **une seule position** par lien : `plage`, ou `sourate`/`verset`, ou `juz`/`quart`, ou `page` (si plusieurs
sont données, `sourate`/`verset` l'emporte sur `juz`/`quart`). Sur un moushaf à versets touchables, le verset demandé
est mis en évidence à l'ouverture. Les cibles d'ouverture (`sourate`, `verset`, `juz`, `quart`) sont appliquées une fois puis retirées de l'adresse :
actualiser la page ne ramène pas au lien.

### 4.1 Ce que produit la fenêtre « Partager » de l'app

| Choix dans la fenêtre | Lien produit |
|---|---|
| Cette page | `?m=<moushaf>&page=<N>` (+ `mode=2p` en double page) |
| À partir de ce verset | `?sourate=<S>&verset=<V>` (moushaf de la personne qui reçoit) |
| Cet intervalle | `?plage=<…>` |
| Imposer le moushaf (interrupteur) | ajoute `m=<moushaf choisi>` (et `mode=2p` si double page) |
| Options cochées | `trad=1`, `audio=1`, `rv`, `rs`, `sp`, `rec` |

## 5. Moushafs (`m=`)

Liste générée depuis le catalogue de l'application (17 moushafs). « Versets touchables » = écoute verset
par verset, traduction, surlignage et intervalle disponibles sur ce moushaf. Les pages sont les pages **affichées**
valides pour `page=`. Un identifiant inconnu ouvre le moushaf par défaut (`13lcolored`).

| `m=` | Nom (fr) | Name (en) | Lignes | Pages affichées | Versets touchables | Double page |
|---|---|---|---|---|---|---|
| `13lcolored` | Tadjwîd | Tajweed | 13 | 4-852 | oui | oui |
| `13lashiqeen` | Tadjwîd couleur (Ashiqeen) | Color Tajweed (Ashiqeen) | 13 | 4-851 | oui | oui |
| `13lclassic` | Classique | Classic | 13 | 2-848 | oui | oui |
| `13l` | Gras | Bold | 13 | 2-848 | oui | oui |
| `13lvert` | Deeniyat | Deeniyat | 13 | 2-848 | oui | oui |
| `13lQC` | QC | QC | 13 | 2-851 | oui | oui |
| `13lenglish` | Anglais | English | 13 | 2-850 | non | oui |
| `13lsabah` | 7 variantes القراءات السبع (Photo) | 7 variants القراءات السبع (Photo) | 13 | 2-848 | non | non |
| `13ltrois` | 3 variantes القراءات الثلاثة (Photo) | 3 variants القراءات الثلاثة (Photo) | 13 | 2-848 | non | non |
| `13ltrois_aslam` | 3 variantes القراءات الثلاثة (Digital) (en chantier) | 3 variants القراءات الثلاثة (Digital) (in progress) | 13 | 2-364 | non | non |
| `13lsabah_aslam` | 7 variantes القراءات السبع (Digital) | 7 variants القراءات السبع (Digital) | 13 | 2-848 | non | non |
| `13lsabah_aim` | 7 variantes القراءات السبع (Autre version) (en chantier) | 7 variants القراءات السبع (Another version) (in progress) | 13 | 5-28 | non | non |
| `15ltadjwid` | Tadjwîd | Tajweed | 15 | 2-621 | non | oui |
| `15lmadinah_indopak` | IndoPak | IndoPak | 15 | 2-611 | non | oui |
| `15lvert` | Fond Vert | Green | 15 | 2-621 | non | oui |
| `15lmadinah` | Madinah | Madinah | 15 | 1-604 | non | oui |
| `15ldigital` | Digital | Digital | 15 | 2-620 | non | oui |

## 6. Écoute (Quran.re et Tadabbur)

- `rv` : répétitions de chaque verset (0 à 10, entier)
- `rs` : répétitions de la sélection (0 à 10, entier)
- `sp` : vitesse de lecture (0.5 à 2)
- `rec` : récitateur (eid du catalogue audio) (caractères autorisés : `^[A-Za-z][A-Za-z0-9._@:-]{0,79}$`)

Quran.re accepte en plus `rs=infinity` (boucle sans fin) et `audio=1` / `trad=1`. Valeur hors bornes : ignorée.

### 6.1 Récitateurs (`rec=`)

Liste générée (44 récitateurs). Les deux applications acceptent aussi les identifiants du catalogue
commun et leurs anciens alias ; un identifiant inconnu est ignoré, le reste du lien s'applique.

| `rec=` | Récitateur |
|---|---|
| `chatri` | Abu Bakr Al Shatri |
| `houssary` | Mahmoud Khalil Al Houssary |
| `mahir` | Maher Al Mu'aiqly |
| `ghamdi` | Saad Al Ghamdi |
| `alafasy` | Mishary Alafasy |
| `basit` | Abdul Basit (Murattal) |
| `minshawi` | M. Siddiq Minshawi |
| `ayoub` | Muhammad Ayoub |
| `shuraim` | Saud Al-Shuraim |
| `dossary` | Yasser Al Dossari |
| `qatami` | Nasser Al Qatami |
| `sudais` | Abdurrahman As-Soudais |
| `rifai` | Hani Ar-Rifai |
| `tablawi` | Mohamed Al-Tablawi |
| `basit_mujawwad` | Abdul Basit (Moujawwad) |
| `minshawi_mujawwad` | M. Siddiq Minshawi (Moujawwad) |
| `husary_muallim` | Al Houssary (Enseignement) |
| `juhany` | Abdullah Al-Juhany |
| `ajami` | Ahmed Al-Ajami |
| `basfar` | Abdullah Basfar |
| `hudhaify` | Ali Al-Houdhaify |
| `akhdar` | Ibrahim Al-Akhdar |
| `jibreel` | Muhammad Jibril |
| `husary_mujawwad` | Al Houssary (Moujawwad) |
| `alijaber` | Ali Jaber |
| `fares` | Fares Abbad |
| `matroud` | Abdullah Matroud |
| `tunaiji` | Khalifa Al Tunaiji |
| `neana` | Ahmed Neana |
| `alaqimy` | Akram Al-Alaqimy |
| `alsuesy` | Ali Hajjaj Al-Suesy |
| `sowaid` | Ayman Sowaid |
| `mansoori` | Karim Mansoori |
| `muhsinqasim` | Muhsin Al-Qasim |
| `ismail` | Mustafa Ismail |
| `rifai3i` | Nabil Al-Rifai |
| `parhizgar` | Parhizgar |
| `sahlyassin` | Sahl Yassin |
| `bukhatir` | Salah Abdul Rahman Bukhatir |
| `budair` | Salah Al-Budair |
| `salamah` | Yaser Salamah |
| `abdulkareem` | Muhammad AbdulKareem |
| `azizalili` | Aziz Alili |
| `albanna` | Mahmoud Ali Al-Banna |

## 7. Mémorisation, quiz et retour vers une app partenaire

### 7.1 Mémorisation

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

### 7.2 Quiz

Rejoindre une partie en groupe : `https://quran.re/?quiz=<code à 6 chiffres>` (code affiché par l'animateur).
Écran du quiz : `https://quran.re/?vue=quiz`.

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

### 7.3 Retour vers votre application

- Paramètre : `retour=<valeur>`
- Valeurs acceptées :
  - `hifz` : Application de hifz (sabaq du professeur) — https://mufradat.fr/hifz/ — bouton « Envoyer comme sabaq »
- statut : disponible
- Note : Le lien porte un MOT de cette liste, jamais une adresse (aucune redirection ouverte). En mode Sélection et sur un passage ouvert (plage=), Quran.re affiche le bouton ; il ouvre <adresse>?plage=<plage> (même grammaire que plage=, plage fine « @ » comprise : l’application partenaire peut ignorer ce qui suit « @ »). Nouveau partenaire : accord du propriétaire, puis une entrée ici et dans RETOURS (js/gestion_url.js de Quran.re).
- Exemple : `https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30`

## 8. Quran.re Tadabbur (`#`)

Base : `https://tadabbur.re/` — la référence vient en premier après `#`, puis les options `&clé=valeur`.

| Forme | Valeurs | Effet |
|---|---|---|
| `#s<S>v<V>` | S 1-114, V dans la sourate | Verset (référence, toujours en premier après #). |
| `#s<S>v<V>-<F>` | F ≥ V, même sourate | Plage dans une sourate (inversée ou hors sourate : lien refusé). |
| `#s<S>v<V>w<N>` | N ≥ 1 | Mot n° N du verset (mode mot à mot). |
| `#s<S>` | 1-114 | Sourate seule (= verset 1). |
| `#p<N>` | 2-848 | Page du texte de Tadabbur (QUL). Jamais pour aller d'une app à l'autre. |
| `d` | voir les cibles | Fenêtre à ouvrir (liste blanche de l'app). |
| `t` | voir les cibles | Onglet de la fenêtre. |
| `o` | sens \| morpho \| grammaire \| occ \| lectures \| tout | Onglet de la fiche du mot. |
| `aff` | verset \| mam | Mode d'affichage demandé (mam = mot à mot) ; l'app demande l'accord avant de changer. |
| `rv / rs / sp` | 0-10 / 0-10 / 0.5-2 | Mêmes réglages d'écoute que Quran.re (rs=infinity : Quran.re seulement). |
| `rec` | identifiant de récitateur | Récitateur (identifiants du catalogue commun ; l'ancien rang 1, 2… reste lu). |
| `save` | 0 \| 1 | 1 = enregistrer rv/rs/sp/rec comme réglages de la personne. Sans lui, rien n'est enregistré. |
| `st` | 1 | Affiche les sous-titres pendant l'écoute. |
| `m` | (historique) | Ancien paramètre d'interface de Tadabbur, encore lu : ne pas l'écrire (ne pas confondre avec m= de Quran.re). |

### 8.1 Cibles (rubrique ouverte par le lien)

Ajoutez les paramètres exacts de la cible après la référence. Une cible « prévu » n'est pas encore lue : écrivez le
lien sans ses paramètres (il ouvre le verset).

| Cible | Libellé | Paramètres | Exemple (2:255) | Statut |
|---|---|---|---|---|
| `ref` | Ce passage | — | `https://tadabbur.re/#s2v255` | disponible |
| `verset.fiche` | Fiche du verset | `d=dialogVerset` | `https://tadabbur.re/#s2v255&d=dialogVerset` | disponible |
| `verset.traductions` | Traductions du verset | `d=dialogVerset` `t=dialogTrad` | `https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTrad` | disponible |
| `verset.qiraat` | Qirâʾât du verset | `d=dialogVerset` `t=dialogQuirate` | `https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogQuirate` | disponible |
| `verset.tafsir` | Tafsir du verset | `d=dialogVerset` `t=dialogTafsir` | `https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTafsir` | disponible |
| `mot.fiche` | Fiche du mot | — | `https://tadabbur.re/#s2v255w1&aff=mam` | disponible |
| `mot.sens` | Sens du mot | `o=sens` | `https://tadabbur.re/#s2v255w1&o=sens&aff=mam` | disponible |
| `mot.morphologie` | Morphologie du mot (ṣarf) | `o=morpho` | `https://tadabbur.re/#s2v255w1&o=morpho&aff=mam` | disponible |
| `mot.grammaire` | Grammaire du mot (naḥw) | `o=grammaire` | `https://tadabbur.re/#s2v255w1&o=grammaire&aff=mam` | disponible |
| `mot.occurrences` | Occurrences du mot | `o=occ` | `https://tadabbur.re/#s2v255w1&o=occ&aff=mam` | disponible |
| `mot.lectures` | Lectures du mot (qirâʾât) | `o=lectures` | `https://tadabbur.re/#s2v255w1&o=lectures&aff=mam` | disponible |
| `mot.tout` | Tout sur le mot | `o=tout` | `https://tadabbur.re/#s2v255w1&o=tout&aff=mam` | disponible |
| `mot.conjugaison` | Conjugaison du mot | `o=conjugaison` | `https://tadabbur.re/#s2v255w1&o=conjugaison&aff=mam` | prévu |

Réservé à l'application (ne pas fabriquer) : `#partage`, `#tilawah=…`, `#tilawah-url=…`, `#tilawah-id=…`,
`#tilawah-ouvrir`.

### 8.2 Correspondance Quran.re ⇄ Tadabbur

| Depuis | Vers | Règle |
|---|---|---|
| `quran.re/?sourate=2&verset=255&m=13lcolored` | `tadabbur.re/#s2v255` | verset seul ; `m=`, `page=`, `juz=`, `quart=` abandonnés |
| `quran.re/?plage=2:255-257,2:285-286` | `tadabbur.re/#s2v255-257` | premier bloc seulement |
| `quran.re/?plage=2:253@757-2:254@638` | `tadabbur.re/#s2v253` | positions dans les versets abandonnées |
| `tadabbur.re/#s2v255&rv=3` | `quran.re/?sourate=2&verset=255&rv=3` | `rv`, `rs`, `sp`, `rec` conservés ; `d`, `t`, `o`, `aff`, `st`, `save` abandonnés |
| `tadabbur.re/#p57` | — | page interne : prendre son premier verset |

## 9. Lien universel : `https://quran.re/ouvrir`

Base : https://quran.re/ouvrir — paramètres : `s` (sourate), `v` (verset), `fin` (fin), `w` (mot), `c` (cible), `m` (mode), `app` (app), plus les options d’écoute (rv, rs, sp, rec).
Exemple : https://quran.re/ouvrir?s=2&v=255
app= : tad | qre (saute le choix). c= : une parmi ref, verset.fiche, verset.traductions, verset.qiraat, verset.tafsir, mot.fiche, mot.sens, mot.morphologie, mot.grammaire, mot.occurrences, mot.lectures, mot.tout, mot.conjugaison, memo, quiz. m= : verset | mot (mode d’affichage, PAS un moushaf). La page affiche le passage, propose chaque application avec son lien d’installation, et refuse une référence invalide.

## 10. Autres liens de Quran.re

- Livret de Tadjwîd : `https://quran.re/?tadjwid=<chapitre>` — chapitres (générés) :

  - `aadaab` — Les règles de bienséance (âdâb) de la récitation du Saint Coran / The Aadaab of reciting the Holy Qur’an
  - `makharij` — Le point d’articulation des lettres arabes / The place of origin of the Arabic letters
  - `tajwid` — Définition du Tajwîd / Definition of Tajweed
  - `qalqala` — Règle de la Qalqala / Rule of Qalqala
  - `noun-mim-mouchaddada` — Règle du Noûn et du Mîm mouchaddada / Rule of Noon & Meem Mushaddadah
  - `lam` — Règle de la lettre Lâm / Rule of letter Laam
  - `mim-sakin` — Règle du Mîm Sâkin / Rule of Meem Saakin
  - `ikhfa` — Règle de l’Ikhfâ’ — Noûn Sâkin et Tanwîn / Rule of Ikhfa — Noon Saakin & Tanween
  - `izhar` — Règle de l’Izhâr — Noûn Sâkin et Tanwîn / Rule of Ithaar — Noon Saakin & Tanween
  - `idgham` — Règle de l’Idghâm — Noûn Sâkin et Tanwîn / Rule of Idghaam — Noon Saakin & Tanween
  - `idgham-mithlayn` — Règle de l’Idghâm Mithlayn / Rule of Idghaam Mithlayn
  - `idgham-moutaqaribayn` — Règle de l’Idghâm Moutaqâribayn / Rule of Idghaam Mutaqaaribayn
  - `idgham-moutajanisayn` — Règle de l’Idghâm Moutajânisayn / Rule of Idghaam Mutajaanisayn
  - `iqlab` — Règle de l’Iqlâb — la conversion / Rule of Iqlaab — The Alteration
  - `ra` — Règle de la lettre Râ’ / Rule of the letter Raa
  - `madd` — Règle du Madd / Rule of Madd
  - `madd-asli` — Madd Aslî / Maddul Asli
  - `madd-muttasil` — Madd Mouttasil / Maddul Muttasil
  - `madd-munfasil` — Madd Mounfasil / Maddul Munfasil
  - `madd-lazim` — Madd Lâzim / Maddul Laazim
  - `madd-aridh` — Madd ‘Âridh / Maddul Aaridh
  - `shamsiyya` — Les lettres solaires / The Sun letters
  - `qamariyya` — Les lettres lunaires / The Moon letters
  - `waqf` — Les règles de l’arrêt / Rules of stopping
  - `signes-waqf` — Les signes de pause / Symbols denoting pauses
  - `sajda` — La prosternation doit être faite… / Prostration is to be made...
  - `index` — INDEX (sourates du SAINT CORAN) / INDEX (Surahs of THE HOLY QUR’AN)

- Écran de l'app : `?vue=signets|recherche|parametres|groupe|allerA|memorisation|quiz|khatm`.
- Recherche pré-remplie : `?partage=<texte>` (200 caractères au plus ; « 2:255 » ou un nom de sourate y devient un raccourci).
- Groupe de lecture : `?khatm=<code d'invitation>` (donné par l'app ; jamais un mot de passe).
- Langue de l'interface : `lang=fr|en|es|ar|ur|bn|hi|id` (combinable avec tout lien).
- Liens courts publics, figés à vie : `https://quran.re/3`, `/7`, `/ligne`, `/memo`, `/revision`.
- Séance de lecture `https://quran.re/l#s=…` : paquet fabriqué par l'app seulement (format interne, ne pas construire).

## 11. Sécurité

- Validez chaque valeur avant de l'écrire (bornes ci-dessus) et encodez-la (`encodeURIComponent` ou équivalent).
- Les applications ne mettent jamais une valeur de lien telle quelle dans la page : tout est filtré, borné ou ignoré.
- Aucun secret ni donnée personnelle dans un lien : `khatm=` et `quiz=` sont des codes d'invitation, jamais un mot de passe.
- Un lien ne peut pas modifier les réglages enregistrés (Quran.re : jamais ; Tadabbur : seulement `save=1`, à n'écrire
  que si la personne le veut).
- Un retour vers une app partenaire n'accepte que les destinations de la liste officielle (§7.3), jamais une adresse libre.
- N'écrivez que `https://quran.re/…` et `https://tadabbur.re/…` (jamais `www.`, `http://`, ni une copie du site).

## 12. Rétrocompatibilité et stabilité

- Toute forme décrite ici est **lue à vie** : un lien déjà diffusé (message, QR code imprimé, raccourcisseur) continuera
  de fonctionner. Les alias historiques (`s`, `v`, `surah`, `ayah`, `range`, `p`, `moushaf`…) restent lus.
- Les changements sont **additifs** et datés dans le journal en tête de ce fichier.
- Anciennes adresses de Tadabbur encore lues : `https://aim.re/quran/tadabbur/`, `https://aim.re/tadabbur/`. Écrivez toujours `https://tadabbur.re/`.
- Un identifiant de moushaf renommé garde son ancien nom comme alias.

## 13. Exemples par type

### Ouvrir un passage

Un verset, une sourate, un djouz ou une page, dans le moushaf de la personne ou dans un moushaf imposé.

- https://quran.re/?sourate=2&verset=255  → Âyat al-Koursî, dans le moushaf de la personne
- https://quran.re/?sourate=36  → Début de la sourate Yâ-Sîn
- https://quran.re/?m=13lcolored&mode=2p&sourate=18&verset=1  → Sourate Al-Kahf, moushaf Tadjwîd 13 lignes imposé, double page
- https://quran.re/?juz=30  → Début du djouz 30
- https://quran.re/?m=15lmadinah&page=50  → Page 50 du moushaf de Médine 15 lignes

### Intervalle de versets

Limiter la lecture et l'écoute à quelques versets : révision, devoir, mémorisation.

- https://quran.re/?plage=2:255-257  → Âyat al-Koursî et les deux versets suivants
- https://quran.re/?plage=2:255-257,2:285-286  → Deux morceaux de la sourate Al-Baqara
- https://quran.re/?plage=112:1-114:6&audio=1  → Les trois dernières sourates, écoute activée

### Écoute

Ouvrir l'écoute prête : récitateur, répétitions de chaque verset, boucle, vitesse, traduction.

- https://quran.re/?plage=1:1-7&audio=1&rv=3  → Al-Fâtiha, chaque verset 3 fois
- https://quran.re/?plage=78:1-16&audio=1&rs=infinity&rec=houssary  → Début de An-Naba' en boucle, récitateur Al-Housary
- https://quran.re/?sourate=2&verset=255&audio=1&trad=1&sp=0.75  → Âyat al-Koursî, lente, avec traduction

### Mémorisation

Ouvrir une séance de mémorisation (hifz) prête sur un passage.

- https://quran.re/?vue=memorisation  → Écran de mémorisation
- https://quran.re/?outil=memo.v.c&plage=78:1-30  → Séance de mémorisation

### Quiz

Lancer un quiz sur un passage, ou rejoindre une partie en groupe.

- https://quran.re/?vue=quiz  → Écran du quiz
- https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30  → Quiz sur le passage

### Retour vers votre app

Après la lecture ou l'écoute, proposer un bouton pour revenir dans l'application partenaire.

- https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30

### Quran.re Tadabbur

Ouvrir un verset ou un mot dans l'app d'étude : traductions, tafsir, qirâʾât, mot à mot, grammaire.

- https://tadabbur.re/#s2v255  → Âyat al-Koursî dans Tadabbur
- https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTafsir  → Tafsir d'Âyat al-Koursî
- https://tadabbur.re/#s1v2w2&o=grammaire&aff=mam  → Grammaire du 2e mot de 1:2

### Laisser choisir l'app

Un lien neutre : la personne choisit Quran.re ou Tadabbur, et installe l'app si besoin.

- https://quran.re/ouvrir?s=2&v=255  → Choisir l'app pour Âyat al-Koursî
- https://quran.re/ouvrir?s=2&v=255&c=verset.tafsir  → Tafsir si l'app le propose

### Autres liens

Livret de Tadjwîd, groupe de lecture, écrans de l'app, langue, liens courts.

- https://quran.re/?tadjwid=sommaire  → Livret de Tadjwîd, sur son sommaire
- https://quran.re/?tadjwid=qalqala  → Livret de Tadjwîd : la qalqala
- https://quran.re/?vue=recherche&lang=en  → Recherche, interface en anglais
- https://quran.re/?partage=2%3A255  → Recherche pré-remplie « 2:255 »
