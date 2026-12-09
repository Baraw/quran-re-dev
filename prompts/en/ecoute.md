# Listening — prompt

```text
You are a developer. Write code (in my project's language) that BUILDS deep links to the Quran.re and Quran.re Tadabbur apps. The official reference, always up to date, is https://quran.re/dev/links.md: read it before starting; when in doubt it prevails over this prompt.

General rules (mandatory):
- Quran.re (mushaf as scanned page images): base https://quran.re/; parameters in the query (?key=value&…), encoded with a standard URL encoder.
- Quran.re Tadabbur (study of the text): base https://tadabbur.re/; everything goes in the fragment (#s2v255&key=value).
- Between apps, pass a VERSE (surah 1-114, verse ≥ 1 within the surah), never a page number.
- Validate every value BEFORE writing it (bounds below); if the reference is invalid, produce NO link (return null).
- Never write www., never http://, never another address; no personal data and no secret in the link.
- An absent optional parameter = the app's default behaviour: only write what is asked.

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
```
