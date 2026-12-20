---
name: lv-financial-risk-analysis
description: Pārbauda publiski pieejamus Latvijas uzņēmumu finanšu pārskatus un ekonomiskos rādītājus, meklējot izmaiņas un risku pavedienus bez krāpšanas piedēvēšanas.
---

# Finanšu un ekonomisko risku analīze

## Darba plūsma
1. Definē jautājumu, uzņēmumu reģistrācijas numuru, pārskata gadus, valūtu un salīdzināmo nozaru/uzņēmumu grupu.
2. Atrodi publiskos gada pārskatus un attiecīgās iestādes dokumentus. Fiksē pārskata periodu, iesniegšanas datumu, pārskata veidu un labojumu versiju.
3. Izvelc tikai salīdzināmus posteņus: ieņēmumi, peļņa/zaudējumi, aktīvi, saistības, pašu kapitāls, darbinieki un naudas plūsma, ja tā publicēta.
4. Saglabā avota vērtību un vienību; pārbaudi eiro/tūkstošu eiro sajaukumu, pārskata periodu un grāmatvedības definīcijas.
5. Aprēķini izmaiņas un koeficientus ar formulām, saucējiem un robežgadījumiem. Nulles vai trūkstoša saucēja gadījumā koeficientu nerēķina.
6. Salīdzini ar CSP nozares kontekstu un uzņēmuma paša iepriekšējiem periodiem, skaidri marķējot salīdzināmības robežas.
7. Pārbaudi anomālijas pret dokumentiem, iepirkumiem, īpašnieku/amatpersonu izmaiņām un uzņēmuma atbildi. Apsver sezonālu, strukturālu, vienreizēju vai grāmatvedisku skaidrojumu.
8. Ziņo: novērojums → aprēķins → nozīme → ierobežojums → nākamā pārbaude. Nosūti citu risku kategoriju Skill tikai ar atsevišķu hipotēzi.

## Rīki un avoti
PDF/Excel parsētājs ar manuālu verifikāciju, Python/R, SQL, grafiki, URI/hash reģistrs. Primāri publiski UR/VID pieejamie gada pārskati un uzņēmumu iesniegtie dokumenti, CSP Oficiālās statistikas portāls, IUB. Sekundāri auditoru/uzņēmumu gada ziņojumi un rūpīgi atlasīti nozares pētījumi. Publiskā pārskata neesamība nepierāda slēpšanu; privāto kontu, nodokļu datu vai bankas darījumu piekļuve netiek pieņemta.

## Aizliegts secinājums
“Neparasti” vai “pasliktinās” nav “krāpšana”. Nepiešķir AML, maksātnespējas vai sankciju statusu kā automātisku reputācijas vērtējumu. Lielo skaitļu un grafiku secinājumus pārbauda otrs analītiķis.

