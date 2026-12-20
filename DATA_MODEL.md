---
title: Datu un pierādījumu modelis
---

# Datu un pierādījumu modelis

## Entītijas un minimālie lauki

| Entītija | Minimālie lauki |
|---|---|
| `Case` | `case_id`, jautājums, sabiedriskā interese, tvērums, hipotēzes, izveides/termiņa datums, atbildīgais, piekļuves grupa |
| `Source` | `source_id`, organizācija/izdevējs, URL, primārais/sekundārais, piekļuves klase, licence/noteikumi, izgūšanas metode, atjaunošanās biežums, pārbaudīts datums |
| `Artifact` | `artifact_id`, `source_id`, oriģinālā URI, SHA-256, MIME, iegūšanas laiks UTC + LV laika zona, avota/publicēšanas datums, versija, faila glabātuve, redakcijas status |
| `Entity` | stabils iekšējais ID, veids (juridiska persona/persona/iestāde/projekts), identificējošā atribūta tips/vērtība, avots, derīguma periods, identitātes pārliecība |
| `Assertion` | apgalvojuma teksts, veids (fakts/aprēķins/interpretācija/hipotēze), laika periods, subjekts, predikāts, objekts/vērtība, `case_id`, statuss |
| `Evidence` | `assertion_id`, `artifact_id`, precīza lapa/rinda/JSON ceļš/fragmenta citāts, atbalsta vai pretrunā, iegūšanas metode, pārbaudītājs |
| `Relationship` | avots/galamērķis, attiecības tips, derīgs no/līdz, paziņots vai faktisks, avota apgalvojums, dedukcijas metode, pārliecība |
| `AnalysisRun` | kods/notebook versija, ievaddatu hash, parametri, izpildlaiks, iznākums, pazīstamie ierobežojumi |
| `Review` | pārskatītājs, pārskatītais objekts, pārbaudes veids, datums, lēmums, labojumi, neatkarības piezīme |

## Datu noteikumi

- Visas datumu attiecības glabā kā avota norādīto datumu un normalizētu ISO 8601; laiku glabā UTC un prezentē Europe/Riga.
- Naudas vērtībai glabā summu, valūtu, PVN statusu, summas tipu (paredzamā/līguma/izmaiņu/faktiskā), avotu un periodu. Nesaskaita nesalīdzināmas summas.
- Saglabā raw snapshot un atsevišķu normalizēto tabulu; labojums rada jaunu versiju, nekad nepārraksta agrāko artefaktu.
- Katram secinājumam obligāti ir datu izcelsmes ceļš: `Assertion → Evidence → Artifact → Source`.
- Identitātes sasaistē obligāts pamatojums: reģistrācijas numurs vai vairāki neatkarīgi atribūti; vārda/adreses sakritība viena pati nav pietiekama.
- Attiecībām ir laika derīgums. “Bija valdes loceklis 2021. gadā” nedrīkst attēlot kā aktuālu amatu.
- Izmantotajam avota fragmentam saglabā minimāli nepieciešamo saturu. Sensitīvus laukus rediģē/šifrē atsevišķi.

## Atraduma veidne

```yaml
claim_id: CLM-0001
case_id: CASE-0001
text: "Uzņēmums X publicētajā paziņojumā norādīts kā līguma slēdzējs."
type: documented_fact # calculation | interpretation | hypothesis
valid_time: [2025-03-01, 2025-03-01]
evidence:
  - artifact_id: ART-0001
    locator: "IUB JSON: /result/contractor/name"
    excerpt: "..."
    direction: supports
source_quality: P1
counterevidence: []
alternatives: []
uncertainty: "Paziņojums pats neapstiprina faktisko izpildi vai samaksu."
review: pending
```

