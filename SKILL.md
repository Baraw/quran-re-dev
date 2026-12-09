---
name: quran-re-links
description: Build, check and explain deep links to the Quran.re (scanned mushaf reader) and Quran.re Tadabbur (text study) apps — open a verse, a range, a listening session, a memorisation or quiz session. Use whenever a task links to the Quran or to these apps.
---

# Quran.re and Quran.re Tadabbur deep links

## Stay up to date

- The single source of truth is https://quran.re/dev/links.md (updated in place, dated changelog at the top). Fetch it at the start of
  each task that writes links, and whenever this file and the reference disagree: the reference wins.
- This skill itself lives at https://quran.re/dev/SKILL.md : re-download it from time to time.
- Human-friendly page with a live link builder: https://quran.re/dev/ ; public repository: https://github.com/Baraw/quran-re-dev.
- Answer the user in their own language; parameter names and values stay exactly as written here.

## General rules

You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

## Open a passage

Link type: OPEN A PASSAGE in Quran.re.
Inputs: surah (1-114), optional verse, OR juz (1-30) and optional quarter (1-4), OR page + mushaf; optional mushaf; optional double page.
Forms:
- verse: https://quran.re/?sourate=<S>&verset=<V>
- surah alone: https://quran.re/?sourate=<S>
- juz: https://quran.re/?juz=<J>[&quart=<Q>]
- page: https://quran.re/?m=<mushaf>&page=<N> (displayed page of THAT mushaf; m= required)
- imposed mushaf: add m=<id>; double page: add mode=2p (otherwise mode=simple or nothing).
Without m=, the person keeps their mushaf: only add it when asked.
Mushafs (m=), with their valid displayed pages:
- 13lcolored : Tajweed (13 lines, pages 4-852, touchable verses, double page)
- 13lashiqeen : Color Tajweed (Ashiqeen) (13 lines, pages 4-851, touchable verses, double page)
- 13lclassic : Classic (13 lines, pages 2-848, touchable verses, double page)
- 13l : Bold (13 lines, pages 2-848, touchable verses, double page)
- 13lvert : Deeniyat (13 lines, pages 2-848, touchable verses, double page)
- 13lQC : QC (13 lines, pages 2-851, touchable verses, double page)
- 13lenglish : English (13 lines, pages 2-850, double page)
- 13lsabah : 7 variants القراءات السبع (Photo) (13 lines, pages 2-848)
- 13ltrois : 3 variants القراءات الثلاثة (Photo) (13 lines, pages 2-848)
- 13ltrois_aslam : 3 variants القراءات الثلاثة (Digital) (in progress) (13 lines, pages 2-364)
- 13lsabah_aslam : 7 variants القراءات السبع (Digital) (13 lines, pages 2-848)
- 13lsabah_aim : 7 variants القراءات السبع (Another version) (in progress) (13 lines, pages 5-28)
- 15ltadjwid : Tajweed (15 lines, pages 2-621, double page)
- 15lmadinah_indopak : IndoPak (15 lines, pages 2-611, double page)
- 15lvert : Green (15 lines, pages 2-621, double page)
- 15lmadinah : Madinah (15 lines, pages 1-604, double page)
- 15ldigital : Digital (15 lines, pages 2-620, double page)
Expected examples:
- https://quran.re/?sourate=2&verset=255  → Ayat al-Kursi, in the person's mushaf
- https://quran.re/?sourate=36  → Start of surah Ya-Sin
- https://quran.re/?m=13lcolored&mode=2p&sourate=18&verset=1  → Surah Al-Kahf, 13-line Tajweed mushaf imposed, double page
- https://quran.re/?juz=30  → Start of juz 30
- https://quran.re/?m=15lmadinah&page=50  → Page 50 of the 15-line Madinah mushaf

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Range of verses

Link type: RANGE OF VERSES in Quran.re.
Form: https://quran.re/?plage=<block>[,<block>…] (parameter plage; aliases range and intervalle are read, but write plage).
- block within a surah: S:V-W (W ≥ V, both within surah S); a single verse: S:V-V
- block across surahs: S1:V1-S2:V2 (S2 ≥ S1)
- several blocks: separated by commas, in reading order
- fine range (a single continuous block): S:V@n-S:V@n, n from 0 (start of the verse) to 1000 (end of the verse); absent = whole verse
Characters : , and @ may stay as they are or be encoded (%3A, %2C, %40): both are read.
Useful options with a range: audio=1, rv, rs (infinity = loop), sp, rec, m= (see the “Listening” type).
The Tadabbur app only reads S:V-W within one surah: for Tadabbur, convert to #s<S>v<V>-<W> (first block only).
Expected examples:
- https://quran.re/?plage=2:255-257  → Ayat al-Kursi and the next two verses
- https://quran.re/?plage=2:255-257,2:285-286  → Two pieces of surah Al-Baqara
- https://quran.re/?plage=112:1-114:6&audio=1  → The last three surahs, listening on

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Listening

Link type: LISTENING in Quran.re (to add to a passage or range link).
Parameters (all optional, only write the ones asked for):
- audio=1: turns on Listening mode (audio=0 turns it off)
- trad=1: shows the translation (trad=0 hides it)
- rv=<0-10, integer>: repetitions of each verse
- rs=<0-10, integer | infinity>: repetitions of the whole passage; infinity = endless loop
- sp=<0.5-2>: speed (1 = normal; decimal point: 0.75)
- rec=<identifier>: reciter, chosen from the list below (unknown identifier = ignored)
Out-of-range value: do not write it. These settings only apply to opening the link.
Reciters (rec=):
- chatri : Abu Bakr Al Shatri
- houssary : Mahmoud Khalil Al Houssary
- mahir : Maher Al Mu'aiqly
- ghamdi : Saad Al Ghamdi
- alafasy : Mishary Alafasy
- basit : Abdul Basit (Murattal)
- minshawi : M. Siddiq Minshawi
- ayoub : Muhammad Ayoub
- shuraim : Saud Al-Shuraim
- dossary : Yasser Al Dossari
- qatami : Nasser Al Qatami
- sudais : Abdurrahman As-Soudais
- rifai : Hani Ar-Rifai
- tablawi : Mohamed Al-Tablawi
- basit_mujawwad : Abdul Basit (Moujawwad)
- minshawi_mujawwad : M. Siddiq Minshawi (Moujawwad)
- husary_muallim : Al Houssary (Enseignement)
- juhany : Abdullah Al-Juhany
- ajami : Ahmed Al-Ajami
- basfar : Abdullah Basfar
- hudhaify : Ali Al-Houdhaify
- akhdar : Ibrahim Al-Akhdar
- jibreel : Muhammad Jibril
- husary_mujawwad : Al Houssary (Moujawwad)
- alijaber : Ali Jaber
- fares : Fares Abbad
- matroud : Abdullah Matroud
- tunaiji : Khalifa Al Tunaiji
- neana : Ahmed Neana
- alaqimy : Akram Al-Alaqimy
- alsuesy : Ali Hajjaj Al-Suesy
- sowaid : Ayman Sowaid
- mansoori : Karim Mansoori
- muhsinqasim : Muhsin Al-Qasim
- ismail : Mustafa Ismail
- rifai3i : Nabil Al-Rifai
- parhizgar : Parhizgar
- sahlyassin : Sahl Yassin
- bukhatir : Salah Abdul Rahman Bukhatir
- budair : Salah Al-Budair
- salamah : Yaser Salamah
- abdulkareem : Muhammad AbdulKareem
- azizalili : Aziz Alili
- albanna : Mahmoud Ali Al-Banna
The same rv, rs (without infinity), sp and rec are read by Tadabbur in its fragment (#s2v255&rv=3).
Expected examples:
- https://quran.re/?plage=1:1-7&audio=1&rv=3  → Al-Fatiha, each verse 3 times
- https://quran.re/?plage=78:1-16&audio=1&rs=infinity&rec=houssary  → Start of An-Naba' looping, reciter Al-Husary
- https://quran.re/?sourate=2&verset=255&audio=1&trad=1&sp=0.75  → Ayat al-Kursi, slow, with translation

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Memorisation

Link type: MEMORISATION in Quran.re.
- `memo` — Memorisation session (available) : `https://quran.re/?outil=memo.v.c&plage=78:1-30` — Ouvre la mémorisation déjà réglée sur le passage (outil=memo.<codes>). Valeur = l’outil puis des codes séparés par des points (alias du paramètre : o). Code absent = réglage enregistré de la personne ; code inconnu ou valeur hors liste = ignoré ; le lien n’enregistre JAMAIS rien. Portion = plage= (sinon sourate= / verset=, sinon la portion habituelle). Codes lus à vie : on en ajoute, on n’en retire pas.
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
Fallback always valid: https://quran.re/?vue=memorisation (settings screen) or a range with looping listening: https://quran.re/?plage=<S:V-W>&audio=1&rs=infinity.
Expected examples:
- https://quran.re/?vue=memorisation  → Memorisation screen
- https://quran.re/?outil=memo.v.c&plage=78:1-30  → Memorisation session

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Quiz

Link type: QUIZ in Quran.re.
- Join a group game: https://quran.re/?quiz=<6-digit code> (the code comes from the host; never invent one).
- Open the quiz screen: https://quran.re/?vue=quiz
- `quiz` — Quiz on the passage (available) : `https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30` — Lance un quiz SEUL déjà réglé sur le passage (outil=quiz.<codes>). Rien à voir avec quiz=<code> (partie en groupe). Valeur = l’outil puis des codes séparés par des points (alias du paramètre : o). Code absent = réglage enregistré de la personne ; code inconnu ou valeur hors liste = ignoré ; le lien n’enregistre JAMAIS rien. Portion = plage= (sinon sourate= / verset=, sinon la portion habituelle). Codes lus à vie : on en ajoute, on n’en retire pas.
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
Expected examples:
- https://quran.re/?vue=quiz  → Quiz screen
- https://quran.re/?outil=quiz.ou.n4.q10.t15&plage=78:1-30  → Quiz on the passage

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Back to your app

Link type: BACK TO A PARTNER APP (Quran.re shows a button to come back).
- Parameter : `retour=<valeur>`
- Accepted values :
  - `hifz` : Hifz app (teacher’s sabaq) — https://mufradat.fr/hifz/ — “Send as sabaq” button
- statut : disponible
- Note : The link carries a WORD from this list, never an address (no open redirect). In Selection mode and on an opened range (plage=), Quran.re shows the button; it opens <address>?plage=<range> (same grammar as plage=, including the fine range “@”: the partner app may ignore what follows “@”). New partner: owner’s approval, then an entry here and in RETOURS (Quran.re js/gestion_url.js).
- Example : `https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30`
Never write a free return address: only the listed values are accepted by Quran.re.
Expected examples:
- https://quran.re/?m=13lcolored&plage=78:1-30&retour=hifz → https://mufradat.fr/hifz/?plage=78:1-30

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Quran.re Tadabbur

Link type: QURAN.RE TADABBUR (study of the text).
Form: https://tadabbur.re/#<reference>[&key=value…] — everything in the fragment, reference first.
References: #s<S>v<V> (verse), #s<S>v<V>-<W> (range within one surah, W ≥ V), #s<S>v<V>w<N> (word N, word-by-word mode), #s<S> (surah = verse 1). Do not use #p<N> (Tadabbur's internal page) for a link coming from elsewhere.
Targets (section to open; add their exact parameters after the reference; a “planned” target: only write the reference):
- ref : This passage → (référence seule)
- verset.fiche : Verse sheet → &d=dialogVerset
- verset.traductions : Verse translations → &d=dialogVerset&t=dialogTrad
- verset.qiraat : Verse qira'at → &d=dialogVerset&t=dialogQuirate
- verset.tafsir : Verse tafsir → &d=dialogVerset&t=dialogTafsir
- mot.fiche : Word sheet → (référence seule) (mot ; aff=mam)
- mot.sens : Word meaning → &o=sens (mot ; aff=mam)
- mot.morphologie : Word morphology (sarf) → &o=morpho (mot ; aff=mam)
- mot.grammaire : Word grammar (nahw) → &o=grammaire (mot ; aff=mam)
- mot.occurrences : Word occurrences → &o=occ (mot ; aff=mam)
- mot.lectures : Word readings (qira'at) → &o=lectures (mot ; aff=mam)
- mot.tout : Everything on the word → &o=tout (mot ; aff=mam)
- mot.conjugaison : Word conjugation → &o=conjugaison (mot ; aff=mam) [planned]
Mode: aff=verset or aff=mam (word by word); a word target imposes aff=mam.
Listening options: rv (0-10), rs (0-10), sp (0.5-2), rec (reciter identifier); save=1 only if the person wants to SAVE these settings; st=1 = subtitles.
An invalid link (surah outside 1-114, verse outside the surah, reversed range) is refused by Tadabbur: do not produce it.
For a Quran.re link to the same verse: https://quran.re/?sourate=<S>&verset=<V> (never a page).
Expected examples:
- https://tadabbur.re/#s2v255  → Ayat al-Kursi in Tadabbur
- https://tadabbur.re/#s2v255&d=dialogVerset&t=dialogTafsir  → Tafsir of Ayat al-Kursi
- https://tadabbur.re/#s1v2w2&o=grammaire&aff=mam  → Grammar of the 2nd word of 1:2

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Let people choose the app

Link type: UNIVERSAL LINK (the person chooses the app).
Base: https://quran.re/ouvrir — parameters: `s` (sourate), `v` (verset), `fin` (fin), `w` (mot), `c` (cible), `m` (mode), `app` (app), plus the listening options (rv, rs, sp, rec).
Example: https://quran.re/ouvrir?s=2&v=255
app= : tad | qre (skips the choice). c= : one of ref, verset.fiche, verset.traductions, verset.qiraat, verset.tafsir, mot.fiche, mot.sens, mot.morphologie, mot.grammaire, mot.occurrences, mot.lectures, mot.tout, mot.conjugaison, memo, quiz. m= : verset | mot (display mode, NOT a mushaf). The page shows the passage, offers each app with its install link, and refuses an invalid reference.
Expected examples:
- https://quran.re/ouvrir?s=2&v=255  → Choose the app for Ayat al-Kursi
- https://quran.re/ouvrir?s=2&v=255&c=verset.tafsir  → Tafsir if the app offers it

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.

## Other links

Link type: OTHER Quran.re LINKS.
- Tajweed booklet: https://quran.re/?tadjwid=<chapter>, or https://quran.re/?tadjwid=sommaire (whole booklet, on its contents; equivalent short link: https://quran.re/tadjwid); chapters:
- aadaab : The Aadaab of reciting the Holy Qur’an
- makharij : The place of origin of the Arabic letters
- tajwid : Definition of Tajweed
- qalqala : Rule of Qalqala
- noun-mim-mouchaddada : Rule of Noon & Meem Mushaddadah
- lam : Rule of letter Laam
- mim-sakin : Rule of Meem Saakin
- ikhfa : Rule of Ikhfa — Noon Saakin & Tanween
- izhar : Rule of Ithaar — Noon Saakin & Tanween
- idgham : Rule of Idghaam — Noon Saakin & Tanween
- idgham-mithlayn : Rule of Idghaam Mithlayn
- idgham-moutaqaribayn : Rule of Idghaam Mutaqaaribayn
- idgham-moutajanisayn : Rule of Idghaam Mutajaanisayn
- iqlab : Rule of Iqlaab — The Alteration
- ra : Rule of the letter Raa
- madd : Rule of Madd
- madd-asli : Maddul Asli
- madd-muttasil : Maddul Muttasil
- madd-munfasil : Maddul Munfasil
- madd-lazim : Maddul Laazim
- madd-aridh : Maddul Aaridh
- shamsiyya : The Sun letters
- qamariyya : The Moon letters
- waqf : Rules of stopping
- signes-waqf : Symbols denoting pauses
- sajda : Prostration is to be made...
- index : INDEX (Surahs of THE HOLY QUR’AN)
- App screen: https://quran.re/?vue=<signets|recherche|parametres|groupe|allerA|memorisation|quiz|khatm>
- Pre-filled search: https://quran.re/?partage=<encoded text, 200 characters max>
- Interface language: lang=<fr|en|es|ar|ur|bn|hi|id> (can be combined with any link)
- Reading group: https://quran.re/?khatm=<invitation code given by the app> (never invent one)
Expected examples:
- https://quran.re/?tadjwid=sommaire  → Tajweed booklet, on its contents
- https://quran.re/?tadjwid=qalqala  → Tajweed booklet: qalqala
- https://quran.re/?vue=recherche&lang=en  → Search, interface in English
- https://quran.re/?partage=2%3A255  → Search pre-filled with “2:255”

Deliverable: a pure function (inputs → link or null), its unit tests using the examples above, and a short note explaining how to re-check https://quran.re/dev/links.md (permanent address, changelog at the top) to stay up to date.
