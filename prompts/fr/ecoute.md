# Écoute — prompt

```text
Tu es un développeur. Tu dois écrire du code (dans le langage de mon projet) qui CONSTRUIT des liens profonds vers les applications Quran.re et Quran.re Tadabbur. La référence officielle, toujours à jour, est https://quran.re/dev/links.md : lis-la avant de commencer et en cas de doute elle fait foi sur ce prompt.

Règles générales (obligatoires) :
- Quran.re (moushaf en images de pages scannées) : base https://quran.re/ ; paramètres en query (?clé=valeur&…), encodés avec un encodeur d'URL standard.
- Quran.re Tadabbur (étude du texte) : base https://tadabbur.re/ ; tout passe dans le fragment (#s2v255&clé=valeur).
- Entre applications on transmet un VERSET (sourate 1-114, verset ≥ 1 dans la sourate), jamais un numéro de page.
- Valide chaque valeur AVANT de l'écrire (bornes ci-dessous) ; si la référence est invalide, ne produis AUCUN lien (renvoie null).
- N'écris jamais www., jamais http://, jamais une autre adresse ; aucune donnée personnelle ni secret dans le lien.
- Un paramètre facultatif absent = comportement par défaut de l'app : n'écris que ce qui est demandé.

Type de lien : ÉCOUTE dans Quran.re (à ajouter à un lien de passage ou d'intervalle).
Paramètres (tous facultatifs, n'écris que ceux demandés) :
- audio=1 : active le mode Écoute (audio=0 le coupe)
- trad=1 : affiche la traduction (trad=0 la coupe)
- rv=<0-10, entier> : répétitions de chaque verset
- rs=<0-10, entier | infinity> : répétitions de tout le passage ; infinity = boucle sans fin
- sp=<0.5-2> : vitesse (1 = normale ; point décimal : 0.75)
- rec=<identifiant> : récitateur, choisi dans la liste ci-dessous (identifiant inconnu = ignoré)
Valeur hors bornes : ne l'écris pas. Ces réglages ne valent que pour l'ouverture du lien.
Récitateurs (rec=) :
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
Les mêmes rv, rs (sans infinity), sp et rec sont lus par Tadabbur dans son fragment (#s2v255&rv=3).
Exemples attendus :
- https://quran.re/?plage=1:1-7&audio=1&rv=3  → Al-Fâtiha, chaque verset 3 fois
- https://quran.re/?plage=78:1-16&audio=1&rs=infinity&rec=houssary  → Début de An-Naba' en boucle, récitateur Al-Housary
- https://quran.re/?sourate=2&verset=255&audio=1&trad=1&sp=0.75  → Âyat al-Koursî, lente, avec traduction

Livrable : une fonction pure (entrées → lien ou null), ses tests unitaires avec les exemples ci-dessus, et une courte note expliquant comment revérifier https://quran.re/dev/links.md (adresse définitive, journal des changements en tête) pour rester à jour.
```
