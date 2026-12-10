# Datenschutzerklärung (Privacy Policy) — SchafkopfKI

**Stand:** 2026-12-10  
**App:** `SchafkopfKI` (`schafkopfki`)  
**Android Package-ID:** `dev.tollator.schafkopfki`  
**Öffentliche URL:** `https://github.com/Tollator/schafkopfki-releases/blob/main/PRIVACY.md`

---

## 1. Verantwortlicher & Kontakt
- **Projekt / Entwickler:** Tollator (`SchafkopfKI` — nicht-kommerzielles Offline-Kartenspiel)
- **Kontakt & Datenschutz-Anfragen:** https://github.com/Tollator/schafkopfki-releases/issues

---

## 2. Grundsatz: 100 % Offline · Kein Tracking · Keine Werbung
**SchafkopfKI** verarbeitet alle Spieldaten ausschließlich lokal auf deinem Gerät (Privacy by Default):
- **Keine Nutzerkonten, keine Registrierung, keine Werbung, keine Analyse- oder Tracking-SDKs.**
- **Lokale KI-Inferenz (ONNX Runtime Mobile):** Alle Spielzüge, Wahrscheinlichkeitsanalysen und Lernmodus-Begründungen werden 100 % offline auf deinem Smartphone berechnet (`schafkopf_v2.onnx`).
- **Lokale Einstellungen & Geld-Counter:** Regel-Einstellungen, Spielarten-Auswahl, Cent-Tarife sowie die Session- und Gesamt-Bilanz (rein virtuelles Spielgeld) werden ausschließlich lokal im privaten App-Speicher (`AndroidX DataStore`) gespeichert und verlassen niemals dein Gerät.

---

## 3. Optionale Kamera- & Galerie-Funktion (Kamera-Blatt-Analysator)
- Die Berechtigung `CAMERA` wird **ausschließlich** angefragt, wenn du aktiv im Tab *Analysator* auf *Kamera* tippst.
- Für Galerie-Fotos wird der datensparsame **Android System Photo Picker** verwendet (kein `READ_MEDIA_IMAGES`).
- Alle Bilder werden ausschließlich kurzzeitig lokal im Arbeitsspeicher durch das On-Device-Vision-Modell (`bavarian_cards_v1.onnx`) ausgewertet — **kein Upload**, keine Cloud-Verarbeitung, keine dauerhafte Speicherung und keine Weitergabe an Dritte.

---

## 4. Freiwilliges In-App-Feedback & Diagnose-Logs
Nur wenn du aktiv die Feedback-Funktion (*Einstellungen → Bug / Idee melden* oder optional Schüttel-/Screenshot-Trigger) absendest:
- Werden deine eingegebene Beschreibung sowie (optional, abschaltbar) technische Diagnose-Informationen (App-Version, Android-Version, Gerätemodell und automatisch PII-bereinigte Log-Auszüge ohne E-Mails, Tokens oder Benutzerpfade) über HTTPS übermittelt.
- **Empfänger:** Öffentlicher GitHub-Issue-Tracker (`https://github.com/Tollator/schafkopfki-releases/issues`).
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. b / lit. f DSGVO (Support & Fehlerbehebung auf Anfrage des Nutzers).

---

## 5. App-Updates
- **Google Play Version (`play`):** Updates werden ausschließlich über die offizielle Google Play In-App Updates API bereitgestellt.
- **GitHub Direct Version (`github`):** Optionale Update-Prüfung ruft ausschließlich das öffentliche Release-Manifest (`update.json`) aus `Tollator/schafkopfki-releases` per HTTPS ab.

---

## 6. Kontolöschung & Datenlöschung
SchafkopfKI besitzt **keine Benutzerkonten** und speichert keine Daten auf eigenen Servern. Alle lokal gespeicherten Einstellungen und Statistiken kannst du jederzeit direkt in der App (*Session / Global zurücksetzen*) oder durch Löschen der App-Daten / Deinstallation vollständig entfernen.

---

## 7. Deine Rechte nach DSGVO
Du hast das Recht auf Auskunft (Art. 15), Berichtigung (Art. 16), Löschung (Art. 17), Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20), Widerspruch (Art. 21) sowie Beschwerde bei einer Datenschutz-Aufsichtsbehörde (Art. 77 DSGVO).
