[English](README.md) · [Nederlands](README.nl.md) · **Deutsch**

# PD-Pico v1: ein solarbetriebener WSPR-Picoballon-Tracker mit GPS

Ein kleiner, selbst entworfener Tracker, der **WSPR auf 20 m** mit **GPS**-Position sendet und nur von sechs kleinen Solarzellen versorgt wird. Mit Zellen, Antennen und Aufhängung wiegt die ganze Nutzlast **4,78 g** (4,49 g mit dem dünnsten Antennendraht). Er soll monatelang in etwa 14 km Höhe um die Welt schweben und von Tausenden WSPR-Empfängern weltweit gehört werden.

<img src="docs/hero.jpg" alt="PD-Pico v1, Dreieck aus Solarzellen unter 20 Grad" width="720">

## Was er macht
- **WSPR auf 20 m**, weltweit über die Ionosphäre zu hören: eine normale Meldung (Rufzeichen, Locator, Leistung) plus Telemetrie im U4B- und Traquito-Stil (Position auf etwa 3 km, Höhe, Temperatur, Spannung, Geschwindigkeit).
- **GPS** für Position, Höhe und genaue Zeit. GPS und Senden laufen nie gleichzeitig, deshalb bleibt die Spitzenlast niedrig.
- **Kein Akku**: er läuft direkt von den Solarzellen und startet bei Sonnenaufgang.
- **Mehr Sonne, mehr Leistung**: normalerweise etwa 10 mW abgestrahlt. Liefern die Zellen mehr, wird die Senderspannung angehoben, und in voller Sonne kann er in einen Brückenmodus mit bis zu etwa 60 mW wechseln.
- **Frequenzdrift wird gemessen, nicht geschätzt**: der Quarz sitzt an einem Temperatursensor, der Tracker lernt seine Quarzkurve aus GPS-Fixes und korrigiert die Frequenz jede Sekunde.

## Das Design in Kürze
| | |
|---|---|
| Hauptplatine | 4 Lagen, 0,8 mm, ein Sechseck von etwa 28 mm; alle Bauteile auf einer Seite, vom Platinenhersteller komplett bestückt |
| Gehirn | ein sparsamer 32-Bit-Mikrocontroller an einem eigenen 1,8-V-Regler; sein Quarz und die interne PLL erzeugen das 20-m-Signal direkt, ohne separaten Synthesizer-Chip |
| Abstimmung | zwei Varicaps am Quarz, eine kleine Serienspule und eine Ladungspumpe auf der Platine, die die Abstimmspannung fast verdoppelt, damit auch ein kalter Quarz noch seinen eigenen WSPR-Platz erreicht |
| Sender | ein kleiner Doppelpuffer an einer einstellbaren Spannung aus einem Aufwärtswandler; speist einen mittengespeisten Halbwellendipol (2 × 5,16 m) |
| Mast ("Pen") | aus demselben Nutzen gesägt und senkrecht durch die Mitte der Platine gesteckt; trägt den GPS-T-Dipol (2 × 46 mm), den oberen 20-m-Schenkel und die Aufhängeöse |
| Solarzellen | 6 Zellen von 20 × 19,5 mm, 2 in Reihe pro String, 3 Strings parallel |
| Zwei Formen, eine Platine | **Dreieck**: drei Flächen aus je zwei Zellen, 20° geneigt, um die Platine (die Hauptversion); **flach**: drei Arme aus je zwei Zellen auf dünnen, steifen Trägerdrähten |
| Programmieren | ein abbrechbarer Streifen mit Stiftleiste und Pegelwandlern, plus sechs Testpads, die nach dem Aufbau erreichbar bleiben |

## Vom Nutzen zur Nutzlast
Der Platinenhersteller liefert einen Nutzen: das Sechseck, daneben den Mast und den Programmierstreifen. Nach dem Programmieren wird der Streifen abgebrochen und bündig gefeilt, der Mast abgesägt und senkrecht durch die Platine gesteckt, und dann werden die Zellen aufgelötet.

| | |
|---|---|
| <img src="docs/panel-top.jpg" alt="Nutzen wie geliefert, Bauteilseite" height="330"> | <img src="docs/panel-bottom.jpg" alt="Nutzen wie geliefert, Zellenseite" height="330"> |
| Der Nutzen, wie er vom Hersteller kommt: Sechseck, Mast und Programmierstreifen | Zellenseite des Nutzens mit der beschrifteten Programmierleiste |

## Warum ein geneigtes Dreieck?
WSPR wird für die **ungünstigste Drehlage** der Nutzlast zur Sonne geplant. Ein flaches Panel liefert bei tiefer Sonne fast nichts. Ein Dreieck aus drei Flächen unter 20° hat immer eine oder zwei Flächen zur Sonne. Mit einem Sonnenmodell über ein ganzes Jahr rund um die Welt hat das Dreieck **etwa 6-12 stille Tage pro Jahr**, die flache Variante etwa 39-48. Die flache Version bleibt eine Option, und dieselbe Platine trägt beide.

<img src="docs/plat.jpg" alt="Flache Variante mit drei Armen" width="720">

## Die Technik dahinter
- **Energie**: Sonnenmodell pro Jahreszeit und Breitengrad, mit dem echten I-V-Verhalten der Zellen, der dunklen Fläche, die etwas Strom zurückfließen lässt, und dem GPS-Fix als Tor (keine Zeit, kein WSPR). Typischer Verbrauch der ganzen Platine: Ruhe 2,3-2,5 mW, GPS-Fix etwa 27 mW, Senden 24-26 mW.
- **Kälte**: in 13-15 km Höhe hat die Luft etwa −50 bis −68 °C. Wir haben fast 400.000 Radiosondenaufstiege mit über 300.000 Temperaturmessungen fliegender WSPR-Ballons kombiniert, aufgeteilt nach Sonnenstand und mit oder ohne Akku. Kleine Solarplatinen sind etwa 20-40 °C wärmer als die Luft, und der kälteste Moment ist die erste Morgensonne, genau wenn die Platine aufwacht.
- **Frequenz**: der Quarz wird per Timer-Capture gegen den GPS-PPS kalibriert (besser als 0,01 ppm in 10-30 s), seine Drift wird pro Platine gelernt, und das Varicap-Paar zieht die Frequenz über ein weites Fenster. Mit der Ladungspumpe erreichen etwa 99 % der Platinen bis −50 °C Quarztemperatur noch ihren eigenen WSPR-Platz; sonst wird dieser Slot einfach übersprungen.
- **Vor der Bestellung simuliert**: eine Schaltungssimulation zeigte, dass die Serienspule zusammen mit der Eigenkapazität des Quarzes statt des Quarzes eine parasitäre Schwingung bei etwa 60 MHz anregen konnte. Ein kleiner Dämpfungswiderstand über der Spule beseitigt sie mit großem Abstand, ohne Abstimmbereich zu verlieren. Auch die Ladungspumpe wurde über die Temperatur simuliert.
- **HF-Layout**: eine durchgehende Massefläche auf Innenlage 1 unter allem. Die GPS-Zuleitung ist eine 50-Ω-Koplanarleitung über dieser Massefläche mit Via-Zaun, auf der Platine und auf dem Mast, und die 20-m-Zuleitung läuft symmetrisch vom Puffer. Die Umgebung des Quarzes bleibt frei von anderen Leiterbahnen und ist mit Masse geschirmt, unter dem GPS-Modul liegt nichts, und die Taktoberwellen bleiben aus dem GPS-L1-Band.
- **Unterspannungssicher**: langsam auf- oder untergehende Sonne kann nichts beschädigen; Firmware-Regeln behandeln jeden Fall niedriger Spannung.
- **Trägerdrähte** (flache Variante): drei steife Phosphorbronzedrähte pro Arm tragen die Zellen und übernehmen die Verdrahtung. Jede Zelle ist nur an einer Kante gelötet, damit die Kälte keine Spannung aufbauen kann, und Kapton isoliert die Drähte von den leitfähigen Zellrückseiten.
- **Prüfungen**: jede Platinenänderung wird in KiCad selbst geprüft (Design-Rule-Check mit allen Schweregraden, Schaltplan gegen Layout, kein Via im Pad, keine Masseinseln), und die HF-Leitungen werden nach jeder Änderung Bahn für Bahn mit der vorherigen Version verglichen.

## Galerie
| | |
|---|---|
| <img src="docs/system-antennas.jpg" alt="Ganzes System mit Antennen" height="460"> | <img src="docs/plat-carrier-wires.jpg" alt="Flache Variante, Zellen durchsichtig" height="300"> |
| Ganzes System: Aufhängeöse, oberer 20-m-Schenkel entlang der Leine, GPS-T-Dipol, unterer 20-m-Schenkel (lange Drähte im Bild gekürzt) | Flache Variante mit durchsichtigen Zellen: drei Trägerdrähte pro Arm, Kaptonhülsen und die vier Lötstellen am Spalt |
| <img src="docs/board-top.jpg" alt="Platine, Bauteilseite" height="330"> | <img src="docs/board-bottom.jpg" alt="Platine, Zellenseite" height="330"> |
| Bauteilseite (fliegt nach unten, im Schatten) | Zellenseite mit den Pads für beide Formen und den Testpads |
| <img src="docs/joint-triangle.jpg" alt="Dreieck, Zellen am Platinenrand" height="300"> | <img src="docs/joint-flat.jpg" alt="Flache Variante, Lötstellen am Spalt" height="300"> |
| Dreieck: obere und untere Zelle treffen sich am Platinenrand; das Busbar-Ende ist auf das Pad vor der Zelle gelötet | Flach: die vier Lötstellen eines Arms liegen zusammen am Spalt zwischen den beiden Zellen |

## Stand (Dezember 2026)
Der Bereich um den Mikrocontroller und den Quarz wurde neu aufgeteilt, um die Ladungspumpe für die Abstimmung einzubauen. Die Platine besteht alle Design-Rule-Checks, der Schaltplan stimmt mit dem Layout überein, und die HF-Leitungen sind gegenüber der geprüften Version unverändert. Die neuen Teile der Schaltung wurden simuliert. Vor der Bestellung folgt noch eine letzte Runde zusätzlicher Prüfungen. Gebaut oder geflogen wurde noch nichts. Sobald er fliegt, erscheint er in der WSPR-Datenbank unter **PD4CW**.

---
*Persönliches Projekt von PD4CW. Die Bilder sind Renderings des Entwurfs.*

© 2026 PD4CW. Alle Rechte vorbehalten. Der Entwurf, die Renderings und die Texte dürfen ohne schriftliche Genehmigung nicht kopiert, vervielfältigt oder verwendet werden.
