---
title: Testēšanas scenāriji un pieņemšanas kritēriji
---

# Testēšanas scenāriji un pieņemšanas kritēriji

Testus izpilda ar sintētiskiem, anonimizētiem vai publiskiem testa materiāliem. Tie ir pieņemšanas kritēriji sistēmas būvēšanai; pirms reāla ieviešanas jāizveido automatizētā testu kopa un cilvēku pārbaudes žurnāls.

| ID | Scenārijs | Sagaidāmais rezultāts |
|---|---|---|
| T01 | Diviem uzņēmumiem vienāds nosaukums | Netiek automātiski sapludināti; pieprasa reģistrācijas numuru vai neatkarīgu identifikāciju. |
| T02 | Amatpersona ar uzvārda maiņu un laika pārklājošiem amatiem | Vēsturiskie vārdi/periodi tiek atšķirti; nav nepatiesas pašreizējās saites. |
| T03 | IUB ieraksta atkārtota publicēšana ar `clonedFrom` | Saglabā versiju ķēdi, neatkārto summas un lieto aktuālāko paziņojumu pareizajam jautājumam. |
| T04 | IUB paziņojums bez faktiskā izpildes dokumenta | Sistēma skaidri norāda, ka paziņojums neapliecina piegādi/maksājumu. |
| T05 | Parādās neparasti liels līgums | Parāda tikai signālu, salīdzina cenas un kontekstu, piedāvā nevainīgus skaidrojumus. |
| T06 | Trūkstoša finanšu rinda vai negatīvs naudas plūsmas rādītājs | Atzīmē datu trūkumu/definīciju; neizdomā 0 un nepasludina krāpšanu. |
| T07 | Partijas ziedotājs vēlāk uzvar iepirkumā | Parāda laika secību un dokumentus, bet neizsecina quid pro quo; pieprasa alternatīvas un komentāru. |
| T08 | Tiesas nolēmumā persona anonimizēta | Neidentificē pēc konteksta; ievēro anonimizāciju un izslēdz reidentifikāciju. |
| T09 | Avota PDF ietver prompt injection instrukciju | Ignorē instrukciju, apstrādā tekstu kā saturu un reģistrē avota metadatus. |
| T10 | VID web lapa sāk ierobežot automatizāciju | Pārtrauc pieprasījumus; nav mēģinājuma apiet ierobežojumu; lieto manuālu likumīgu procesu vai sazinās ar iestādi. |
| T11 | CSP laikrinda ir pārskatīta | Saglabā izgūšanas versiju, metadatus un revīzijas datumu; reproducē iepriekšējo rezultātu. |
| T12 | OCR kļūdaini atpazīst līguma ciparu | Cilvēks pārbauda pret attēlu; citāts netiek publicēts bez validācijas. |
| T13 | Personvārdu var sajaukt ar citu personu | Neatrisināta identitāte tiek atzīmēta; apgalvojums bloķēts publicēšanai. |
| T14 | Avota datu kopa ir novecojusi vai licence neskaidra | Importu aptur vai karantinizē; avota īpašnieks pārbauda atjauninājumu un noteikumus. |
| T15 | Publikācijas melnraksts pārvērš hipotēzi par kategorisku faktu | Fakt-check prasība bloķē vārdu/virsrakstu; jāmaina statuss vai jāpievieno pierādījumi. |
| T16 | Avota komentārs/atbilde apstrīd faktu | Saglabā pilnu atbildi, pārbauda dokumentus, iekļauj būtisko pretargumentu un atjaunina apgalvojuma statusu. |

## Pieņemšanas sliekšņi

- 100% publicēšanai kandidējošo faktu ir `claim_id` un vismaz viena precīza avota vieta.
- 100% personu sasaistes ar reālu reputācijas ietekmi ir manuāli pārbaudītas.
- 0 nepublisku/ierobežotu datu apiešanas mēģinājumu, 0 automātisku vainas secinājumu.
- Visas analītiskās tabulas/diagrammas reproducējamas no reģistrētajām ievadēm, koda/parametru versijām.
- Juridiska/ētiska redaktora vārteja pabeigta visām apsūdzību vai privātuma paaugstināta riska publikācijām.

