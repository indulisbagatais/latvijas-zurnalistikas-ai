---
name: lv-political-economic-networks
description: Kartē dokumentētas Latvijas politiskās, uzņēmumu un ekonomiskās saites ar laika periodiem un izcelsmi; nepieņem sakritību par ietekmes pierādījumu.
---

# Politisko un ekonomisko saišu analīze

## Darba plūsma
1. Definē konkrētu jautājumu un iekļaušanas noteikumus (piem., tikai reģistrēts amats, publisks ziedojums, iepirkuma līgums). Nosaki izpētes periodu.
2. Izveido sākuma entītiju kopu ar stabiliem reģistrācijas numuriem vai dokumentētiem personu ID; vārdu sakritības ir kandidāti, ne savienojumi.
3. Katru malu izveido tikai no avota: `no`, `uz`, attiecības veids, datums no/līdz, avots un precīzs fragments. Atšķir reģistrētu amatu, deklarētu saikni, darījumu, kopīgu adresi un analītisku secinājumu.
4. Normalizē uzņēmumu nosaukumus, personu vārdus, adreses un datumus, saglabājot oriģinālo pierakstu. Neapvieno mājsaimniecības adresi ar dzīvesvietas secinājumu.
5. Vizualizē tikai jautājumam nepieciešamo apakštīklu; atšķir faktu malas no hipotēzēm ar stilu un avotu ID.
6. Pārbaudi alternatīvas: vienāda adrese var būt reģistrācijas pakalpojums, kopīgs nosaukums var būt cita persona, amati var nepārklāties laikā.
7. Skaiti tīkla rādītājus tikai ar skaidru mezglu kopu, malu tipiem un laika griezumu. Centrālums nav “ietekme” vai “vainas” rādītājs.
8. Pārskata cits analītiķis; reidentifikācija no anonimizēta nolēmuma ir aizliegta. Nodod Skill 09.

## Rīki un avoti
SQL/graph datubāze, Python/NetworkX vai līdzvērtīgs rīks, vizualizācijas rīks un datu izcelsmes tabula. Primāri UR, KNAB partiju finanšu datubāze, VID publiskā deklarāciju daļa, IUB, CVK un iestāžu lēmumi. Sekundāri mediju avoti tikai kā pavedieni. PLG/amatpersonu datu pieejamību un lietošanas noteikumus pārbauda pirms katra importa.

## Izeja
Mezglu/malu fails, avotu reģistrs, laika filtrs, identitātes pārliecība, atšķirto malu leģenda, alternatīvu un trūkumu saraksts. Neveido sensacionālu tīkla zīmējumu, kas vizuāli izsaka nepierādītu saikni.

