# Autres liens — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : AUTRES LIENS de Quran.re.
- Livret de Tadjwîd : https://quran.re/?tadjwid=<chapitre>, ou https://quran.re/?tadjwid=sommaire (livret entier, sur son sommaire ; lien court équivalent : https://quran.re/tadjwid) ; chapitres :
- aadaab : Les règles de bienséance (âdâb) de la récitation du Saint Coran
- makharij : Le point d’articulation des lettres arabes
- tajwid : Définition du Tajwîd
- qalqala : Règle de la Qalqala
- noun-mim-mouchaddada : Règle du Noûn et du Mîm mouchaddada
- lam : Règle de la lettre Lâm
- mim-sakin : Règle du Mîm Sâkin
- ikhfa : Règle de l’Ikhfâ’ — Noûn Sâkin et Tanwîn
- izhar : Règle de l’Izhâr — Noûn Sâkin et Tanwîn
- idgham : Règle de l’Idghâm — Noûn Sâkin et Tanwîn
- idgham-mithlayn : Règle de l’Idghâm Mithlayn
- idgham-moutaqaribayn : Règle de l’Idghâm Moutaqâribayn
- idgham-moutajanisayn : Règle de l’Idghâm Moutajânisayn
- iqlab : Règle de l’Iqlâb — la conversion
- ra : Règle de la lettre Râ’
- madd : Règle du Madd
- madd-asli : Madd Aslî
- madd-muttasil : Madd Mouttasil
- madd-munfasil : Madd Mounfasil
- madd-lazim : Madd Lâzim
- madd-aridh : Madd ‘Âridh
- shamsiyya : Les lettres solaires
- qamariyya : Les lettres lunaires
- waqf : Les règles de l’arrêt
- signes-waqf : Les signes de pause
- sajda : La prosternation doit être faite…
- index : INDEX (sourates du SAINT CORAN)
- Écran de l'app : https://quran.re/?vue=<signets|recherche|parametres|groupe|allerA|memorisation|quiz|khatm>
- Recherche pré-remplie : https://quran.re/?partage=<texte encodé, 200 caractères max>
- Langue de l'interface : lang=<fr|en|es|ar|ur|bn|hi|id> (combinable avec tout lien)
- Groupe de lecture : https://quran.re/?khatm=<code d'invitation donné par l'app> (n'en invente jamais)
Exemples attendus :
- https://quran.re/?tadjwid=sommaire  → Livret de Tadjwîd, sur son sommaire
- https://quran.re/?tadjwid=qalqala  → Livret de Tadjwîd : la qalqala
- https://quran.re/?vue=recherche&lang=en  → Recherche, interface en anglais
- https://quran.re/?partage=2%3A255  → Recherche pré-remplie « 2:255 »

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
