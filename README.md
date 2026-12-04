# Jul på Islandsvej

Et flerårigt projekt for julebelysning af hus, carport og have, styret via Home Assistant (HA).

**Status pr. 3. december 2026:** Ens istapper er valgt på tagrende og carportforkant. Tagrenden på 15,00 m får 3 x 5 m **Sirius Easy-Line Connect Istapper 46517** (600 LED). Carportforkanten på 3,90-3,95 m får 1 x samme 5 m **46517** (200 LED). Der bruges **to startpakker 46700**, én til hver placering. Carportens **1,05-1,10 m overskud føres rundt om hjørnet langs sidetagrenden** efter ejerens bekræftelse; ingen afkortning. Fastgørelse kontrolleres ved montage. Begge lodrette carportsider er **murværk** (venstre 2,80 m, højre 2,20 m); **kun øverst er der træ**, og der er ingen stolper. Hoveddørens udvendige monteringsforløb er **5,50 m**. Hver lodret side får sin egen **46411, 7,9 m/80 LED**; hoveddøren får **46419, 11,9 m/120 LED**. Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet.

Tagrendekroge (100 stk., Silvan), Rancho bindetråd (40 m) og Branford strips (150 stk.) er købt; NOUS A6Z (1 stk.) er bestilt. Faktiske priser og købsdatoer er ikke oplyst. Sirius er bestilt 03.12.2026 for 1.161 kr. inkl. fragt; modtagelse afventer. Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet. Montering og HA-integration er ikke bekræftet udført.

Fælles tænd/sluk med **ét smart-stik** er valgt som 2026-design. Eksisterende kabelrække ønskes genbrugt, men **el-sikkerhed, jord, RCD/HPFI, IP og kabelføring er fortsat uafklaret**. Kameraet har separat PoE. Sirius-ordre: **1.161 kr.** inkl. fragt (129 kr. under plan); betinget samlet budgetskøn **2.312 kr.**, rest **188 kr.** til loftet på 2.500 kr. Ukendte faktiske priser, guirlandealternativ og eventuel el-udbedring kan ændre totalen.

## Målet

Et imponerende, men roligt og sammenhængende udtryk med **kun varmt hvidt lys**. Belysningen skal kunne opsættes sikkert, genbruges hver jul, udbygges år for år og styres i separate zoner fra Home Assistant.

### Årsplan

| År | Fokus | Budget | Status |
| --- | --- | ---: | --- |
| **2026** | Istaplys langs facadens tagrende samt lys på carportens forkant, granguirlander og hoveddør | **2.500 kr.** | Planlagt |
| **2027** | **Rigtige små juletræer plantes** og får belysning; mulig lys i hækken | **3.500 kr.** | Foreløbig |
| **2028** | Vinduesstjerner og eventuelt flytbar belysning langs **egen flisekant, ikke fortovet** | **2.000 kr.** | Foreløbig |
| **2029** | Justeringer, reparationer og ekstra dekorationer efter erfaringer | **1.000 kr.** | Foreløbig |
| | **Samlet grundbudget** | **9.000 kr.** | |
| | Ekstra økonomisk reserve uden for årsbudgetterne | 1.000-1.500 kr. | Valgfri |

Det tidligere skøn på 7.600 kr. er opjusteret, fordi 2027 nu omfatter **plantning af levende træer** i stedet for køb af kunstige lystræer. Beløb er planlægningsestimater, ikke tilbud eller køb.

## Vigtig afgrænsning af 2026

**Kun** facadens istaplys og carport/indgang får julebelysning i 2026. **Ingen** træer, hæklys, vinduesstjerner, lys langs flisekant/fortov, facade-buske, tagryg eller taggavl indgår i 2026.

Der er ét selvstændigt udendørs vægudtag ved indgangen, og to udtag under tagudhænget forsynes fra dette via den gamle kabelrække. Udtagene ligger cirka en tredjedel inde fra hver ende af tagrenden, dvs. cirka 5 m vandret til nærmeste ende. Én original Sirius Connect-forlænger 46702 på 5 m til 49 kr. tilføjes til facaden, så den planlagte tilledning bliver 10 m. Den faktiske kabelvej kontrolleres ved montage. Efter NOUS A6Z planlægges egnet udendørs fordeling med én gren til facaden og én til en central carportfordeler med plads til fire transformere. De tre almindelige Easy-Line-guirlandekæder bruger deres egne tilledninger; 46702 er kun til Connect. Den gamle kabelrække må ikke tilsluttes før faglig sikkerhedskontrol; alternativt etableres sikker erstatning. Fordeler, jordoverførsel, IP, RCD og faktiske kabellængder er ikke endeligt godkendt.

## Dokumentation

- **[Konkret indkøbsliste og købsstatus 2026](docs/indkoeb-2026.md)**
- [Plan og etaper](docs/plan.md)
- [Budget og indkøbsprincipper](docs/budget.md) samt [budgetposter i CSV](budget/budget.csv)
- [Visuel retning og afgrænsning](docs/design.md)
- [Teknik, zoner og sikkerhed](docs/teknik.md)
- **[Strømfordeling og kabelføring 2026](docs/stroemfordeling-2026.md)**
- [Home Assistant](docs/home-assistant.md) og [YAML-eksempel](ha/automations.example.yaml)
- [Montering, sæsondrift og opbevaring](docs/montering.md)
- [Beslutninger og åbne spørgsmål](docs/beslutninger.md)
- [Udstyr og køb](docs/inventar.md)

## Aktive opgaver

**2026, i udførelsesrækkefølge:** [01 Opmåling](https://github.com/Optimerius/Jul_islandsvej/issues/1), [02 Strøm og Zigbee](https://github.com/Optimerius/Jul_islandsvej/issues/2), [03 Lyskæder/guirlander](https://github.com/Optimerius/Jul_islandsvej/issues/3), [04 Smart-stik og kabler](https://github.com/Optimerius/Jul_islandsvej/issues/4), [05 Facademontage](https://github.com/Optimerius/Jul_islandsvej/issues/5), [06 Carportmontage](https://github.com/Optimerius/Jul_islandsvej/issues/6), [07 HA-automatisering](https://github.com/Optimerius/Jul_islandsvej/issues/7), [08 Godkendelse og sæsonreview](https://github.com/Optimerius/Jul_islandsvej/issues/8).

**Senere etaper:** [2027 Træplantning](https://github.com/Optimerius/Jul_islandsvej/issues/9), [2027 Trælys og evt. hæk](https://github.com/Optimerius/Jul_islandsvej/issues/10), [2028 Vinduer og evt. flisekant](https://github.com/Optimerius/Jul_islandsvej/issues/11), [2029 Finish](https://github.com/Optimerius/Jul_islandsvej/issues/12).

[Se alle åbne Issues](https://github.com/Optimerius/Jul_islandsvej/issues).

## Arbejdsproces i GitHub

1. Planlæg i **Issues**: én konkret opgave pr. issue, med år i titlen, fx `[2026]`.
2. Afklar mål, indkøb og monteringsmetode, **før** bestilling.
3. Notér købspris og faktisk status i `budget/budget.csv` og `docs/inventar.md`.
4. Dokumentér HA-entity-id'er og testresultater i `docs/home-assistant.md`.
5. Marker issue færdigt først, når kriterierne er verificeret på stedet.
6. Afhold sæsonreview efter nedtagning og opdatér næste års plan.

Til illustrationer findes foreløbig kun visualiseringerne fra planlægningssamtalen. **De er inspirationsbilleder og ikke opmåling eller dokumentation for gennemført arbejde.** Et udvalgt billede kan senere tilføjes i `assets/` med tydelig versionsangivelse og uden private oplysninger.
