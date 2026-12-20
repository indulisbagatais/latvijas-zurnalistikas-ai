---
name: lv-procurement-analysis
description: Analizē Latvijas publisko iepirkumu paziņojumus, uzvarētājus, procedūras, cenu un laika modeļus. Izmanto iepirkuma, līgumu vai pasūtītāja darbību izpētē.
---

# Publisko iepirkumu analīze

## Darba plūsma
1. Definē pasūtītāju, nozari, datumu intervālu, iepirkuma slieksni un analītisko jautājumu.
2. IUB atvērto datu servisā meklē paziņojumus, rezultātus, grozījumus un sūdzības; fiksē procedūras identifikatoru, datu struktūras periodu, lejupielādes laiku un hash.
3. Apstrādā paziņojumu versijas: ievēro `clonedFrom`, saglabā vecās versijas un nosaki, kura ir aktuālā konkrētajā jautājumā. Neapvieno e-veidlapas ar vecajām shēmām bez migrācijas noteikumiem.
4. Normalizē pasūtītāja un piegādātāja identitāti pēc reģistrācijas numura. Saglabā CPV, procedūras veidu, paziņoto vērtību, līguma summu, PVN statusu, termiņu, partiju un kritēriju laukus.
5. Pārbaudi konkurenci: piedāvājumu skaitu, termiņa ilgumu, noraidīšanas/atcelšanas informāciju, atkārtotas procedūras, sūdzības un lēmumus. Trūkstošs lauks nav nulle.
6. Salīdzini līdzīgus iepirkumus tikai pēc CPV, apjoma, kvalitātes, laika un ģeogrāfijas atbilstības. Ziņo par salīdzinājumu un ārējiem faktoriem.
7. Pārbaudi paziņojumu pret līgumu, lēmumu, budžetu, izpildes dokumentiem un iestādes skaidrojumu. Paziņojums viens pats nepierāda faktisku piegādi vai samaksu.
8. Aprēķini signālus (piem., koncentrācija, viena pretendenta īpatsvars, grozījumu biežums) ar formulu, saucēju un datu pilnīguma piezīmi.
9. Nodod atradumus 03/04/09 Skills, lietojot formulējumu “pārbaudāms signāls”, ne “korupcija”.

## Rīki un avoti
IUB JSON/XML serviss, API klients, Python/R/SQL, CSV/JSON validācija, PDF līgumu lasītājs, vizualizācijas rīks. Primāri IUB un TED, pasūtītāju lēmumi/līgumi/gada pārskati, KNAB vai tiesu publikācijas atbilstošā tvērumā. Jāņem vērā, ka e-veidlapu un agrāko paziņojumu struktūras atšķiras, kā arī atvērto datu kopas neataino visu līguma izpildi.

## Izejas shēma
Iepirkumu tabula ar identifikatoriem, versiju ķēdi, summas tipu, statusu, laika logu, datu kvalitātes piezīmi; metodes fails ar atlases kritērijiem; katram signālam alternatīva un avota dokumenta vieta.

