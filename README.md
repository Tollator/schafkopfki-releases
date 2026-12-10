# SchafkopfKI — Releases & Feedback

Willkommen im öffentlichen Release- und Issue-Repository von **SchafkopfKI v1.0.0** (`dev.tollator.schafkopfki`), der **100 % offline laufenden bayerischen Schafkopf-KI** für Android.

## Highlights (`v1.0.0` · `v2 Ultra` KI)
- **Weltklasse-KI v2 Ultra (1 Milliarde Self-Play-Partien):** Multi-Head-Neuronales-Netz (`1024×8`, 17,72 Mio. Parameter, unquantisiertes FP32 `schafkopf_v2.onnx` via ONNX Runtime Mobile) + Belief-Sampling + exakter Alpha-Beta-Endspiel-Solver.
- **100 % Offline · Keine Werbung · Kein Tracking · Kein Abo:** Alle Berechnungen laufen lokal auf deinem Gerät.
- **Ehrlich & Fair (Anti-Cheating-Isolation):** Jeder KI-Mitspieler sieht garantiert nur seine eigenen Karten und die gespielten Stiche — kein verfrühter Partner-Spoiler vor der Rufsau.
- **Komplettes Bayerisches Regelwerk & Wirtshaus-Spieltisch:** Authentisches bayerisches 32-Karten-Doppelbild, Langes (32) & Kurzes (24) Blatt, 6+2-Handkarten ohne Scrollen, Drag-and-Drop-Ausspielen, Sauspiel, Hochzeit, **Bettel**, Geier, Wenz, Farbwenz, Farbsolo, **alle Tout-Varianten**, Ramsch, Doppeln (inkl. optionaler Spielpflicht für den letzten Dopplenden) sowie streng wechselseitiges Kontra/Re/Sup — alle Spielarten individuell an- und abwählbar.
- **Lernmodus mit deutscher Begründung:** Erklärt optimale Züge verständlich & halluzinationsfrei auf Deutsch.
- **Kamera-Blatt-Analysator:** Bayerisches Blatt abfotografieren oder über den Android Photo Picker wählen → automatische On-Device-Kartenerkennung + 1-Tap-Korrektur → sofortige Spielempfehlung.
- **Individuelle Wirtshaus-Tarife & Geld-Counter:** Alle Cent-Tarife frei einstellbar + Session- & Global-Bilanz (nur virtuelles Spielgeld).

## Verifizierte Spielstärke (10.000-Spiele-Duplikat-Arena)

Ausgewählt als unangefochtener Turniersieger über 12 Checkpoints (180.224 GPU-Round-Robin-Spiele/Modell + 400.000 GPU-Finalspiele):

| Matchup (4-fach rotierte Duplikat-Arena) | Spiele | Ø Auszahlung (95 %-CI) | Win-Rate | Elo (95 %-CI) |
| :--- | ---: | ---: | ---: | ---: |
| **SchafkopfKI v2 Hybrid vs. Heuristik (Lang 32)** | 10.000 | **`+52,74 ± 3,02` ct** | **`68,8 %`** | **`+137,5 ± 7,4`** |
| **SchafkopfKI v2 Hybrid vs. Heuristik (Kurz 24)** | 10.000 | **`+61,18 ± 3,49` ct** | **`67,7 %`** | **`+128,5 ± 7,3`** |
| **SchafkopfKI v2 Hybrid vs. Random (Lang 32)** | 10.000 | **`+15.344,72 ± 1.030,23` ct** | **`99,7 %`** | **`+919,5 ± 21,3`** |

## Download & Installation
- **Google Play Store:** Empfohlen für automatische Updates (Android 8.0+ / Target SDK 37 / 16-KB-Page-Size-kompatibel).
- **GitHub Releases (Sideload-APK):** Unter **[Releases](https://github.com/Tollator/schafkopfki-releases/releases)** inkl. `SHA256SUMS.txt` und In-App-Update-Manifest (`update.json`).

## Datenschutz & Feedback
- **Datenschutzerklärung:** [PRIVACY.md](PRIVACY.md)
- **Bug melden oder Feature vorschlagen:** Einfach direkt in der App (*Einstellungen → Bug / Idee melden*, Screenshot oder Schütteln) oder hier unter **[Issues](https://github.com/Tollator/schafkopfki-releases/issues)**.
