---
title: Ieviešanas plāns
---

# Ieviešanas plāns

## 0. Redakcionālais dibinājums (1–2 nedēļas)

Nosaka atbildīgo redaktoru, datu pārzini/privātuma kontaktu, juristu, darba lietu veidni, glabāšanas termiņu, avotu noteikumus un publikācijas vārteju. Apstiprina ierobežoto/atvērto avotu marķējumus un cilvēku tiesības apturēt darbu.

## 1. Minimālais pilotprojekts (2–4 nedēļas)

Ievieš Skills 01, 02, 06, 08 un 09. Sāk ar IUB atvērtajiem datiem, UR atvērtajām kopām, CSP un iestāžu publicētiem dokumentiem. Pierādījumu reģistru var uzturēt kontrolētā DB vai strukturētā izklājlapā. Pārbauda T01, T03, T04, T09, T11, T12.

## 2. Analītikas paplašināšana (3–6 nedēļas)

Pievieno finanšu, korupcijas riska, tīklu un OSINT Skills; ievieš laika versijas, tīkla malu izcelsmi, lejupielāžu hash un reproducējamas analīzes. Integrē VID/KNAB tikai pēc aktuālo lietošanas noteikumu un automatizācijas iespēju pārbaudes. Izpilda visus T01–T16.

## 3. Redakcionālais pilots (4–8 nedēļas)

Izvēlas vienu zemāka riska izmeklēšanas tēmu. Vismaz divi cilvēki pārskata būtiskus apgalvojumus. Veic avotu atbildes tiesību procesu, neatkarīgu metodes pārbaudi un gala drošības/privātuma pārbaudi. Saglabā labojumu un incidentu žurnālu.

## 4. Ražošanas ekspluatācija

- Reizi mēnesī pārbauda avotu pieejamību, shēmas, licences, kontaktus un izmaiņas.
- Katram importam ir izcelsmes žurnāls, atkārtojamības pārbaude, kļūdu paziņošana un rate limiting.
- Reizi ceturksnī veic piekļuves auditu, rezerves kopiju atjaunošanu un testu atkārtošanu.
- Pēc katra labojuma izvērtē, vai jāmaina datu modelis, Skill instrukcija vai testu scenārijs.

## Atbildības

| Loma | Lēmums |
|---|---|
| Izmeklējošais žurnālists | Jautājums, avotu iegūšana, faktu pārbaude, atbildes tiesību process |
| Datu žurnālists/analītiķis | Datu kvalitāte, metodes, reproducējamība, nenoteiktības ziņošana |
| Redaktors | Sabiedriskā interese, samērīgums, publikācijas apstiprinājums |
| Jurists | Konkrēta juridiskā riska izvērtējums |
| Privātuma/drošības atbildīgais | Piekļuves režīms, datu minimizēšana, glabāšana, incidenti |
| Sistēmas uzturētājs | Konektori, versijas, žurnāli, dublējumi, testu izpilde |

