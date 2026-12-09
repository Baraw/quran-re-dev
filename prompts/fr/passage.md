# Ouvrir un passage — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : OUVRIR UN PASSAGE dans Quran.re.
Entrées : sourate (1-114), verset facultatif, OU djouz (1-30) et quart facultatif (1-4), OU page + moushaf ; moushaf facultatif ; double page facultative.
Formes :
- verset : https://quran.re/?sourate=<S>&verset=<V>
- sourate seule : https://quran.re/?sourate=<S>
- djouz : https://quran.re/?juz=<J>[&quart=<Q>]
- page : https://quran.re/?m=<moushaf>&page=<N> (page affichée de CE moushaf ; m= obligatoire)
- moushaf imposé : ajouter m=<id> ; double page : ajouter mode=2p (sinon mode=simple ou rien).
Sans m=, la personne garde son moushaf : ne l'ajoute que si on te le demande.
Moushafs (m=), avec leurs pages affichées valides :
- 13lcolored : Tadjwîd (13 lignes, pages 4-852, versets touchables, double page)
- 13lashiqeen : Tadjwîd couleur (Ashiqeen) (13 lignes, pages 4-851, versets touchables, double page)
- 13lclassic : Classique (13 lignes, pages 2-848, versets touchables, double page)
- 13l : Gras (13 lignes, pages 2-848, versets touchables, double page)
- 13lvert : Deeniyat (13 lignes, pages 2-848, versets touchables, double page)
- 13lQC : QC (13 lignes, pages 2-851, versets touchables, double page)
- 13lenglish : Anglais (13 lignes, pages 2-850, double page)
- 13lsabah : 7 variantes القراءات السبع (Photo) (13 lignes, pages 2-848)
- 13ltrois : 3 variantes القراءات الثلاثة (Photo) (13 lignes, pages 2-848)
- 13ltrois_aslam : 3 variantes القراءات الثلاثة (Digital) (en chantier) (13 lignes, pages 2-364)
- 13lsabah_aslam : 7 variantes القراءات السبع (Digital) (13 lignes, pages 2-848)
- 13lsabah_aim : 7 variantes القراءات السبع (Autre version) (en chantier) (13 lignes, pages 5-28)
- 15ltadjwid : Tadjwîd (15 lignes, pages 2-621, double page)
- 15lmadinah_indopak : IndoPak (15 lignes, pages 2-611, double page)
- 15lvert : Fond Vert (15 lignes, pages 2-621, double page)
- 15lmadinah : Madinah (15 lignes, pages 1-604, double page)
- 15ldigital : Digital (15 lignes, pages 2-620, double page)
Exemples attendus :
- https://quran.re/?sourate=2&verset=255  → Âyat al-Koursî, dans le moushaf de la personne
- https://quran.re/?sourate=36  → Début de la sourate Yâ-Sîn
- https://quran.re/?m=13lcolored&mode=2p&sourate=18&verset=1  → Sourate Al-Kahf, moushaf Tadjwîd 13 lignes imposé, double page
- https://quran.re/?juz=30  → Début du djouz 30
- https://quran.re/?m=15lmadinah&page=50  → Page 50 du moushaf de Médine 15 lignes

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
