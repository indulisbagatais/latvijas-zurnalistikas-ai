---
name: lv-company-officials
description: Izpēta Latvijas juridiskās personas un publiskās amatpersonas, izveidojot avotos balstītu, laikā precīzu profilu. Izmanto, ja jāpārbauda uzņēmums, reģistrēta amatpersona, patiesā labuma guvēja informācija vai deklarācija.
---

# Latvijas uzņēmumu un amatpersonu izpēte

## Mērķis
Izveidot pārbaudāmu subjekta profilu un faktu laika līniju, skaidri nošķirot reģistrā norādīto no faktiskās kontroles, identitātes secinājuma un hipotēzes.

## Darba plūsma
1. Reģistrē `case_id`, izpētes jautājumu, sabiedrisko interesi, datumu robežas un atļauto tvērumu.
2. Noskaidro juridiskās personas reģistrācijas numuru, reģistra nosaukumu un statusu. Vārdu meklēšanu izmanto tikai kandidātu atrašanai.
3. Iegūsti UR publiski pieejamo ierakstu/atvērtos datus un norādītos dokumentus. Fiksē reģistra datumu un precīzu versiju. Pārbaudi, vai dati ir aktuāli vai vēsturiski.
4. Izveido laika līniju: dibināšana, nosaukuma/statusa maiņa, valdes/padomes amati, pārstāvības tiesības, kapitāla daļas/PLG, reorganizācijas un dokumentu iesniegumi. Atzīmē trūkstošos periodus.
5. Amatpersonai izmanto publiski pieejamu VID deklarāciju tikai vajadzīgajā tvērumā. Reģistrē publiskošanas/iesniegšanas laiku un to, ka publiskā daļa nav pilna deklarācija.
6. Sasaisti personu ar uzņēmumu tikai ar reģistra identifikatoru vai vismaz diviem neatkarīgiem, laikam derīgiem atribūtiem. Ja identitāte nav droša, rādi kandidātus, nesavieno.
7. Pārbaudi pret dokumentiem, KNAB/iestāžu publikācijām un neatkarīgiem avotiem. Fiksē pretrunas un iespējamo labdabīgo skaidrojumu.
8. Izveido profilu ar atsevišķām sadaļām: dokumentēts, aprēķināts, izsecināts, nezināms; nodod Skill 09.

## Rīki un avoti
Drošs pārlūks, CSV/JSON lasītājs, izklājlapa, PDF lasītājs, laika līnijas veidne. Primāri: UR atvērtās kopas un publiskais API (pēc piekļuves nosacījumu pārbaudes), VID amatpersonu deklarāciju PDB, Likumi.lv/Latvijas Vēstnesis. Papildu: iestāžu gada pārskati un lēmumi, CSP konteksts. Ierobežotās UR API daļas neizmanto; VID automatizācijas intensitāti nepaaugstina pāri atļautajam.

## Obligātā izeja
`Entity` ieraksts, `valid_from/to` laika līnija, avotu saraksts, identitātes pamatojums, neatrisinātie jautājumi, pretpierādījumi, publiskojamo/personas datu minimizēšanas piezīme. Nedrīkst inferēt vainu, labuma guvēja faktisku kontroli vai motīvu tikai no amatu sakritības.

