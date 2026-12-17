# Melde-Helfer (für Extended Admincall)

Tampermonkey-Skript für das Knuddels-Meldesystem. Läuft zusätzlich zu
[Extended Admincall](https://github.com/inflames2k/Scripts) und ergänzt:

- AE-Helfer mit Verstoßauswahl, EMS-Kontrolle und Kommentargenerierung
- Kommentar-Vorlagen je Meldetyp und Bewertung
- Verwarntexte je Verstoß (kopieren per Klick)
- Button „/macro warn“: kopiert `/macro warn:Nick|Adminkommentar|Verwarntext`
- Team-Auswahl für „Weiterleiten an Nicks“ / „Übergabe an Nicks“
- Profilfoto-Meldungen: Button „🤖 KI-Prüfung (Hive)“ unter dem Foto
  (erkennt KI-generierte Bilder, nur auf Knopfdruck) und Link
  „Search by Image“ anstelle von „Google“ (Bildersuche in Google Lens, Yandex,
  TinEye, PimEyes, Baidu und FaceCheck.ID). Beides nutzt das Foto in voller
  Größe von photo.knuddels.de – bei gemeldeten Albumfotos das Albumfoto,
  sonst das aktuelle Profilfoto. PimEyes, Baidu und FaceCheck.ID kennen
  keine Suche per Bild-Adresse: Dort lädt der Melde-Helfer das Foto
  automatisch in das Upload-Feld (nur direkt nach Klick auf „Search by
  Image“).
- Teamauswahl („Meine Teams“: Admin, AET, JuSchu, Profil, Spiele): Der Helfer
  zeigt nur die Verstoß-Kategorien und Werkzeuge der eigenen Teams
- Anpassungen an Extended Admincall: „Foto Administration“ und der Makro-Button
  „Verwarnung“ werden ausgeblendet, die übrigen Makros (außer „Wiedervorlage“)
  nur mit Team Admin angezeigt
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

Die KI-Prüfung funktioniert **ohne API-Key**: Sie nutzt die kostenlose
Schnittstelle der Hive-Browsererweiterung. Diese ist inoffiziell und stark
begrenzt – bei vielen Prüfungen kurz hintereinander meldet sie „zu viele
Anfragen“, dann etwas später erneut prüfen.

Übertragen wird ausschließlich die Adresse des Profilfotos der gemeldeten
Person, und nur nach Klick auf den Button.

Optional kann jede Person unter **Melde-Helfer → KI-Prüfung** einen
**eigenen API-Key** von [Hive](https://thehive.ai) (Projekt → API Keys)
eintragen. Er wird nur genutzt, wenn die kostenlose Prüfung fehlschlägt, und
verbraucht dann Kontingent des eigenen Hive-Kontos. Der Schlüssel bleibt im
eigenen Browser und wird nur an `api.thehive.ai` gesendet.

Falls Tampermonkey beim ersten Klick fragt, ob das Skript
`photo.knuddels.de`, `plugin.hivemoderation.com` oder `api.thehive.ai`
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
