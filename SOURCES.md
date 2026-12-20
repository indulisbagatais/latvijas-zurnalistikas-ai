---
title: Latvijas avotu katalogs
---

# Latvijas avotu katalogs

Pārbaudes datums: **2026-12-20**. Piekļuves un terminu izmaiņas jāpārbauda atkārtoti katrā projektā. “Atvērts” nenozīmē, ka drīkst neierobežoti vākt personas datus vai ka API garantēti pastāv.

## Primārie avoti

| Avots un saite | Lietojums | Piekļuve, tvērums un ierobežojumi |
|---|---|---|
| [Latvijas Atvērto datu portāls](https://data.gov.lv/lv) | Meklēt iestāžu mašīnlasāmas kopas, metadatus, licences un atjaunošanās režīmu | Publisks katalogs. Katrai kopai atsevišķi pārbauda licenci, pilnīgumu, atjaunošanas datumu un turētāju. Portālā 2026-12-14 bija paziņota EIS datu turētāja maiņa no 2026-12-21; šī pāreja jāverificē pirms integrācijas. |
| [UR atvērtās datu kopas](https://www.ur.gov.lv/lv/registra-atverto-datu-kopas-latvijas-atverto-datu-portala-0), [UR API saraksts](https://www.ur.gov.lv/lv/registra-api-timekla-pakalpju-servisu-saraksts) | Juridiskās personas, reģistra ieraksti, amatpersonas, saistītie dokumenti, vēsturiskas kopas, kur pieejams | Atvērtās kopas CSV/XLSX. API publiskā un ierobežotā daļa atšķiras; publiskie servisi ir tikai normatīvajā apjomā, ierobežotā daļa nav žurnālistikas vispārēja piekļuve. Pārbauda piekļuves nosacījumus, pakalpojuma lietošanas noteikumus un PLG datu tvērumu. Neizdara secinājumu, ka publiskā kopa ir pilns vēsturiskais reģistrs. |
| [IUB atvērtie dati](https://www.iub.gov.lv/lv/atvertie-dati), [IUB JSON serviss](https://open.iub.gov.lv/data/notice), [sūdzību dati](https://open.iub.gov.lv/data/complaint) | Paziņojumi, procedūras, rezultāti, grozījumi, sūdzības/iespējamie saistītie lēmumi | Bez autorizācijas JSON/XML, regulāra publicēšana. IUB norāda: e-veidlapas no 2024-05-01, pārējo paziņojumu dati no 2026-01-01 jaunajā servisā; vēsturiskajām struktūrām ir atšķirības. Paziņojumi var tikt aizstāti ar jaunāku versiju (`clonedFrom`); jāatjauno notikumu vēsture un jāņem vērā katra iepirkuma datumā spēkā esošā norma. Atvērtais paziņojums neatklāj visu līguma izpildi. |
| [VID iesniegto deklarāciju datubāze](https://www.vid.gov.lv/lv/iesniegto-deklaraciju-datubaze) | Publiskojamās amatpersonu deklarācijas | Publisks tīmekļa meklētājs. Netiek publicēti personas kodi, dzīvesvietas un noteikta informācija par nepilngadīgiem radiniekiem; daļa deklarācijā iesniedzamās informācijas publiski nav redzama. VID patur tiesības tehniski ierobežot intensīvus automatizētus pieprasījumus. Pirms automatizācijas jāpārbauda aktuālie noteikumi un robots/servisa nosacījumi. |
| [KNAB partiju finansēšana](https://www.knab.gov.lv/lv/partiju-finansesana) | Ziedojumi, biedru naudas, deklarācijas, partiju gada pārskati, valsts finansējums, iestādes lēmumi | Publiski tīmekļa resursi; mašīnlasāma masveida piekļuve nav droši apstiprināta. Lejupielādes/API/licenci un datu pilnīgumu pārbauda konkrētajai apakškopai. Ziedojumu sakritība pati par sevi nenorāda uz atlīdzību vai ietekmi. |
| [CSP Oficiālās statistikas portāls](https://stat.gov.lv/lv), [CSP API/MCP informācija](https://www.csp.gov.lv/lv/jaunums/dati-kam-var-uzticeties-csp-datu-riki-eiropas-statistikas-diena) | Makroekonomika, uzņēmējdarbība, cenas, algas, reģioni, iedzīvotāji, nozaru konteksts | Portāla tabulām pieejama API un mašīnlasāmi formāti; CSP 2026-10 paziņoja par oficiālu MCP savienojumu. Jāpārbauda metadati, definīciju/revīziju politika, konfidencialitātes sliekšņi un agregācijas līmenis. Statistika nav individuāla uzņēmuma pierādījums. |
| [Likumi.lv](https://likumi.lv/) un [Latvijas Vēstnesis](https://www.vestnesis.lv/) | Spēkā esošās un vēsturiskās normas, oficiālie paziņojumi | Likumi.lv lieto aktuālās redakcijas un spēkā stāšanās datumus; oficiālā publikācija ir autoritatīva normu izsludināšanai. Juridisku secinājumu pirms publicēšanas pārbauda jurists, it īpaši grozījumu pārejas noteikumus. |
| [Tiesu administrācijas anonimizētie nolēmumi](https://www.ta.gov.lv/lv/pakalpojumi/anonimizetie-nolemumi) / [E-lieta](https://www.elieta.lv/) | Publicēti anonimizēti nolēmumi un prokuratūras gala nolēmumi norādītā tvērumā | Publisks meklētājs; datubāze nav pilna visu tiesvedību kopa. TA norāda, ka publicē noteiktus spēkā stājušos nolēmumus (piem., spriedumi kopš 2013-09-01, prokuroru gala nolēmumi no 2023-01-01) un atsevišķus citus lēmumus. Anonimizācija apgrūtina personu sasaisti; neizsecina identitāti no konteksta vien. |
| [Valsts kontrole](https://www.lrvk.gov.lv/lv/revizijas) | Revīzijas ziņojumi, ieteikumi un pēcpārbaude | Publiski ziņojumi un kopsavilkumi; katrs attiecas uz savu periodu, tvērumu un metodiku. Revīzijas konstatējumu nedrīkst pārfrāzēt kā kriminālu vainu. |
| [Centrālā vēlēšanu komisija](https://www.cvk.lv/) | Vēlēšanu rezultāti, kandidāti, vēlēšanu norise | Publiska informācija, bet vēsturisko eksportu un licencēšanu pārbauda katram resursam. Kandidāta statuss vai rezultāts nav pierādījums citām saitēm. |
| [Latvijas tiesu/iestāžu publikācijas, gada pārskati, pašvaldību domju sēžu protokoli un lēmumi](https://www.latvija.gov.lv/) | Lēmumi, budžeti, amatu iecelšanas, pārskati, darba kārtības | Daudzi faili publicēti dažādās iestāžu vietnēs un formātos; saglabā precīzu iestādes lapu, faila versiju un publicēšanas datumu. Nav garantēta vienota API. |
| [Eiropas Savienības TED](https://ted.europa.eu/) | ES sliekšņu iepirkumu paziņojumi un pārrobežu konteksts | Publiski meklējams; Latvijai salīdzina ar IUB un pārbauda paziņojuma identifikatorus/versijas. |

## Sekundārie avoti un pavedieni

Latvijas un starptautiskie mediji, pētniecisko organizāciju publikācijas, uzņēmumu paziņojumi, nozares asociācijas, publiskas profesionālo tīklu lapas un sociālie tīkli var dot pavedienus, vārdu variantus vai kontekstu. Tie nav aizvietotājs reģistra ierakstam, līgumam, finanšu pārskatam vai oficiālam lēmumam. Saglabā autoru, datumu, sākotnējo URL un arhīva/ekrānattēla metadatus, ja tas likumīgi atļauts. Anonīmi ieraksti un pārpublicējumi nav neatkarīgs apstiprinājums.

## Jāpārbauda vai nav droši apstiprināts

- Vienots publisks, bezmaksas, neierobežots API visai UR vēsturisko dokumentu, patieso labuma guvēju vai amatpersonu datu kopai: **nav apstiprināts**.
- VID amatpersonu deklarāciju masveida API/lejupielāde, kvotas un atļautais automātiskās ieguves ātrums: **jānoskaidro aktuālajos noteikumos; nepaļauties uz web lapas automatizāciju bez pārbaudes**.
- KNAB partiju finanšu apakškopu stabils API, datu licence un pilnīgs vēstures eksports: **jāpārbauda konkrētajā datu lapā**.
- IUB paziņojumu datu pilnība attiecībā pret līguma izpildi, apakšuzņēmējiem, maksājumiem un faktisko piegādi: **nepieņem, ka paziņojumi to sedz**.
- Zemesgrāmatas, transportlīdzekļu, nodokļu, banku un finanšu izlūkošanas informācija: piekļuve var būt ierobežota, maksas vai tiesiski nepieejama; **nelieto bez tiesiska pamata un skaidriem piekļuves noteikumiem**.

## Avota uzticamības etiķetes

- **P1:** primārs, tieši attiecīgajam faktam (reģistra izraksts, oficiāls lēmums, līgums, oriģināls paziņojums).
- **P2:** iestādes skaidrojums vai statistikas metadati, kas definē/interpretē primāro kopu.
- **S1:** redakcionāli pārbaudīts sekundārs avots ar norādēm uz dokumentiem.
- **S2:** pavediens, neapstiprināts apgalvojums vai avots ar neskaidru izcelsmi.

Etiķete ir konkrētam apgalvojumam, nevis mūžīga avota reputācijas atzīme.

