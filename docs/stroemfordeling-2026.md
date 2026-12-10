# Strømfordeling og kabelplan, julelys 2026

**Opdateret 10.12.2026:** Sirius er modtaget 08.12.2026; NOUS A6Z er modtaget. To-vejs hovedfordeler er ikke bestilt; behov og model afklares ved fysisk kontrol. Den bestilte seksvejs fordeler er tiltænkt carportens fire transformere, men transformernes fysiske pasform er bekræftet; IP i samlet tilstand, jord, RCD og gammel kabelrække er ikke godkendt. Beskyttelsesboks er ikke bestilt. Endelig montage og HA-automationstest afventer. Goobay 5 m Schuko kabel og 10 mm clips er modtaget 07.12.2026. Købsstatus er adskilt fra sikkerhedsgodkendelse.

**Status: fælles tænd/sluk med ét smart-stik er valgt som design 23.11.2026, betinget af sikkerhedskontrol. Den gamle kabelføring er IKKE godkendt til brug endnu.**
Udtag og kabler er vurderet ud fra fotos, ikke fysisk/el-teknisk inspiceret. Offentligt repository: ingen præcis placering, ledningsdiagram over husets faste installation eller personfølsomme oplysninger.

<a id="faelles-forsyning"></a>

## Besluttet design 23.11.2026: Fælles forsyning med ét smart-stik, efter sikkerhedskontrol

Ejeren har besluttet at **genbruge den eksisterende forlængerledningsrække**, hvis den kan anvendes sikkert. Ejeren har fotograferet en **eksisterende almindelig udendørs vægstikkontakt**, en separat **løs stikprop til den ældre kabelføring**, og flere kabel-/stikdele fastgjort langs udhænget. Ejeren oplyser, at når den løse stikprop tilsluttes, forsynes række af udtag langs huset. Fotografier er **ikke** uploadet i det offentlige repository.

### Primær kandidat, hvis den eksisterende kabelrække godkendes

```mermaid
flowchart TD
  A[Eksisterende udendørs vægudtag] --> B[ET udendørs Zigbee smart-stik]
  B --> P[Egnet udendørs hovedfordeler]
  P --> C[Eksisterende kabelrækkes forsyningsstik]
  C --> D[Udtag langs udhæng]
  D --> E[Facade med 15 m istaplys via 46700 og 46702]
  P --> F[Central carportfordeler til fire lysforsyninger]
  HA[Home Assistant Zigbee2MQTT] -. tænd/sluk samlet .-> B
```

**Kameraet forsynes med PoE via separat LAN-forbindelse og er **ikke** tilsluttet denne forsyningsrække. Der er ifølge ejeren udelukkende tilsluttet forlængerledninger til den omtalte fødeprop.**

**Kritisk betingelse:** Alle valgte lysforsyninger skal i praksis være tilsluttet **bag det samme forsyningsstik**. Ejeren har bekræftet, at begge udtag under udhænget forsynes via vægudtaget ved indgangen; faktiske endepunkter og sikkerhed skal fortsat kontrolleres. Smart-stikket afbryder kun den del af nettet, som er tilsluttet *efter* det.

Konsekvens: Én HA-enhed styrer alt samtidig. Zonerne A og B er stadig **fysiske dekorationsområder**, men ikke uafhængige HA-zoner i denne variant. Fremtidige år kan flere individuelle smart-stik placeres downstream, hvis de er elektrisk og miljømæssigt egnede. **Alternativet med to smart-stik forbliver et dokumenteret fallback**, men er ikke længere førstevalget.

### Fotoobservationer og kritisk sikkerhedstjek

- Ejeren har afklaret, at kameraet får strøm via PoE/LAN, uafhængigt af den gamle kabelrække. Der kan stadig være ukendte forbrugere, hvis kablernes endepunkter ikke er kontrolleret, men kameraet skal ikke regnes med.
- Første udendørs vægudtag **ser ud til** at være dansk Type K med jord. Kan ikke fastslås sikkert alene fra billedet, at jordlederen er tilsluttet og virksom.
- Den løse stikprop ser ud til at have **to ben** og tilhører efter oplysning den eksisterende forsyning. Undersøg om beskyttelsesjord overhovedet føres med videre, hvis der er klasse I-udstyr nedstrøms.
- Under udhænget ses en **ældre to-hullet stikdåse**, synlige kabler og snavs/spindelvæv. Fotos dokumenterer **ikke** kapslingsklasse, udendørs egnethed, kabeltype, tilstand eller korrekt montering.
- En række forlængerledninger, der har siddet permanent under udhænget, er **ikke automatisk** en godkendt fast installation. Sikkerhedsstyrelsen beskriver midlertidige udendørs ledninger, som skal fjernes igen, når de ikke er i brug. Hvis kæden er tænkt som fast permanent fordeling, bør en autoriseret elinstallatør vurdere/opgradere den.
- Kontroller tilstanden **med strømmen afbrudt** for slid, revner, fugt, løse forbindelser, mærkning for udendørs brug og mærkestrøm. Lad være med at tilslutte gammel strømfordeling, indtil tilstanden er afklaret.
- IP44 på selve Zigbee-smart-stikket **garanterer ikke**, at kombinationen vægudtag + adapter + smart-stik + gammel stikprop er beskyttet mod slagregn/fugt med låg åbent.
- NOUS A6Z er Type F/Schuko. Ved Type K/dansk jord skal en egnet, godkendt løsning overføre eventuel beskyttelsesjord **hele vejen**; kontrol udføres som led i gennemgangen.
- RCD/HPFI, kabeltværsnit, sammenkoblede forlængerledninger, samlet mærkestrøm, mekanisk fastgørelse og faktisk belastning skal vurderes.

**Anbefalet rækkefølge:** (1) afklar om alle udendørs stik går gennem én løs fødeprop, (2) få eksisterende kabelkæde og udtag vurderet og om nødvendigt udskiftet før brug, (3) vælg én IP-egnet smart-plug-løsning der faktisk passer til udtaget og den beskyttede placering, (4) kontrollér hvor Sirius-kæderne fysisk når med 5 m tilledninger, (5) lav indkøb.

**Dokumentation/kilder:**
- Sikkerhedsstyrelsen, udendørs el og midlertidig ledning: https://www.sik.dk/privat/gor-det-sikkert/el/gor-det-selv/udendors-el
- Sikkerhedsstyrelsen, udendørs forlængerledninger, RCD og risiko: https://www.sik.dk/privat/goer-det-sikkert/el/brug-elprodukter-sikkert/undgaa-elulykker-sikker-brug-elektriske-haveredskaber
- Sikkerhedsstyrelsen, overførsel af jord mellem danske udtag og sidejord: https://www.sik.dk/privat/gor-det-sikkert/el/brug-elprodukter-sikkert/hvilke-elprodukter-ma-du-selv-slutte-eller-koble
- NOUS A6Z Zigbee2MQTT: https://www.zigbee2mqtt.io/devices/A6Z.html

**Status: Eksisterende strømfordeling er ikke godkendt til brug; seksvejs fordeler og 5 m kabel er modtaget, men ikke godkendt til brug. NOUS A6Z er modtaget, men ingen verificering af eksisterende elanlægs sikkerhed er foretaget af elektriker.**


## Alternativ/fallback: 2 separate HA-zoner (tidligere dispositionsplan)

```mermaid
flowchart TD
  HA[Home Assistant via Zigbee2MQTT] -. trådløs styring .-> ZA[Zigbee-stik A, udendørs]
  HA -. trådløs styring .-> ZB[Zigbee-stik B, udendørs]
  EA[Eksisterende udendørs udtag under tagrenden] --> ZA
  ZA --> TA[Connect startpakke 46700]
  TA --> LA[3 x 46517 istapmoduler a 5 m = 15 m]
  EB[Eksisterende udendørs udtag ved hoveddør i carport] --> ZB
  ZB --> FD[Kontrolleret udendørs 4-vejs strømfordeling]
  FD --> TF[46700 til 46517: forkant 3,90-3,95 m med 5 m lys]
  FD --> TL[Sirius transformer 2: venstre granguirlande ved murstensvæg 2,80 m]
  FD --> TR[Sirius transformer 3: højre granguirlande ved murværk 2,20 m]
  FD --> TD[Sirius transformer 4: dør udvendigt forløb 5,50 m]
```

Det er et **logisk diagram**. Placering, strømforsyning og kabler skal godkendes efter fysisk kontrol. 230V-delen samles helst nær det eksisterende udtag i den bedst mulige, producentgodkendte beskyttelse. Fra hver transformer føres lavvoltsledningen til starten af sin lyskæde.

## Seneste præcisering af strømvejen

Der er ét selvstændigt udendørs vægudtag ved indgangen, og to udtag under tagudhænget forsynes fra dette via den gamle kabelrække. Udtagene ligger cirka en tredjedel inde fra hver ende af tagrenden, dvs. cirka 5 m vandret til nærmeste ende. Én original Sirius Connect-forlænger 46702 på 5 m til 49 kr. tilføjes til facaden, så den planlagte tilledning bliver 10 m. Den faktiske kabelvej kontrolleres ved montage. Efter NOUS A6Z planlægges egnet udendørs fordeling med én gren til facaden og én til en central carportfordeler med plads til fire transformere. De tre almindelige Easy-Line-guirlandekæder bruger deres egne tilledninger; 46702 er kun til Connect. Den gamle kabelrække må ikke tilsluttes før faglig sikkerhedskontrol; alternativt etableres sikker erstatning. Fordeler, jordoverførsel, IP, RCD og faktiske kabellængder er ikke endeligt godkendt.

## Gældende lysforsyninger og tilledninger

| System | 2026-anvendelse | Transformer | Forventet medfølgende tilledning |
| --- | --- | --- | --- |
| 3 x Connect Istapper 46517, 5 m/200 LED | 15 m tagrende, 600 LED | 1 x 46700 | 5 m fra startpakke + 5 m original 46702 |
| 1 x Connect Istapper 46517, 5 m/200 LED | 3,90-3,95 m carportforkant | 1 x 46700 | 5 m fra startpakke |
| 2 x Easy-Line 46411, 7,9 m/80 LED | Lodrette murværkssider 2,80 m og 2,20 m | Egen transformer pr. kæde | 5 m pr. kæde |
| 1 x Easy-Line 46419, 11,9 m/120 LED | Hoveddør, udvendig monteringslinje 5,50 m | Egen transformer | 5 m |

Varenumre, tilledninger og alle mærkedata kontrolleres mod vejledning/typeskilt ved modtagelse. Tidligere Top-Line-forsyning og almindelig Easy-Line Istapper 46430 udgår. De almindelige Easy-Line 46411/46419 kan ikke antages at bruge Connect-kabler eller strømforsyninger; brug kun dokumenteret kompatible dele.

**Fem transformere i alt, fire i carport/hoveddør.** 1.080 LED er en optælling, ikke en effektmåling. Den tidligere beregning på 38,4 W er ikke gældende for denne kurv; samlet netforbrug og dimensioneringsgrundlag afventer typeskilte, vejledninger og kontrol af den faktiske installation. Jord, vandbeskyttelse, varme og fysisk plads til alle transformere er fortsat uafklaret.

Carportforkantens **1,05-1,10 m overskud føres langs sidetagrenden** uden afkortning; ejeren har bekræftet placeringen. Begge lodrette sider er murværk, kun øverst er træ. Granguirlander er bekræftet købt 04.12.2026; thansen var valgt som forhandler. Antal, varenummer, længde og faktisk pris er endnu ikke bekræftet. Dette ændrer ikke behovet for fire separate carportforsyninger.

### Kabelrutetjek før indkøb

Mål den **faktiske kabelvej** langs væg, hjørne og loft fra den påtænkte transformerplacering, ikke luftlinjen. Første lysdiode skal kunne nås uden stramning; 10 m planlagt til facade, 5 m til øvrige forløb.

| Strækning fra mulig 4-vejs fordeling ved hoveddøren | Tilgængeligt ud fra produktspecifikation | Opmåling | Resultat |
| --- | ---: | --- | --- |
| Til start på carportens forkant | 5,0 m | AFVENTER | AFVENTER |
| Til start på venstre granguirlande | 5,0 m | AFVENTER | AFVENTER |
| Til start på højre granguirlande | 5,0 m | AFVENTER | AFVENTER |
| Til start på hoveddørens guirlande | 5,0 m | AFVENTER | AFVENTER |
| Under tagrenden: strømudtag til start på facadens Connect-istapper | 10,0 m med 46702 | Ca. 5 m vandret, faktisk rute afventer | Forlænger valgt |

Hvis en rute overstiger 5 m, må der **ikke** bare sættes en tilfældig 31V-forlænger på. Muligheder: Flyt fordelingen på egnet måde, vælg et alternativt kædesystem med dokumenteret kompatibel forlængelse, eller vælg et godkendt udendørs 230V-kabel til en egnet anden placering. Kablets længde kan ikke fastlægges fra facadefotos alene.

## Produkter til fordeling og deres begrænsninger

### Kandidat 1: Goobay udendørs stikdåse med 4 Type-F-udtag

- Udendørs IP44-model med fire udtag og låg. Pris observeret **111 kr.** hos avXperten 21.11.2026 (tidligere shortlist satte 149 kr.).
- **Ikke godkendt til køb endnu:** Kontroller om alle fire Sirius-transformere fysisk kan være isat samtidig **uden at spænde imod dæksler/låg**, og om IP44 gælder med alle stik tilsluttet i den ønskede orientering.
- Kontroller at modellen kan fastgøres lovligt og stabilt på det ønskede sted. Den fundne Goobay-model er primært en havefordeler med jordspyd og 2 m tilledning, **ikke uden videre en vægmonteret boks**.

Link: https://www.avxperten.dk/udendoers-stikdaase/udendoers-stikdaase-4-udtag-ip44-goobay.asp

### Kandidat 2: Udendørs beskyttelsesboks

- **Elworks 9051919**, IP54, **32,5 x 21 x 11,5 cm**, 5 kabelindgange, ca. **78 kr.** ved jem & fix. Egnet i princippet til stikdåser og transformere.
- **Afgørende forbehold:** IP54 gælder kun ved korrekt lukket låg, intakte pakninger, kabeludgange ikke vendt opad og **kabeldiametre mellem 6,9 og 10,5 mm**. Vi kender ikke diameteren på Sirius' lavvoltsledninger. **Boksen må ikke beskrives som IP54 efter samling, før diametre og pakninger er verificeret**.
- Alternativ **E-line 8181007**, IP54, ca. 34 x 23 x 13 cm, **125 kr.** hos LavprisEL, kabelindgange til **6-9 mm** ledninger. Samme begrænsning og pladscheck.
- Udendørs bokse må ikke lukkes omkring udstyr på en måde, der er i strid med producentens varme-, placering- eller fugtanvisninger.

Links:
- https://www.jemogfix.dk/samleboks-til-udendoers-elartikler-elworks/2115/9051919/
- https://www.lavprisel.dk/e-line-udendoers-kabelboks-1078090

**Konklusion:** En IP44-fordeler under tilstrækkelig overdækning kan være en god løsning, hvis producentens samlede IP- og monteringsbetingelser opfyldes. En ekstra boks er en **mulig** forbedring, ikke automatisk nødvendig og ikke automatisk sikker. Fire store transformere + kabelgennemføringer skal prøvemonteres.

## Zigbee-stik, jord og udendørs forhold

- NOUS A6Z er dokumenteret understøttet i Zigbee2MQTT og IP44-klassificeret. Produktet bruger **Type F/Schuko**; det siger **ikke** noget om, hvilken type de to eksisterende udendørs udtag har.
- Ved dansk Type K-stikkontakt skal jordforbindelsen gennem hele kæden kontrolleres; en Schuko-stikprop får **ikke automatisk virksom jord** i dansk jordkontakt. Hvis klasse I-udstyr tilsluttes, kræves korrekt jordforbindelse. Brug kun godkendt og egnet løsning, som bevarer både jord og udendørs beskyttelse. Ved usikkerhed: autoriseret elinstallatør.
- Smart-stikkets IP44 skal også vurderes **mens det sidder i det faktiske vægudtag**, herunder evt. klaplåg, plads og afløbsretning.
- Test udendørs Zigbee-rækkevidde efter parring. På NOUS A6Z kan genstartstilstand via Zigbee2MQTT sættes til `off`, `on` eller `restore`; start med `off` som et forsigtigt valg og test kalender-automatisering.
- Kontroller, at strømudtagene er beregnet til udendørs anvendelse og egnet fejlstrømsbeskyttelse. Brug kun udendørsegnede forlængerledninger; ingen klemning ved døre, hjulpassage eller på offentlig gangvej.
- Der ændres **ikke** i faste elinstallationer som gør-det-selv-arbejde.

### Kilder (kontrolleret 21.11.2026)

- https://www.sik.dk/privat/gor-det-sikkert/el/gor-det-selv/udendors-el
- https://www.sik.dk/privat/goer-det-sikkert/el/brug-elprodukter-sikkert/hvilke-elprodukter-ma-du-selv-slutte-eller-koble
- https://www.sirius.dk/produkter/lysk%C3%A6der--forl%C3%A6ngere-/easy-line/easy-line-40-led--3-9m--varm-hvid
- https://www.sirius.dk/produkter/lysk%C3%A6der--forl%C3%A6ngere-/easy-line/easy-line-80-led--7-9m--varm-hvid
- https://www.sirius.dk/produkter/top-line-energy-iskrystal-starts%C3%A6t-100-led--2-5-m
- https://www.zigbee2mqtt.io/devices/A6Z.html
- https://www.avxperten.dk/udendoers-stikdaase/udendoers-stikdaase-4-udtag-ip44-goobay.asp
- https://www.jemogfix.dk/samleboks-til-udendoers-elartikler-elworks/2115/9051919/
- https://www.lavprisel.dk/e-line-udendoers-kabelboks-1078090

## Beslutning og næste praktiske kontrol

**Dispositionsvalg:** Ét fælles NOUS A6Z er valgt og modtaget. En egnet fordeling til fire carport-transformere er fortsat nødvendig, **men den konkrete stikdåse/boks er IKKE godkendt**. Diagrammet med to HA-zoner ovenfor er alene fallback. Valg af forsyningskabel og endelig pris afventer disse kontrolpunkter:

- [ ] Et billede af **selve hvert udendørs strømudtag**, så stiktype, klaplåg og plads kan vurderes.
- [ ] Mål kabelføringsveje fra det foreslåede samlepunkt til hver kædes start (fem ruter ovenfor).
- [x] Transformerne passer fysisk i valgt stikdåse (ejer 10.12); låg og samlet IP-beskyttelse afventer kontrol.
- [ ] Bekræft korrekt jordforbindelse og IP med alting samlet.
- [ ] Godkend sikker placering, varmeforhold, ophæng og evt. kabelboksens pakninger.
- [ ] Revider budget og produktliste, når kabelbehov er kendt.

**NOUS A6Z er modtaget 05.12.2026; Sirius er modtaget 08.12.2026. Seksvejs fordeler og 5 m kabel er modtaget; hovedfordeler og boks er ikke bestilt. Ingen installation eller sikkerhedsgodkendelse er bekræftet udført.**

## Kontrol af eksisterende IKEA-smart-stik, 23.11.2026

Det er via tilsluttet Home Assistant konstateret, at der findes **fem IKEA TRETAKT** Zigbee-stik (`Lys_jul_hjerter`, `Lys_jul_pakker`, `Lys_jul_snefnug`, `Lys_jul_tree1`, `pool_pumpe`). Ejeren oplyser desuden, at der ligger et ekstra ubrugt eksemplar.

**Konklusion: IKEA TRETAKT må ikke bruges direkte i den åbne carport.** Producenten kræver **indendørs, tørre omgivelser**, driftstemperatur **0-35 °C**, og at produktet ikke udsættes for fugt. En overdækket carport er ikke et frostfrit tørt indendørsrum; en tilfældig plastkasse ophæver ikke fabrikantens krav. Producenten advarer også mod at tildække det under brug. Smart-stikkets 3680 W-mærkning ændrer ikke dette.

Valgt design fastholdes: **ét udendørsgodkendt Zigbee-stik** foran sikkerhedskontrolleret fælles forsyning. Alternativt kan eksisterende TRETAKT bruges i et **reelt tørt, frostfrit indendørsrum** med korrekt og sikker udendørs fremføring, hvis den løsning er praktisk. Begge scenarier kræver kontrol af jordoverførsel, danske stik, IP med tilsluttet stik, RCD/HPFI og de ældre kabler.

Producentens kilder:
- https://www.ikea.com/dk/da/manuals/tretakt-stikprop-smart__AA-2396101-2-2.pdf (dansk side 17-18)
- https://www.ikea.com/dk/da/p/tretakt-stikprop-smart-80540349/

## Bestilt fordeler 04.12.2026

AV-Cables: sort 6-udtags IP44, 3 m, 159 kr. + 49 kr. fragt. Til carporten betinget af prøve med fire transformere. To-vejs hovedfordeler afventer. Ingen automatisk godkendelse af jord eller IP ved sammenkobling.

## Mulig forenkling

Mulig forenkling (05.12.2026, ikke godkendt): Brug den bestilte seksvejs fordeler som fælles fordeler efter NOUS, med fire carporttransformere og den eksisterende kabelrækkes fødeprop i femte udtag, hvis placering, rækkevidde, fysisk plads og producentens anvisninger tillader det. Eksisterende kabelrække må ikke tilsluttes før faglig sikkerhedskontrol; jord, IP i samlet tilstand og RCD skal være afklaret. Separat tovejs fordeler købes kun hvis nødvendig.

## Kontrol 10.12.2026

Status 10.12.2026 ifølge ejer: NOUS A6Z er parret med Zigbee2MQTT, udendørs rækkevidde er tilfredsstillende, og transformerne passer fysisk i den modtagne seksvejs fordeler. Endeligt entity-id, automationsintegration, plads og rækkevidde for den gamle kabelrækkes fødeprop samt jord, IP i samlet tilstand og RCD afventer. Ingen el-sikkerhedsgodkendelse følger af pasformstesten.
