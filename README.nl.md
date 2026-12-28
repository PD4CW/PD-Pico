[English](README.md) · **Nederlands** · [Deutsch](README.de.md)

# PD-Pico v1: een WSPR-picoballontracker op zonne-energie, met GPS

Een klein, zelf ontworpen bordje dat **WSPR op 20 m** uitzendt met een **GPS**-positie, en alleen draait op zes kleine zonnecellen. Met cellen, antennes en ophanging weegt de hele lading **4,78 g** (4,49 g met de dunste antennedraad). Het is gemaakt om maandenlang op ongeveer 14 km hoogte rond de wereld te zweven en door duizenden WSPR-ontvangers wereldwijd gehoord te worden.

<img src="docs/hero.jpg" alt="PD-Pico v1, driehoek van zonnecellen onder 20 graden" width="720">

## Wat het doet
- **WSPR op 20 m**, wereldwijd te horen via de ionosfeer: een gewoon bericht (roepnaam, locator, vermogen) plus telemetrie in U4B- en Traquito-stijl (positie tot ongeveer 3 km, hoogte, temperatuur, spanning, snelheid).
- **GPS** voor positie, hoogte en exacte tijd. GPS en zenden gebeuren nooit tegelijk, zodat de piekbelasting laag blijft.
- **Geen accu**: het draait rechtstreeks op de zonnecellen en start bij zonsopkomst.
- **Meer zon, meer vermogen**: normaal ongeveer 10 mW uitgestraald. Leveren de cellen meer, dan gaat de zendspanning omhoog, en in volle zon kan het naar een brugstand met tot ongeveer 60 mW.
- **Frequentiedrift wordt gemeten, niet geschat**: het kristal zit tegen een temperatuursensor, het bordje leert zijn kristalkromme uit GPS-fixes en stelt de frequentie elke seconde bij.

## Het ontwerp in het kort
| | |
|---|---|
| Hoofdprint | 4 lagen, 0,8 mm, een zeshoek van ongeveer 28 mm; alle onderdelen aan één kant, volledig bestukt door de printfabriek |
| Brein | een zuinige 32-bit microcontroller op een eigen 1,8 V-regelaar; het kristal en de interne PLL maken het 20 m-signaal rechtstreeks, zonder aparte synthesizerchip |
| Afstemmen | twee varicaps aan het kristal, een kleine seriespoel en een ladingpomp op het bordje die de stemspanning bijna verdubbelt, zodat ook een koud kristal nog in zijn eigen WSPR-plek valt |
| Zender | een kleine dubbele buffer op een regelbare spanning uit een boostconverter; voedt een in het midden gevoede halvegolfdipool (2 × 5,16 m) |
| Mast ("pen") | uit hetzelfde paneel gezaagd en rechtop door het midden van het bordje gestoken; draagt de GPS-T-dipool (2 × 46 mm), het bovenste 20 m-been en het ophangoog |
| Zonnecellen | 6 cellen van 20 × 19,5 mm, 2 in serie per string, 3 strings parallel |
| Twee vormen, één print | **driehoek**: drie vlakken van twee cellen, 20° schuin, rond het bordje (de hoofdversie); **plat**: drie armen van twee cellen op dunne, stijve draagdraden |
| Programmeren | een afbreekstrip met een pinheader en niveau-omzetters, plus zes testpads die na de bouw bereikbaar blijven |

## Van paneel naar ballonlading
De printfabriek levert één paneel: de zeshoek, de mast ernaast en de programmeerstrip. Na het programmeren wordt de strip afgebroken en vlak gevijld, de mast afgezaagd en rechtop door het bordje gestoken, en daarna worden de cellen erop gesoldeerd.

| | |
|---|---|
| <img src="docs/panel-top.jpg" alt="Paneel zoals geleverd, onderdelenkant" height="330"> | <img src="docs/panel-bottom.jpg" alt="Paneel zoals geleverd, celkant" height="330"> |
| Het paneel zoals het van de printfabriek komt: zeshoek, mast en programmeerstrip | Celkant van het paneel, met de gelabelde programmeerheader |

## Waarom een schuine driehoek?
WSPR wordt gepland op de **slechtste draaistand** van de lading ten opzichte van de zon. Een plat paneel levert bij lage zon bijna niets. Een driehoek van drie vlakken onder 20° heeft altijd één of twee vlakken naar de zon. Met een zonnemodel over een heel jaar rond de wereld heeft de driehoek **ongeveer 6-12 stille dagen per jaar**, de platte variant ongeveer 39-48. De platte versie blijft een optie, en dezelfde print draagt beide.

<img src="docs/plat.jpg" alt="Platte variant met drie armen" width="720">

## De techniek erachter
- **Energie**: zonnemodel per seizoen en breedtegraad, met het echte I-V-gedrag van de cellen, het donkere vlak dat een beetje stroom teruglekt, en de GPS-fix als poort (geen tijd, geen WSPR). Typisch verbruik van het hele bordje: rust 2,3-2,5 mW, GPS-fix ongeveer 27 mW, zenden 24-26 mW.
- **Kou**: op 13-15 km is de lucht ongeveer −50 tot −68 °C. We combineerden bijna 400.000 radiosondemetingen met ruim 300.000 temperatuurmetingen van vliegende WSPR-ballonnen, uitgesplitst naar zonnestand en met of zonder accu. Kleine zonnebordjes zijn ongeveer 20-40 °C warmer dan de lucht, en het koudste moment is de eerste ochtendzon, precies wanneer het bordje opstart.
- **Frequentie**: het kristal wordt met een timer tegen de GPS-PPS geijkt (beter dan 0,01 ppm in 10-30 s), de drift wordt per bordje geleerd, en het varicappaar trekt de frequentie over een ruim venster. Met de ladingpomp haalt ongeveer 99 % van de bordjes tot −50 °C kristaltemperatuur nog zijn eigen WSPR-plek; lukt dat niet, dan wordt dat slot gewoon overgeslagen.
- **Gesimuleerd vóór het bestellen**: een circuitsimulatie liet zien dat de seriespoel samen met de eigen capaciteit van het kristal een parasitaire trilling rond 60 MHz kon geven in plaats van het kristal. Een kleine dempweerstand over de spoel haalt die met ruime marge weg, zonder afstembereik te verliezen. Ook de ladingpomp is over de temperatuur gesimuleerd.
- **RF-layout**: een ononderbroken massavlak op binnenlaag 1 onder alles. De GPS-aanvoer is een 50 Ω-coplanaire lijn boven dat massavlak met een viahek, op het bordje en op de mast, en de 20 m-aanvoer loopt symmetrisch vanaf de buffer. Het gebied rond het kristal blijft vrij van andere sporen en is met massa afgeschermd, onder de GPS-module ligt niets, en de klokharmonischen blijven uit de GPS-L1-band.
- **Veilig bij wegzakkende spanning**: langzaam opkomende of verdwijnende zon kan niets beschadigen; firmwareregels vangen elk geval van lage spanning op.
- **Draagdraden** (platte variant): drie stijve fosforbronzen draden per arm dragen de cellen en doen de bedrading. Elke cel is maar aan één rand gesoldeerd, zodat de kou geen spanning kan opbouwen, en Kapton isoleert de draden van de geleidende celachterkanten.
- **Controles**: elke printwijziging wordt in KiCad zelf gecontroleerd (ontwerpregels met alle ernsten, schema tegen print, geen via in een pad, geen losse massa-eilandjes), en de RF-lijnen worden na elke wijziging spoor voor spoor met de vorige versie vergeleken.

## Galerij
| | |
|---|---|
| <img src="docs/system-antennas.jpg" alt="Hele systeem met antennes" height="460"> | <img src="docs/plat-carrier-wires.jpg" alt="Platte variant, cellen doorzichtig" height="300"> |
| Hele systeem: ophangoog, bovenste 20 m-been langs de lijn, GPS-T-dipool, onderste 20 m-been (lange draden ingekort in het beeld) | Platte variant met doorzichtige cellen: drie draagdraden per arm, Kapton-hulzen en de vier soldeerpunten bij de spleet |
| <img src="docs/board-top.jpg" alt="Bordje, onderdelenkant" height="330"> | <img src="docs/board-bottom.jpg" alt="Bordje, celkant" height="330"> |
| Onderdelenkant (vliegt naar beneden, in de schaduw) | Celkant met de pads voor beide vormen en de testpads |
| <img src="docs/joint-triangle.jpg" alt="Driehoek, cellen aan de printrand" height="300"> | <img src="docs/joint-flat.jpg" alt="Platte variant, soldeerpunten bij de spleet" height="300"> |
| Driehoek: boven- en ondercel komen samen aan de printrand; het busbar-uiteinde is op de pad vóór de cel gesoldeerd | Plat: de vier soldeerpunten van één arm zitten samen bij de spleet tussen de twee cellen |

## Stand (december 2026)
Het gebied rond de microcontroller en het kristal is opnieuw ingedeeld om de ladingpomp voor het afstemmen toe te voegen. De print doorstaat alle ontwerpregelcontroles, het schema klopt met de print, en de RF-lijnen zijn ongewijzigd ten opzichte van de nagekeken versie. De nieuwe delen van de schakeling zijn gesimuleerd. Vóór het bestellen volgt nog een laatste ronde extra controles. Er is nog niets gebouwd of gevlogen. Zodra het vliegt, verschijnt het in de WSPR-database onder **PD4CW**.

---
*Persoonlijk project van PD4CW. De afbeeldingen zijn renders van het ontwerp.*

© 2026 PD4CW. Alle rechten voorbehouden. Het ontwerp, de renders en de teksten mogen niet zonder schriftelijke toestemming worden gekopieerd, verveelvoudigd of gebruikt.
