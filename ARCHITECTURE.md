---
title: Arhitektūra un darbības līgums
---

# Arhitektūra un darbības līgums

## 1. Mērķis un robežas

Sistēma atbalsta publiski nozīmīgu izmeklēšanu Latvijā: uzņēmumu un amatpersonu profili, iepirkumi, finanšu tendences, politiskās finanses, publiski dokumenti, saites un statistika. Tā nav tiesībaizsardzības, kredītriska vai personu novērošanas sistēma. Tā neiegūst nepubliskus datus un pati nepieņem vainas, reputācijas vai sankciju lēmumus.

## 2. Loģiskās komponentes

| Komponente | Atbildība | Obligātā izeja |
|---|---|---|
| Darba lieta | Jautājums, tvērums, termiņi, redaktors | `case_id`, hipotēzes, izpētes plāns |
| Avotu reģistrs | Domēni, īpašnieki, licences, atjaunošanās, ierobežojumi | Avota ieraksts ar pārbaudes datumu |
| Iegūšanas slānis | Oficiālie API, atvērtie dati, manuāla dokumentu iegūšana | Nemainīts avota objekts + izgūšanas žurnāls |
| Normalizācijas slānis | Identifikatori, lauki, datumi, valūtas, dokumentu versijas | Normalizēti ieraksti, neizdzēšot sākotnējo vērtību |
| Analīzes Skills | 1–8: izpēte, salīdzināšana, aprēķini, iespējamie skaidrojumi | Pārbaudāmi atradumi un nenoteiktība |
| Pierādījumu reģistrs | Apgalvojumi, citāti, artefakti, saites, pārbaudes | `claim_id` → avota fragments → analītiķis |
| Redakcionālais vārtejas solis | Avotu neatkarība, atbildes tiesības, riska pārbaude | Apstiprināts / labojams / apturēts |
| Publicēšanas Skill | Skaidrs, precīzs teksts un grafika | Mel nraksts ar atsaucēm un atrunām |

## 3. Sadarbība starp Skills

`01 Uzņēmumu/amatpersonu izpēte` + `02 Iepirkumi` → `03 Finanšu riski` → `04 Korupcijas riska hipotēzes` → `05 Saites` → `06 Dati` un `07 OSINT` → `08 Dokumenti` → `09 Pierādījumi` → `10 Publikācija`.

Jebkurš Skill drīkst izsaukt citu, ja tas uzlabo pārbaudi. Skill nodošanā obligāti nodod `case_id`, izpētes jautājumu, entity ID (ja droši), avota ierakstus, neatrisināto jautājumu un pārliecības/nenoteiktības piezīmi. Saņēmējs neuztver iepriekšējo Skill secinājumus kā faktu bez primārā avota pārbaudes.

## 4. Standarta izmeklēšanas plūsma

1. **Definē jautājumu.** Pieraksti sabiedrisko interesi, laika logu, personas/organizācijas tvērumu, aizliegtās vai pārmērīgās izpētes robežas.
2. **Formulē pārbaudāmas hipotēzes.** Katram iespējamam apgalvojumam izveido vismaz vienu alternatīvu skaidrojumu un pierādījumu, kas hipotēzi noraidītu.
3. **Atrodi primāros avotus.** Vispirms reģistri, iestāžu dokumenti, iepirkumu paziņojumi, oficiālā statistika un tiesību akti. Sekundāros avotus izmanto pavedieniem un kontekstam.
4. **Iegūsti un fiksē.** Saglabā URL, avota nosaukumu, publicēšanas/atjaunošanas datumu, iegūšanas laiku ar laika joslu, versiju, hash, licenci/piekļuves režīmu un fragmenta atrašanās vietu.
5. **Normalizē ar izcelsmi.** Saglabā oriģinālo vērtību, normalizēto vērtību, metodi un transformācijas versiju. Nekad nepārraksti sākotnējo failu.
6. **Analizē un mēģini atspēkot.** Pārbaudi dublēšanos, laika periodus, definīcijas, trūkstošos datus, alternatīvas un iespējamu identitātes kļūdu.
7. **Pārbaudi cilvēkam.** Katru būtisku faktu pārskata otrs cilvēks. Atbildes pieprasījumu, juridisko risku un privātuma izvērtējumu noslēdz pirms publicēšanas.
8. **Publicē ar izsekojamību.** Rakstā nošķir dokumentētu faktu, aprēķinu, interpretāciju un neatbildētu jautājumu; sniedz avotus, metodi un labojumu kanālu.

## 5. Rīku profili

- **Obligāti:** drošs pārlūks; HTTP/API klients ar pieklājīgu ātruma ierobežojumu; CSV/JSON/XML/PDF lasītājs; izklājlapa; Python vai R reproducējamiem aprēķiniem; Git/DVC vai nemaināms failu žurnāls; avotu/atsauču reģistrs.
- **Papildu:** PostgreSQL/PostGIS, OCR ar manuālu verifikāciju, tīkla analīze, diagrammu rīks, dokumentu salīdzināšana, arhīva rīks tikai saskaņā ar tā noteikumiem.
- **Nedrīkst:** autentifikācijas apiešana, captcha apiešana, slepena piekļuve, personas datu masveida profilēšana, ļaunprogrammatūras/hakeru rīki, datu iegāde no neskaidriem brokeriem, sejas atpazīšana vai aizliegtu sarakstu automātiska vērtēšana.

## 6. Kvalitātes principi

Avota autoritāte ir apgalvojuma specifiska: oficiāls reģistrs ir primārs reģistra ierakstam, bet ne vienmēr faktiskās kontroles vai motīva noteikšanai. Laika salīdzinājumā izmanto avotā spēkā esošo periodu un izmaiņu versijas. Atšķirība starp datu neesamību, avota klusēšanu un negatīvu pierādījumu ir skaidri jānorāda.

