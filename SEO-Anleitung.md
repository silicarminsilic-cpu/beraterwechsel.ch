# SEO beraterwechsel.ch: Was eingebaut ist und was Sie tun müssen

Stand 07.12.2026.

## Was eingebaut ist
- **Startseite:** neuer Title und neue Description, Canonical-URL, Vorschaubild für Social Media (`og-image.jpg`), strukturierte Daten (Organisation, WebSite, WebPage, FAQ). Die 11 FAQ-Antworten stehen direkt im HTML.
- **Ratgeber-Hub** `/ratgeber/` mit allen Themen, gruppiert. Er verlinkt alle Seiten und ist von allen Seiten aus erreichbar.
- **22 Themenseiten** mit eigenem Inhalt, FAQ, Breadcrumb-Daten und internen Links:

**Beraterwechsel**
- `/versicherungsberater-wechseln/` Versicherungsberater wechseln
- `/broker-wechseln/` Broker wechseln
- `/lebensversicherung-berater-wechseln/` Lebensversicherung: Berater wechseln
- `/saeule-3a-berater-wechseln/` Säule 3a: Berater wechseln
- `/maklervollmacht/` Maklervollmacht erklärt
- `/berater-meldet-sich-nicht/` Berater meldet sich nicht
- `/berater-pensioniert-oder-verstorben/` Berater pensioniert oder verstorben
- `/wer-ist-mein-betreuer/` Wer ist mein Betreuer?
- `/berater-wechseln-checkliste/` Beraterwechsel: Checkliste
- `/berater-wechseln-kosten/` Was kostet der Beraterwechsel?
- `/beratung-in-ihrer-sprache/` Beratung in Ihrer Sprache

**Versicherungen verstehen**
- `/courtage-erklaert/` Courtage erklärt
- `/police-pruefen-lassen/` Police prüfen lassen
- `/versicherungsmakler-schweiz/` Versicherungsmakler in der Schweiz
- `/versicherungsvertreter-oder-makler/` Vertreter oder Makler
- `/rueckkaufswert-lebensversicherung/` Rückkaufswert erklärt
- `/lebensversicherung-kuendigen-folgen/` Lebensversicherung kündigen: Folgen

**Vorsorge**
- `/drei-saeulen-vorsorge/` Die drei Säulen der Vorsorge
- `/saeule-3a-3b-unterschied/` Säule 3a und 3b
- `/vorsorgeluecke-erkennen/` Vorsorgelücke erkennen
- `/vorsorge-unterlagen-ordnen/` Vorsorgeunterlagen ordnen
- `/begunstigung-pruefen/` Begünstigung prüfen

- Die Startseite verlinkt in der Fusszeile den Hub und die Hauptthemen. Jede Themenseite führt per Button ins Formular (`/?anfrage=1`) und zu den Rechtstexten (`/?r=dsg` usw.).
- `sitemap.xml` (24 URLs), `robots.txt`, `404.html` (noindex).
- **Schneller und datenschutzfreundlicher:** Schrift (Inter) und 3D-Bibliothek liegen auf Ihrer Domain (`fonts/`, `vendor/`). Keine Daten mehr an Google Fonts oder cdnjs. Die Datenschutzerklärung ist angepasst.
- Die Themenseiten setzen keine Cookies und laden kein Tracking.
- Title (bis ca. 62 Zeichen) und Description (bis 160 Zeichen) jeder Seite sind auf die Google-Anzeige abgestimmt.

## Hochladen (GitHub)
1. ZIP entpacken.
2. Im Repo **Add file → Upload files**. Den **gesamten Inhalt** des Ordners hineinziehen, **mit allen Unterordnern**. `index.html` ersetzt die alte.
3. Alte Dateien `lead.php` und `GO-LIVE.md` können Sie löschen.
4. Prüfen: `beraterwechsel.ch/ratgeber/` zeigt den Hub, `beraterwechsel.ch/sitemap.xml` die Sitemap.

## Google Search Console (Pflicht)
1. search.google.com/search-console, **Domain-Property** `beraterwechsel.ch` anlegen.
2. Den TXT-Eintrag bei Infomaniak unter DNS eintragen (Mail-Einträge nicht anfassen).
3. **Sitemaps:** `https://beraterwechsel.ch/sitemap.xml` einreichen.
4. **URL-Prüfung:** Startseite, Hub und die wichtigsten Themenseiten einzeln prüfen und «Indexierung beantragen». Die übrigen findet Google über die Sitemap.
5. Optional: Bing Webmaster Tools.

## Ehrliche Einschätzung
- **Neue Domain:** Sichtbarkeit braucht Wochen bis Monate. Eine Garantie für Platzierungen gibt es nicht.
- **Textlänge:** Die Themenseiten sind kompakt (ca. 200 bis 400 Wörter). Für Nischen- und Frageformulierungen genügt das oft, für umkämpfte Begriffe («Versicherungsberater wechseln», «Lebensversicherung kündigen») sind 800 bis 1500 Wörter meist nötig. Bauen Sie genau die Seiten aus, die nach 4 bis 8 Wochen in der Search Console Anzeigen, aber wenig Klicks haben.
- **Keine Städteseiten nach Schablone:** Sie wirken auf Google schnell wie Doorway-Seiten und können der ganzen Domain schaden. Eine Stadtseite lohnt sich nur mit echtem, eigenem Inhalt.
- **Suchvolumen und Konkurrenz** habe ich nicht gemessen. Prüfen Sie Begriffe im Google Keyword Planner und später in der Search Console unter «Suchanfragen».
- **Links von aussen** (Verzeichnisse, Medien, Partner) sind der stärkste Hebel und lassen sich nicht automatisch erzeugen.
- Das FAQ-Markup führt bei Google heute meist nicht mehr zu erweiterten Suchergebnissen. Es schadet nicht.

## Rechtlich beachten
- Die Themenseiten enthalten Aussagen zu Mandat, Kündigung, Courtage, Rückkaufswert und Registrierung. Bitte lassen Sie sie von der Kanzlei zusammen mit den übrigen Rechtstexten prüfen.
- Die Seiten bleiben rollenneutral: Die Esche Consulting GmbH berät nicht, die Partnerin berät. Der Name der Partnerin steht nur in den Rechtstexten.
- In den strukturierten Daten stehen die Esche Consulting GmbH mit Adresse und E-Mail. Telefon und Personennamen stehen nicht darin.
- Jede neue Seite vor dem Livegang gegenlesen lassen.
