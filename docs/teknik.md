# Teknik, strøm og sikkerhed

Dette er en **plan**, ikke en udført elinstallation eller en elektrikers projektering.

**Valgt design 23.11.2026:** Eksisterende fælles forsyningsledning under udhænget ønskes genbrugt med **ét smart-stik før fordelingskæden**. Kameraet forsynes separat via LAN/PoE og påvirkes ikke. Den ældre kabelføring er **ikke el-sikkerhedsverificeret**; alt videre indkøb/brug afhænger af kontrol. Se [strømfordelingsplanen](stroemfordeling-2026.md#faelles-forsyning). Tabellen nedenfor beskriver fysisk lysopdeling. Uafhængige HA-zoner er nu kun en alternativ løsning.

## Fysiske zoner

| Zone | 2026? | Strømforsyning | Lys | HA |
| --- | --- | --- | --- | --- |
| A: Lang facade | Ja | Eksisterende fælles forlængerledningsrække, kun efter kontrol | Varmhvide istaplyskæder | Fælles smart-stik |
| B: Carport og hoveddør | Ja | Eksisterende fælles forlængerledningsrække, kun hvis alle udtag ligger efter samme fødestik | Carportforkant + granguirlander + indgangslys | Fælles smart-stik |
| C: Hæk | Tidligst 2027 | Afklares | Varmhvidt lysnet/lyskæder | Egen styring |
| D: Plantede juletræer | Tidligst 2027 | Afklares | Varmhvide lavvoltkæder | Egen styring |
| E: Vinduer og evt. egen flisekant | Tidligst 2028 | Indendørs udtag / afklares | Stjerner / evt. lavvoltbelysning | Uafhængige zoner |

## Gældende lysdesign og mål, 03.12.2026

| Placering | Opmålt forløb | Valgt lys | Forsyning |
| --- | --- | --- | --- |
| Tagrende | 15,00 m | 3 x 46517 Connect Istapper 5 m, samlet 600 LED | 1 x 46700 startpakke |
| Carportforkant | 3,90-3,95 m | 1 x 46517 Connect Istapper 5 m, 200 LED | 1 x 46700 startpakke |
| Venstre lodrette side, murværk | 2,80 m | 1 x 46411 Easy-Line 7,9 m, 80 LED på granguirlande | Egen transformer |
| Højre lodrette side, murværk | 2,20 m | 1 x 46411 Easy-Line 7,9 m, 80 LED på granguirlande | Egen transformer |
| Hoveddør, udvendig monteringslinje | 5,50 m | 1 x 46419 Easy-Line 11,9 m, 120 LED på granguirlande | Egen transformer |

Begge istapforløb bruger **præcis samme 46517**; hvert forløb har egen **46700**. Der er **1.080 LED og fem transformere** i alt. Fire transformere hører til carport/hoveddør. De almindelige Easy-Line 46411/46419 må ikke sammenkobles med Connect. Varm hvid er valgt; Colour Change-fjernbetjening købes ikke.

Carportens forkant er 3,90 m målt, eventuelt 3,95 m langs skråkanten. Derfor er der **1,05-1,10 m overskud** på 5 m-kæden. Ejeren har bekræftet føring rundt om hjørnet langs sidetagrenden; kontrollér fastgørelse uden afkortning, klemning eller nedhæng over bilernes frie højde.

**Begge lodrette sider er murværk; kun øverst er der træ. Ingen stolper.** Dette erstatter den tidligere beskrivelse af træ på højre lodrette side. Hoveddørens **5,50 m udvendige forløb** er styrende; den tidligere karmberegning på 5,28 m er ikke monteringsmålet. De gamle 2 x 2,7 m guirlande ved døren er for korte, ligesom 2,7 m er for kort til hele venstre 2,80 m.

Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet. Længdefordeling, murbeslag/plugs og faktisk guirlandepris afventer. Almindelig Easy-Line Istapper 46430, Top-Line Iskrystal og de tidligere glatte forkantskæder udgår af aktiv plan.

Sirius er bestilt til **1.161 kr.** inkl. fragt; modtagelse afventer. NOUS A6Z er bestilt; tagrendekroge, Rancho bindetråd og Branford strips er købt. Dette ændrer ikke den åbne el-sikkerhedsstatus.

## Regel for ikke-afkortelige produkter

**Lyskæder og granguirlander må ikke blot klippes over.** Vælg kun konkrete varer, når producentens faste **lysende længde**, start/slut, forsyningsledning, transformertype, eventuelle kompatible koblinger og maksimale antal moduler er kendt. Overlængde kræver en dokumenteret, sikker og diskret føring, ikke blot et overslag på samlet antal meter.

| Del | Mål | Valg eller åbent spørgsmål |
| --- | ---: | --- |
| Tagrende | 15,00 m | 3 x 5 m Connect 46517 + 46700 |
| Carportforkant | 3,90-3,95 m | 1 x 5 m Connect 46517 + 46700; overskud 1,05-1,10 m langs sidetagrende |
| Venstre granguirlande på murværk | 2,80 m | Guirlander købt; længdefordeling afventer; egen 46411 |
| Højre granguirlande på murværk | 2,20 m | Guirlander købt; længdefordeling afventer; egen 46411 |
| Hoveddør, udvendigt | 5,50 m | Guirlander købt; længdefordeling afventer; egen 46419 |

- Sikker adgang/højde til tagrenden: `AFVENTER`.
- Faktiske kabelføringsveje og tilledningslængder: `AFVENTER`.
- Jord, Type K/Schuko, RCD/HPFI, IP med stik samlet, kabeltilstand og alle endepunkter bag samme fødeprop: `AFVENTER`.
- NOUS A6Z-modtagelse, Zigbee-rækkevidde/parring og genstart af lyskæder efter strømudfald: `AFVENTER`.

## 2026 indkøbskonfiguration

Den gældende produktliste og købsstatus findes i [indkoeb-2026.md](indkoeb-2026.md). **Strømfordeling analyseres i [stroemfordeling-2026.md](stroemfordeling-2026.md): en 4-vejs fordeler/boks må IKKE bestilles før fysisk kontrol af fire carport-transformere, stik, jord og pakninger.** Kabelføring og alle fem forventede 5 m tilledninger skal kontrolleres.

NOUS A6Z er bestilt. MQTT/Zigbee2MQTT blev konstateret i den tilsluttede HA ved tidligere kontrol; parring af julelysstikket og udendørs rækkevidde er ikke bekræftet.

## Principskitse: valgt fælles styring efter sikkerhedskontrol

```mermaid
flowchart TD
  U[Kontrolleret udendørs udtag] --> S[Et NOUS A6Z smart-stik]
  HA[Home Assistant via Zigbee2MQTT] -. samlet tænd/sluk .-> S
  S --> P[Egnet udendørs hovedfordeler]
  P --> R[Eksisterende kabelrække kun hvis godkendt]
  R --> A[46700 plus 46702 til 3 x 46517 ved tagrende]
  P --> B[Kontrolleret fordeling ved carport]
  B --> C[46700 til 1 x 46517 ved forkant]
  B --> D[Egen transformer til venstre 46411]
  B --> E[Egen transformer til højre 46411]
  B --> F[Egen transformer til hoveddør 46419]
```

Skitsen er logisk, ikke en godkendt fysisk samling. Alle udtag skal verificeres efter samme fødeprop. To separate HA-stik er alene fallback. Bestilt smart-stik godkender ikke den gamle strømfordeling.

## Sikkerhed før montering

1. Kontroller udtagenes egnethed, fejlstrømsbeskyttelse (RCD) og jordforbindelse. Få en fagperson til at vurdere forhold, der er usikre.
2. Alt monteret elektrisk udstyr, stik og forsyninger skal være beregnet til **udendørs brug**. IP44 kan være et minimum for udsatte dele, men højere kapslingsgrad kan være nødvendig afhængigt af eksponering og producentens anvisning.
3. Placér stik og transformere væk fra stående vand, hævet over terræn og så de ikke kan trække vand ind. En kasse er ikke automatisk sikker uden passende ventilations-/kabelanvisninger.
4. Brug egnede kabeltværsnit, ledningsføring og godkendte fordelingsløsninger. Undgå klemning ved døre, hjulpassage, træk og snublerisiko.
5. Lav **ingen** ændringer af den faste installation som gør-det-selv-arbejde. Skal der etableres nye faste udtag, bruges autoriseret elinstallatør.
6. Montér aldrig fra tagfladen alene for julebelysningen. Kan tagrenden ikke nås på sikker vis, hyr egnet fagperson og justér budget.
7. Til træer og dekorationer på jorden foretrækkes fabrikantgodkendt lavvolt efter strømforsyning.
8. Gennemgå strømforbrug og belastning for alle kæder og smart-stik før tænding.

## Materialevalg

- Ens varmt hvidt på alt lys, gerne fra samme system for et ensartet udtryk.
- Vælg system efter **reelle mål**, aftagelige tagrendekroge og sikker monteringshøjde.
- Smart-stik: NOUS A6Z er bestilt; bekræft danske stikforhold, udendørs egnethed i den konkrete samling og Zigbee2MQTT-parring før brug.
- Flere kæder i samme zone skal have kompatible strømforsyninger; ikke klip og splejs fabriksfremstillede kæder uden dokumenteret mulighed.

## Vedligehold

Inspektion før hver sæson, efter kraftig vind/regn og inden nedtagning. Registrér eventuelle fejl i GitHub Issues.

## Præcisering af forsyningsvej

Der er ét selvstændigt udendørs vægudtag ved indgangen, og to udtag under tagudhænget forsynes fra dette via den gamle kabelrække. Udtagene ligger cirka en tredjedel inde fra hver ende af tagrenden, dvs. cirka 5 m vandret til nærmeste ende. Én original Sirius Connect-forlænger 46702 på 5 m til 49 kr. tilføjes til facaden, så den planlagte tilledning bliver 10 m. Den faktiske kabelvej kontrolleres ved montage. Efter NOUS A6Z planlægges egnet udendørs fordeling med én gren til facaden og én til en central carportfordeler med plads til fire transformere. De tre almindelige Easy-Line-guirlandekæder bruger deres egne tilledninger; 46702 er kun til Connect. Den gamle kabelrække må ikke tilsluttes før faglig sikkerhedskontrol; alternativt etableres sikker erstatning. Fordeler, jordoverførsel, IP, RCD og faktiske kabellængder er ikke endeligt godkendt.
