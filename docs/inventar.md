# Inventar og indkøb

**Status 08.12.2026:** Afstemt mod bestillingsmails og faktura. Bestilt eller afsendt betyder ikke modtaget eller testet.

| År | Zone | Udstyr/model | Antal/længde | Status | Købt dato | Faktisk pris | Opbevaringssted | Teststatus |
| --- | --- | --- | --- | --- | --- | ---: | --- | --- |
| 2026 | A | Tagrendekroge, Silvan | 100 stk. | Købt | Ikke oplyst | | Ikke oplyst | Ikke dokumenteret |
| 2026 | B | Rancho bindetråd | 40 m | Købt | Ikke oplyst | | Ikke oplyst | Ikke dokumenteret |
| 2026 | B | Branford strips | 150 stk. | Købt | Ikke oplyst | | Ikke oplyst | Ikke dokumenteret |
| 2026 | A+B | NOUS A6Z | 1 stk. | Modtaget 05.12.2026 | Faktura 04.12.2026 | 192 kr. ekskl. fragt | Ikke oplyst | Parring og rækkevidde OK 10.12; el-egnethed afventer |

## Øvrigt inventar og åbne punkter

- Sirius: 10 varer bestilt 03.12.2026, samlet 1.161 kr. inkl. fragt; modtaget 08.12.2026; antal og test afventer. Se [indkøbslisten](indkoeb-2026.md).
- Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet.
- Rustfri skrueøjer og skruekroge er bestilt 04.12.2026; plugs er modtaget, bekræftet 08.12.2026. Begge lodrette sider er murværk; kun øverst er træ.
- Kabler og strømfordeling afventer sikkerhedskontrol. Ingen montering eller HA-integration er bekræftet udført.

For hvert køb registreres:
- Model og fabrikant, så vi kan supplere med samme farvetone og stiksystem.
- Detaljer om IP-rating, transformer og stiktype.
- Faktisk pris og købsdato, når oplyst; tom pris er ukendt, ikke 0 kr.
- Garanti/kvittering opbevaret **privat** (ikke personlige dokumenter her).
- Opbevaringssted, mål, installationstid og kendte fejl.

Købsstatus føres også i [budget/budget.csv](../budget/budget.csv). Den gamle budgetreserve er ikke en dokumenteret betaling.

## Sirius-ordre 03.12.2026

| Model | Antal | Faktisk ordrebeløb kr. | Status |
| --- | ---: | ---: | --- |
| 46517 | 4 | 716,40 | Modtaget 08.12 |
| 46700 | 2 | 178,20 | Modtaget 08.12 |
| 46702 | 1 | 44,10 | Modtaget 08.12 |
| 46411 | 2 | 142,20 | Modtaget 08.12 |
| 46419 | 1 | 80,10 | Modtaget 08.12 |
| I alt inkl. fragt | 10 | 1.161,00 | Modtaget 08.12; antal og funktion afventer kontrol |

## Ordreoversigt 04.12.2026

| Forhandler | Varer | Varer kr. | Fragt kr. | I alt kr. | Status |
| --- | --- | ---: | ---: | ---: | --- |
| Sirius | 10 varer jf. lysplan | 1161 | 0 | 1161 | Modtaget 08.12 |
| CS MEGASTORE | 1 NOUS A6Z | 192 | 45 | 237 | Betalt; modtaget 05.12 |
| Birger A. Handel | 30 A2 øskner 305440040; 20 A2 kroge 211033040 | 400 | 68 | 468 | Ordrebekræftet |
| avXperten | 100 Fischer DuoPower 6x30, ID 137589 | 73 | 38 | 111 | Modtaget, bekræftet 08.12 |
| avXperten | Goobay 5 m Schuko kabel ID 14226; 10 mm clips ID 86964 | 215 | 39 | 254 | Modtaget 07.12 |
| AV-Cables | 1 sort 6-udtags IP44 stikdåse, 3 m | 159 | 49 | 208 | Ordrebekræftet |
| **Samlet** | | **2200** | **239** | **2439** | |

To-vejs hovedfordeler er ikke bestilt; behov og model afklares ved fysisk kontrol. Den bestilte seksvejs fordeler er tiltænkt carportens fire transformere, men transformernes fysiske pasform er bekræftet; IP i samlet tilstand, jord, RCD og gammel kabelrække er ikke godkendt. Beskyttelsesboks er ikke bestilt. Endelig montage og HA-automationstest afventer.

## Kontrol 10.12.2026

Status 10.12.2026 ifølge ejer: NOUS A6Z er parret med Zigbee2MQTT, udendørs rækkevidde er tilfredsstillende, og transformerne passer fysisk i den modtagne seksvejs fordeler. Endeligt entity-id, automationsintegration, plads og rækkevidde for den gamle kabelrækkes fødeprop samt jord, IP i samlet tilstand og RCD afventer. Ingen el-sikkerhedsgodkendelse følger af pasformstesten.
