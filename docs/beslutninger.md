# Beslutningslog

## Besluttet

| Dato | Beslutning | Begrundelse |
| --- | --- | --- |
| 2026-11-01 | Hele projektet styres via Home Assistant, opdelt i zoner | Genbrug, automatisering og senere udvidelser |
| 2026-11-01 | Visuelt udtryk: kun varmt hvidt | Foretrukken fælles retning |
| 2026-11-01 | 2026 indeholder **kun** facade og carport/hoveddør | Økonomi, tidsforbrug og klar afgrænsning |
| 2026-11-01 | Ingen lys langs fortov/flisekant i 2026 | Fejl i tidligere visualisering korrigeret |
| 2026-11-01 | Ingen træer, hæklys eller vinduesstjerner i 2026 | Ligger i senere etaper |
| 2026-11-01 | 2027-træer skal være **levende, plantede** juletræer | Permanente træer som vokser med haven |
| 2026-11-01 | Eksisterende udtag under tagrenden og ved hoveddør er forsyningsudgangspunkt | Nye faste eludtag er ikke en del af planen |
| 2026-11-01 | 2026 budgetramme 2.500 kr. | Første etape |
| 2026-11-01 | Opdateret grundbudget 9.000 kr. over 2026-2029 | Tillæg til levende træer i 2027 |

## Observation og mulig planændring, 23.11.2026

Ejeren har vist billeder af en eksisterende udendørs stikdåse- og forlængerkabelrække under udhænget og oplyst, at tilslutning af én løs stikprop forsyner udtag langs huset. Det giver mulighed for **ét** Zigbee-stik og fælles tænd/sluk for julelys i stedet for to uafhængige zone-stik. **Intet er endeligt besluttet**, før kabler, stik, jord, vejrbeskyttelse, belastning og forsyningsforløb er kontrolleret. De gamle kabler må ikke automatisk genbruges. [Se teknisk vurdering](stroemfordeling-2026.md).

## Valg 23.11.2026: eksisterende forlængerkabelrække og ét smart-stik

Ejeren bekræfter, at kameraet får strøm fra LAN/PoE og ikke via kabelrækken. Kablerne langs udhænget bruges alene til eksisterende forlængerledninger. Valgt til 2026: Genbrug dem til julelyset og brug **ét** fælles Zigbee-smart-stik, forudsat at række, udtag og samlinger efter kontrol er egnede til udendørs brug. Ingen el-sikkerhedsgodkendelse eller installation var udført ved dette valg. Købsstatus er opdateret nedenfor pr. 03.12.2026. Kontrollér stiktype, jord, RCD/HPFI, IP/vejrbeskyttelse, kabeltype, skader, belastning og om alle lys er tilsluttet efter samme fødeprop. Hvis kablerne ikke er egnede, udskiftes de på sikker vis. Separat zoneopdeling er ikke målet i 2026.

## Åbne beslutninger

- Sikker adgang til tagrenden og faktiske kabelføringsveje.
- Montage af 1,05-1,10 m overskydende carport-istapper langs sidetagrenden; placering er afklaret.
- Guirlander købt; længdefordeling og pris afventer.
- Rustfri murbeslag/plugs til begge lodrette sider og træbeslag kun øverst; endelige antal og pris.
- Eksisterende kabelrækkes sikkerhed, jord/Type K/Schuko, RCD/HPFI, IP med stik samlet, tilstand og fælles fødepunkt.
- Automatisk genstart af alle lysforløb; Zigbee2MQTT-parring og udendørs rækkevidde bekræftet 10.12.2026.
- Antal/arter/placering af levende træer fra 2027, bl.a. hensyn til fuldvoksen størrelse.
- Om hæklys i 2027 og lys ved egen flisekant i 2028 faktisk ønskes.
- Om tidspunkt for HA-slukning skal være kl. 23 eller tidligere.

## Ændringer

Registrér væsentlige ændringer her med dato og konsekvens for økonomi, tid og design. Undgå at beskrive ideer som udførte beslutninger.

## Seneste beslutning, registreret 03.12.2026

- Ens **Sirius Easy-Line Connect Istapper 46517** på 15 m tagrende (3 x 5 m) og 3,90-3,95 m carportforkant (1 x 5 m). **To startpakker 46700**, én pr. placering. Almindelig Easy-Line Istapper 46430 og tidligere Top-Line-plan udgår.
- Carportens **1,05-1,10 m overskud** føres langs sidetagrenden efter ejerens bekræftelse. Ingen afkortning.
- **2 x 46411, 7,9 m/80 LED** til hver sin lodrette side og **1 x 46419, 11,9 m/120 LED** til hoveddøren.
- Begge lodrette sider er **murværk**, venstre 2,80 m og højre 2,20 m. Kun øverst er der træ. Ingen stolper. Dette erstatter oplysningen om træbeklædning på højre lodrette side.
- Hoveddørens udvendige monteringsforløb er **5,50 m**; dette er styrende frem for den tidligere 5,28 m karmberegning. To guirlander på 2,7 m dækker ikke 5,50 m.
- Købt: **100 tagrendekroge i Silvan, Rancho bindetråd 40 m og Branford strips 150 stk.** **NOUS A6Z, 1 stk., er bestilt**. Faktiske priser og købsdatoer er ikke oplyst; montering/parring er ikke bekræftet.
- Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet.
- **Sirius 1.290 kr.** = 796 + 198 + 158 + 89 + 49. Samlet betinget projektbudget **2.312 kr.**, rest **188 kr.** ved uændrede øvrige reserver. Faktiske betalinger, guirlandealternativ, beslag og eventuel el-udbedring kan ændre totalen.

Registreringsdatoen ovenfor er dato for denne repository-opdatering, ikke en dokumenteret købsdato. Bestilt udstyr er ikke en godkendelse af eksisterende strømforsyning. Alle åbne el-sikkerhedsforhold består.

## Seneste beslutning 03.12.2026: forlænger og fælles fordeling

Der er ét selvstændigt udendørs vægudtag ved indgangen, og to udtag under tagudhænget forsynes fra dette via den gamle kabelrække. Udtagene ligger cirka en tredjedel inde fra hver ende af tagrenden, dvs. cirka 5 m vandret til nærmeste ende. Én original Sirius Connect-forlænger 46702 på 5 m til 49 kr. tilføjes til facaden, så den planlagte tilledning bliver 10 m. Den faktiske kabelvej kontrolleres ved montage. Efter NOUS A6Z planlægges egnet udendørs fordeling med én gren til facaden og én til en central carportfordeler med plads til fire transformere. De tre almindelige Easy-Line-guirlandekæder bruger deres egne tilledninger; 46702 er kun til Connect. Den gamle kabelrække må ikke tilsluttes før faglig sikkerhedskontrol; alternativt etableres sikker erstatning. Fordeler, jordoverførsel, IP, RCD og faktiske kabellængder er ikke endeligt godkendt.

## Bekræftet køb 03.12.2026

Sirius: alle 10 planlagte varer bestilt til 1.161 kr. inkl. gratis fragt, 129 kr. under planprisen 1.290 kr. Revideret projektskøn 2.312 kr. med uændrede øvrige reserver; rest 188 kr. Modtagelse og test afventer. Ordrenummer og kvittering holdes privat.

## Købsstatus 04.12.2026

Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet. Sort udendørs elektrisk materiel fastholdes; endelig fordeler og sikkerhedskontrol afventer.

## 05.12.2026: Modtagelse og mulig forenkling

NOUS A6Z modtaget ifølge ejer. Parring og installation afventer.

Mulig forenkling (05.12.2026, ikke godkendt): Brug den bestilte seksvejs fordeler som fælles fordeler efter NOUS, med fire carporttransformere og den eksisterende kabelrækkes fødeprop i femte udtag, hvis placering, rækkevidde, fysisk plads og producentens anvisninger tillader det. Eksisterende kabelrække må ikke tilsluttes før faglig sikkerhedskontrol; jord, IP i samlet tilstand og RCD skal være afklaret. Separat tovejs fordeler købes kun hvis nødvendig.

## Kontrol 10.12.2026

Status 10.12.2026 ifølge ejer: NOUS A6Z er parret med Zigbee2MQTT, udendørs rækkevidde er tilfredsstillende, og transformerne passer fysisk i den modtagne seksvejs fordeler. Endeligt entity-id, automationsintegration, plads og rækkevidde for den gamle kabelrækkes fødeprop samt jord, IP i samlet tilstand og RCD afventer. Ingen el-sikkerhedsgodkendelse følger af pasformstesten.
