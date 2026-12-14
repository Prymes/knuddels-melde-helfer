# Melde-Helfer (für Extended Admincall)

Tampermonkey-Skript für das Knuddels-Meldesystem. Läuft zusätzlich zu
[Extended Admincall](https://github.com/inflames2k/Scripts) und ergänzt:

- AE-Helfer mit Verstoßauswahl, EMS-Kontrolle und Kommentargenerierung
- Kommentar-Vorlagen je Meldetyp und Bewertung
- Verwarntexte je Verstoß (kopieren per Klick)
- Button „/macro warn“: kopiert `/macro warn:Nick|Adminkommentar|Verwarntext`
- Team-Auswahl für „Weiterleiten an Nicks“ / „Übergabe an Nicks“
- Profilfoto-Meldungen: Button „🤖 KI-Prüfung (Hive)“ unter dem Foto
  (erkennt KI-generierte Bilder und Deepfakes, nur auf Knopfdruck) und Link
  „Search by Image“ neben „Google“ (Bildersuche in Google Lens, Bing, Yandex
  und TinEye)
- Eigene Einstellungsseite im Menü unter **Melde-Helfer**

## Installation

1. [Tampermonkey](https://www.tampermonkey.net/) im Browser installieren.
2. Diesen Link öffnen – Tampermonkey zeigt dann das Installationsfenster:

   **[melde-helfer.user.js installieren](https://raw.githubusercontent.com/Prymes/knuddels-melde-helfer/main/melde-helfer.user.js)**

3. „Installieren“ klicken.

Updates kommen danach automatisch über Tampermonkey.

## Einstellungen

Im Meldesystem oben im Menü auf **Melde-Helfer** klicken. Dort lassen sich
Verstöße, Sanktionen, EMS-Werte, Teamleiter, Kommentar- und Verwarntexte
bearbeiten. Die Einstellungen liegen im Tampermonkey-Speicher und bleiben bei
Updates erhalten.

### KI-Prüfung (Hive)

Für die KI-Prüfung braucht **jede Person ihren eigenen API-Key** von
[Hive](https://thehive.ai) (Projekt → API Keys). Eintragen unter
**Melde-Helfer → KI-Prüfung**. Der Schlüssel bleibt im eigenen Browser und
wird nur an `api.thehive.ai` gesendet. Übertragen wird ausschließlich das
gemeldete Foto, und nur nach Klick auf den Button. Jede Prüfung verbraucht
Kontingent des eigenen Hive-Kontos.

Falls Tampermonkey beim ersten Klick fragt, ob das Skript `api.thehive.ai`
erreichen darf: mit „Immer erlauben“ bestätigen.

## Neue Version veröffentlichen

1. Änderungen in `melde-helfer.user.js` machen.
2. Im Kopf `@version` erhöhen – sonst erkennt Tampermonkey kein Update.
   Schema `X.Y.Z`:
   - `Z` (z. B. `3.0.0` → `3.0.1`): kleine Änderungen ohne neue oder
     geänderte Funktionen (Texte, Standardwerte, Tippfehler)
   - `Y` (z. B. `3.0.1` → `3.1.0`): Funktionen neu oder geändert
   - `X` (z. B. `3.1.0` → `4.0.0`): großer Umbau des Skripts
3. Committen und pushen:

   ```
   git add melde-helfer.user.js
   git commit -m "Version 3.1.0: kurze Beschreibung"
   git push
   ```
