# Knowledge Center — Plugins für Claude, ChatGPT und Codex

Je Bereich von Knowledge Center ein Plugin, passend zum Abo. Jedes Plugin
spricht den Endpunkt seines Bereichs an (`/api/mcp/<bereich>`) und bringt das
Arbeitsablauf-Wissen des Bereichs als Skill mit. Eine Anmeldung gilt für alle
Bereiche.

Dieselbe Knowledge-Center-Funktion liegt in zwei getrennten Verpackungen im
selben Plugin-Ordner: Claude Code liest `.claude-plugin/`, ChatGPT und Codex
lesen `.codex-plugin/`. Eine registrierte ChatGPT-App wird, soweit vorhanden,
über `.app.json` verknüpft.
Lediglich die MCP-Verbindung (`.mcp.json`), der Skill (`skills/`) und die Assets
sind gemeinsam — der Server und der fachliche Arbeitsablauf sind dieselben.

| Plugin                               | Bereich                                                                          | Voraussetzung                                  |
| ------------------------------------ | -------------------------------------------------------------------------------- | ---------------------------------------------- |
| `knowledgecenter-gutachten`          | Gutachten, Aktenvermerke, Protokolle, Stellungnahmen                             | Gutachten-Modul im Abo                         |
| `knowledgecenter-energieausweis`     | Energieausweis-Projekte: Bauteile, Fenster, Konstruktionen, Ecotech-XML, EcoBook | Energieausweis-Modul im Abo                    |
| `knowledgecenter-energie-plan`       | Geschosspläne zeichnen: Ecken, Sollmaße, Fenster, Geschosse, Dach – in Metern    | Energieausweis-Modul im Abo                    |
| `knowledgecenter-buero-branding`     | Büroprofil, Briefpapier und Kontaktdaten                                         | Owner-Konto                                    |
| `knowledgecenter-zeiterfassung`      | Ausschließlich eigene Arbeitszeiten starten, beenden und korrigieren             | Persönliches Owner-Konto in Version 1          |
| `knowledgecenter-vermietung`         | Mietzahlungen, Journal, CSV-Import, Bankabgleich und Belegzuordnung              | Vermietung ab Manager mit MCP-Zugang           |
| `knowledgecenter-eingangsrechnungen` | Eingangsrechnungen prüfen, Fälligkeiten, Auswertungen und Zahlungsvermerke       | Owner-Konto mit Eingangsrechnungs-Modul        |
| `knowledgecenter-baustellen`         | Baustellen zusammenfassen, Fotos, Chatnachrichten und neue Aufgaben              | Persönliches Owner-Konto mit Baustellenmodul   |
| `knowledgecenter-angebote`           | Angebote berechnen, als Karte prüfen, bearbeiten, freigeben und als PDF erzeugen | Persönliches Owner-Konto mit Angebotsmodul     |
| `knowledgecenter-sales-pilot`        | Tagesübersicht, Gesprächsvorbereitung, Aktivitäten festhalten und abschließen    | Persönliches Owner-Konto mit Sales-Pilot-Modul |
| `knowledgecenter-alive`              | Demo: mit einem Haus sprechen, als wäre es am Leben – nur lesend                 | Freischaltung Alive und Energieausweis-Modul   |

Weitere Bereiche folgen als eigene Plugins.

## Plugin „knowledgecenter-gutachten"

Gutachten, Aktenvermerke, Protokolle und Stellungnahmen suchen, lesen und
aus einem Diktat befüllen — nach den Regeln, die im jeweiligen Template
hinterlegt sind.

### Plattform-Verpackungen

- **Claude Code:** `.claude-plugin/plugin.json` beschreibt ausschließlich das
  Claude-Code-Plugin. Claude Code entdeckt die gemeinsame MCP-Konfiguration und
  den Skill im Plugin-Ordner.
- **ChatGPT und Codex:** `.codex-plugin/plugin.json` enthält die Oberfläche und
  verweist ausdrücklich auf Skill, MCP-Konfiguration und `.app.json`.
  `.app.json` ordnet das Plugin der registrierten ChatGPT-App zu.

Beide Verpackungen bleiben bewusst im selben Ordner, damit es nur eine
MCP-Konfiguration und eine fachliche Arbeitsanleitung zu pflegen gibt.

## Installation in Claude Code

```bash
# 1. Marketplace hinzufügen (dieses Repository)
claude plugin marketplace add ET-Technologies/knowledgecenterplugins

# 2. Plugin des Bereichs installieren
claude plugin install knowledgecenter-gutachten@entrich-technologies
claude plugin install knowledgecenter-energieausweis@entrich-technologies
claude plugin install knowledgecenter-energie-plan@entrich-technologies
claude plugin install knowledgecenter-zeiterfassung@entrich-technologies
claude plugin install knowledgecenter-vermietung@entrich-technologies
claude plugin install knowledgecenter-eingangsrechnungen@entrich-technologies
claude plugin install knowledgecenter-baustellen@entrich-technologies
claude plugin install knowledgecenter-angebote@entrich-technologies
claude plugin install knowledgecenter-sales-pilot@entrich-technologies
claude plugin install knowledgecenter-alive@entrich-technologies
```

Dann einfach eine Frage stellen, z. B. _„Welche Gutachten-Typen gibt es?"_.
Beim ersten Aufruf öffnet sich der Browser: bei Knowledge Center anmelden,
„Zulassen" klicken — fertig. Kein Key, keine Umgebungsvariable. Die
Anmeldung gilt für alle Bereiche und ist in Knowledge Center jederzeit
widerrufbar (Einstellungen → Claude-Zugänge (MCP)).

Falls die Anmeldung nicht von selbst erscheint: in Claude Code `/mcp`
eingeben und `knowledgecenter-gutachten` authentifizieren.

### Ohne Browser (Automatisierung, CI)

Statt der Anmeldung einen API-Key verwenden (Knowledge Center →
Einstellungen → Claude-Zugänge (MCP), nur Owner):

```bash
claude mcp add --transport http knowledgecenter-gutachten \
  https://www.knowledgecenter.at/api/mcp/gutachten \
  --header "Authorization: Bearer kc_…"
```

## Installation in Codex

```bash
# 1. Marketplace hinzufügen (dieses Repository)
codex plugin marketplace add https://github.com/ET-Technologies/knowledgecenterplugins.git

# 2. Plugin des Bereichs installieren
codex plugin add knowledgecenter-gutachten@entrich-technologies
codex plugin add knowledgecenter-energieausweis@entrich-technologies
codex plugin add knowledgecenter-zeiterfassung@entrich-technologies
codex plugin add knowledgecenter-vermietung@entrich-technologies
codex plugin add knowledgecenter-eingangsrechnungen@entrich-technologies
codex plugin add knowledgecenter-baustellen@entrich-technologies
codex plugin add knowledgecenter-angebote@entrich-technologies
codex plugin add knowledgecenter-sales-pilot@entrich-technologies
codex plugin add knowledgecenter-alive@entrich-technologies
```

Beim ersten Aufruf meldet sich Codex bei Knowledge Center an (OAuth im
Browser) — dieselbe Anmeldung wie bei Claude, jederzeit widerrufbar.

## Installation in ChatGPT

**Business / Enterprise (Workspace):** Der Workspace-Admin importiert dieses
Repository unter _Workspace-Einstellungen → Plugins → Add → Import marketplace_.
Der Workspace übernimmt Änderungen täglich (oder sofort mit _Sync now_).
Mitglieder aktivieren das Plugin und melden sich beim ersten Aufruf bei
Knowledge Center an.

**Einzelkonto:** In ChatGPT unter _Einstellungen → Security and login_ den
_Developer mode_ einschalten, dann unter _Plugins_ mit dem Plus die
Server-Adresse des gewünschten Bereichs eintragen:

- Gutachten: `https://www.knowledgecenter.at/api/mcp/gutachten`
- Energieausweis: `https://www.knowledgecenter.at/api/mcp/energieausweis`
- Zeiterfassung: `https://www.knowledgecenter.at/api/mcp/zeiterfassung`
- Vermietung (nach Web-Bereitstellung) unter `https://www.knowledgecenter.at/api/mcp/vermietung`
- Eingangsrechnungen (nach Web-Bereitstellung): `https://www.knowledgecenter.at/api/mcp/eingangsrechnungen`
- Baustellen (nach Web-Bereitstellung): `https://www.knowledgecenter.at/api/mcp/baustellen`
- Angebote: `https://www.knowledgecenter.at/api/mcp/angebote`
- Sales Pilot (nach Web-Bereitstellung): `https://www.knowledgecenter.at/api/mcp/sales-pilot`
- Alive (nach Web-Bereitstellung): `https://www.knowledgecenter.at/api/mcp/alive`

ChatGPT öffnet anschließend die Anmeldung bei Knowledge Center.

Hinweis: ChatGPT zeigt Bilder aus Werkzeug-Antworten nicht an; `foto_ansehen`
und `fotos_uebersicht` sind dort ohne Bild. Fotos kommen über den
Upload-Link (`foto_upload_link`) ins Gutachten, Bildunterschriften setzt der
Benutzer dort per Antippen.

## Alternative: claude.ai (Browser, Handy)

Ohne Plugin, über einen Konnektor: In claude.ai unter **Einstellungen →
Konnektoren → Benutzerdefinierten Konnektor hinzufügen** die URL
`https://www.knowledgecenter.at/api/mcp` eintragen — dieser Endpunkt
liefert alle Bereiche, die der Account im Abo hat. Die Anmeldung läuft
über Knowledge Center (OAuth), ein Key ist nicht nötig. Der Skill aus diesem
Plugin steht dort nicht zur Verfügung; die Regeln des Templates liefert der
Server trotzdem mit.

## Was das Plugin enthält

```
knowledgecenter-gutachten/
  .claude-plugin/plugin.json   Manifest für Claude Code
  .codex-plugin/plugin.json    Manifest für ChatGPT und Codex
  .app.json                    ChatGPT: Verweis auf die registrierte App (asdk_app_…)
  .mcp.json                    MCP-Verbindung (gemeinsam)
  skills/gutachten-arbeiten/   Skill (gemeinsam, Agent-Skills-Standard)
  assets/                      Logo und Icon für das Plugin-Verzeichnis
```

Marketplace-Dateien: `.claude-plugin/marketplace.json` (Claude Code) und
`.agents/plugins/marketplace.json` (ChatGPT und Codex).

- **MCP-Verbindung** zu `https://www.knowledgecenter.at/api/mcp/gutachten`
  mit Anmeldung im Browser (OAuth). Es stecken keine Zugangsdaten im Plugin.
- **Skill „gutachten-arbeiten"**: clientneutrale Kurzfassung. Die vollständige
  Arbeitsanleitung liefert der Server beim Verbinden — für alle Clients gleich.
  Die wichtigsten Regeln stehen zusätzlich in den Werkzeugbeschreibungen,
  damit auch Clients ohne Server-Anleitung sie kennen.
- **Werkzeug-Annotations** (`readOnlyHint` u. a.) liefert der Server mit —
  ChatGPT fragt damit nur bei schreibenden Werkzeugen nach.

## Werkzeuge

| Werkzeug                    | Zweck                                                                              |
| --------------------------- | ---------------------------------------------------------------------------------- |
| `gutachten_typen_auflisten` | Templates mit Abschnitten, Feldern und Regeln                                      |
| `gutachten_suchen`          | Gutachten finden (Titel, Nummer, Typ, Status)                                      |
| `gutachten_lesen`           | Vollständiger Inhalt mit Feldadressen und Regeln                                   |
| `adressbuch_suchen`         | Kunden, Lieferanten, Ansprechpartner, Mitarbeiter                                  |
| `kunde_anlegen`             | Auftraggeber/Empfänger als Kunden anlegen, wenn das Adressbuch nichts findet       |
| `kunde_aendern`             | Stammdaten eines Kunden ändern (partner_id aus `adressbuch_suchen`)                |
| `ansprechpartner_anlegen`   | Ansprechperson bei einem Kunden oder Lieferanten anlegen                           |
| `ansprechpartner_aendern`   | Ansprechperson ändern (ansprechpartner_id aus `adressbuch_suchen`)                 |
| `foto_ansehen`              | Foto als Bild (verkleinert) — zum Ansehen und Beschriften                          |
| `gutachten_anlegen`         | Neues Gutachten zu einem Template                                                  |
| `gutachten_befuellen`       | Mehrere Felder in einem Aufruf — der Standardweg aus dem Diktat                    |
| `feld_setzen`               | Einzelne Korrektur                                                                 |
| `protokoll_fortschreiben`   | Nächstes Protokoll einer Reihe: Teilnehmer und offene Punkte mit Nummer übernehmen |
| `dokument_ableiten`         | Aus einer Begehung ein Protokoll, einen Aktenvermerk o. Ä. ableiten (mit Fotos)    |
| `begehung_verknuepfen`      | Begehung mit einem Energieausweis-Projekt oder einem Plan verknüpfen oder lösen    |
| `gutachten_titel_setzen`    | Titel eines bestehenden Gutachtens ändern                                          |
| `eintrag_loeschen`          | Eintrag eines wiederholbaren Abschnitts löschen (nach Rückfrage), Rest rückt nach  |
| `eintrag_verschieben`       | Eintrag an eine neue Position setzen, Fotos wandern mit                            |
| `foto_beschriften`          | Bildunterschrift setzen, Foto einem Abschnitt/Eintrag zuordnen                     |
| `fotos_uebersicht`          | Kontaktabzug: bis zu 20 Fotos als nummeriertes Raster in einem Bild                |
| `fotos_zuordnen`            | Viele Fotos in einem Aufruf zuordnen und beschriften                               |
| `foto_upload_link`          | Kurzlebiger Link, über den der Benutzer neue Fotos hochlädt (Handy/Browser)        |
| `foto_loeschen`             | Ein Foto endgültig löschen (nach Rückfrage)                                        |
| `gutachten_fotos_hochladen` | Nur ChatGPT: ein im Chat angehängtes Foto direkt übernehmen, ein Aufruf je Foto    |
| `pdf_erzeugen`              | Fertiges PDF, Link 24 h gültig                                                     |

Welche Templates und Abschnitte über MCP erreichbar sind, legt der
Administrator im Template fest (MCP-Zugriff: kein / nur lesen / lesen und
schreiben; einzelne Abschnitte „nicht über MCP").

## Plugin „knowledgecenter-energieausweis"

Energieausweis-Projekte lesen und aktualisieren: Stammdaten, Konstruktionen
(Bauteilkatalog), Bauteilflächen, Fenster/Türen und ihre Zuordnung zu Wänden,
Prüfsummen gegen den Ausweis, Ecotech-XML. Der Skill bringt Lesehilfen für
Ausweise von ETU, GEQ, ArchiPHYSIK und Ecotech mit, damit Claude einen alten
Ausweis (PDF) direkt in ein Projekt übernehmen kann.

MCP-Verbindung zu `https://www.knowledgecenter.at/api/mcp/energieausweis`
(OAuth wie beim Gutachten-Plugin, eine Anmeldung gilt für alle Bereiche).

| Werkzeug                           | Zweck                                                                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `ea_projekte_suchen`               | Projekte finden (Name, Straße, Ort, Status)                                                                 |
| `ea_projekt_lesen`                 | Kompletter Stand mit Adressen `[bauteil:id]`, `[fenster:id]`, `[konstruktion:id]`, Prüfsummen und Warnungen |
| `ea_pruefsummen`                   | Hülle, Fensterfläche, Stückzahl, BGF, Richtungspaare, Lücken                                                |
| `ea_projekt_anlegen`               | Neues Projekt                                                                                               |
| `ea_projekt_aktualisieren`         | Stammdaten, Auftraggeber/Aussteller, Anlage-Grunddaten, Status, Notizen — nur übergebene Felder             |
| `ea_konstruktionen_setzen`         | Konstruktionen anlegen/ändern, löschen nur ausdrücklich                                                     |
| `ea_bauteile_setzen`               | Bauteilflächen anlegen/ändern (Typ, Fläche, Richtung, Neigung, Nachbar, U-Wert, Konstruktion)               |
| `ea_fenster_setzen`                | Fenster/Türen anlegen/ändern (Breite × Höhe, U, g, Glasanteil, Richtung)                                    |
| `ea_zuordnungen_setzen`            | Fenster an Wände mit Stückzahl; „ersetzen" nur nach Rückfrage                                               |
| `ea_konstruktionen_ableiten`       | Zauberstab: Konstruktionen aus Flächen gruppieren, Vorschau oder anwenden                                   |
| `ea_export_xml`                    | Ecotech-XML, Link 24 h gültig, mit Mengen-Meldungen                                                         |
| `ea_fotos_uebersicht`              | Fotos nach Kategorie mit `[foto:id]`, auch aus der Energie-App am Handy                                     |
| `ea_foto_ansehen`                  | Foto als Bild ansehen (verkleinert) — z. B. Typenschild ablesen, Rahmen/Verglasung erkennen                 |
| `ea_foto_beschriften`              | Beschreibung oder Kategorie eines Fotos ändern                                                              |
| `ea_fotos_hochladen`               | Ein im Chat angehängtes Foto (ChatGPT) mit Kategorie übernehmen, ein Aufruf je Foto                         |
| `ea_foto_link`                     | Link zur Kamera-Seite der Handy-App (für Claude oder zum Fotografieren vor Ort)                             |
| `ea_anlage_setzen`                 | Typenschild, Wärmeabgabe, Kesselart, Aufstellort, Warmwasser, Lüftung, PV/Solar — nur übergebene Felder     |
| `ea_berechnung_starten`            | Demo-Berechnung über den EcoBook 2.0 Rechendienst: HWB, PEB, CO₂, fGEE, Klassen, Verluste, Hinweise         |
| `ea_berechnung_lesen`              | Gespeicherte Läufe: Rechenweg, Annahmen, größte Verluste, Sanierungsvarianten                               |
| `ecobook_produkte`                 | EcoBook 2.0: Fenster, Dämmung, Heizungen und PV je Hersteller mit U-Wert/λ bzw. JAZ/kWp, Preis, Preisstand  |
| `ea_produkte_vergleichen`          | Dieselbe Maßnahme mit allen Produkten/Herstellern nebeneinander: Kosten, Ersparnis, Amortisation            |
| `ea_sanierung_simulieren`          | Maßnahmen durchrechnen auf Gesamtkosten, optional genannte Förderung, Nichtstun, Angebotspositionen         |
| `ea_sanierung_speichern`           | Sanierungsvariante für Web und Sanierungsvorschlag speichern                                                |
| `ea_fahrplan_simulieren`           | Sanierungsfahrplan: Maßnahmen je Jahr, Budget, Klasse und Kosten je Schritt, Nichtstun/Fahrplan/sofort      |
| `ea_fahrplan_speichern`            | Fahrplan für Web, Handy und Sanierungsvorschlag speichern                                                   |
| `ea_haeuser_suchen`                | Häuser nach Name, Adresse, PLZ oder GWR-Zahl suchen, je Haus seine Energieausweise                          |
| `ea_haus_lesen`                    | Ein Haus: Hausdaten, alle Energieausweise (neuester = aktuell) und die Hausakte                             |
| `ea_hausakte_lesen`                | Hausakte des Hauses: alle Ausweise, Arbeiten, Stand heute, Geplantes, Verbrauch mit Wirkung, Hinweise       |
| `ea_hausakte_eintragen`            | Erledigte geplante Maßnahme oder frühere Arbeit in die Hausakte eintragen                                   |
| `ea_verbrauch_eintragen`           | Echten Verbrauch eintragen (Jahresabrechnung oder Zählerstand); neueste Abrechnung fließt in die Berechnung |
| `ea_kundenlinks_lesen`             | Kundenlinks des Projekts (gültig, Aufrufe) und Anfragen der Kunden (Angebot/Rückruf)                        |
| `ea_bericht_pdf`                   | Sanierungsvorschlag als PDF (Werte des Ausweises, Variante, Fahrplan), Link 24 h gültig                     |
| `ea_begehung_lesen`                | Begehung aus der Begehung-App lesen: Kopf, Abschnitte, Fotonotizen, Diktat, frühere Übernahmen              |
| `ea_begehung_uebernahme_vorschau`  | Werte aus der Begehung neben dem Ausweis zeigen (jetzt · neu · Quelle), Prüfcode — schreibt nichts          |
| `ea_begehung_uebernahme_speichern` | Gewählte Werte übernehmen; Überschreiben nur bestätigt; Herkunft im Änderungsprotokoll                      |
| `begehung_verknuepfen`             | Begehung mit einem Energieausweis verknüpfen oder lösen (auch im Gutachten-Plugin)                          |

## Plugin „knowledgecenter-energie-plan"

Geschosspläne der Energieausweis-Projekte zeichnen und korrigieren - der
Plan-Reiter aus dem Web für Claude, ChatGPT und Codex. Bewusst wenige
Werkzeuge: alle Änderungen in Metern, mehrere Schritte in einem geprüften
Durchgang. Gleiches Abo wie das Energieausweis-Plugin.

MCP-Verbindung zu `https://www.knowledgecenter.at/api/mcp/energie-plan`.

| Werkzeug                                             | Zweck                                                                                                                                                                 |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ea_projekte_suchen`, `plan_lesen`                   | Projekt finden, Plan lesen: Meter, feste IDs für Geschosse, Ecken, Wände, Öffnungen; Unterlage, Dach                                                                  |
| `plan_befehle_vorschau` / `_speichern`               | Befehle mit IDs (dieselben wie im Web), u. a. Maßkette, Ecken, Wände, Öffnungen, Bereiche, Geschosse; Prüfung mit Kennzahlen vorher/nachher; Einrasten auf Vektor-PDF |
| `plan_bild`                                          | Beschrifteter Plan mit Kurzzeichen E/W/F/B, auch als Entwurf und über dem Originalplan                                                                                |
| `plan_linien_lesen`                                  | Wandlinien eines Vektor-PDFs in Plan-Metern                                                                                                                           |
| `plan_ausschnitt`                                    | Lupe: Ausschnitt des Originalplans vergrößert, mit Meterraster - Maßketten und Ecken auch bei Scans und großen Blättern ablesen                                       |
| `ea_plan_dach_vorschau` / `_speichern`               | Sattel-, Pult- oder Walmdach über dem obersten Geschoss                                                                                                               |
| `ea_plan_dokumente_lesen`, `ea_plan_datei_hochladen` | Originalpläne je Geschoss                                                                                                                                             |
| `ea_plan_3d_anzeigen`                                | Kontrolle interaktiv in 3D                                                                                                                                            |
| `ea_plan_baukoerper_vorschau` / `_speichern`         | Geometrie in den Baukörper übernehmen oder abgleichen (U-Werte bleiben)                                                                                               |

Voraussetzung auf der Datenbank: `sql/20261014_energy_plan_anwenden.sql` und
für die `plan_*`-Werkzeuge `sql/20261024_plan_dokumente.sql` aus dem
Web-Repository. Die älteren Werkzeuge mit Kantennummern (`ea_plan_lesen`,
`ea_plan_aendern_*`, `ea_plan_bearbeiten_*`, `ea_plan_bild`) bleiben im
Energieausweis-Plugin; im Plan-Plugin gibt es nur noch den Weg über
`plan_befehle_*`.

## Sicherheit

- Zugriff nur auf den eigenen Account (Owner); Anmeldungen und Keys sind
  jederzeit in Knowledge Center widerrufbar.
- Finalisierte Gutachten sind schreibgeschützt. Überschreibende Aktionen
  verlangen eine ausdrückliche Bestätigung.
- Bei Verlust eines Geräts oder Keys: auf der Claude-Zugänge-Seite widerrufen.

## Plan aus Grundrissen (Energieausweis)

Mit `ea_plan_lesen`, `ea_plan_vorschau` und `ea_plan_speichern` lässt sich
der erste Geschossplan aus im Chat gelesenen Grundrissen anlegen. Geschosse,
Außenkonturen, Höhen, Nordrichtung und Quellen werden gespeichert. Die
Webplattform zeigt daraus die bearbeitbare Planzeichnung und Plan-3D.
Der Erstimport überschreibt keine vorhandenen Planstände. Fenster und Außentüren
werden anschließend mit `ea_plan_oeffnungen_vorschau/speichern` ergänzt.

Ab Version 0.1.6 öffnet `ea_plan_3d_anzeigen` das gespeicherte Gebäude direkt
im Chat als interaktive Ansicht: drehen, zoomen, Ansichten wechseln und Ebenen
ausblenden. Fenster und Außentüren stammen aus denselben Plandaten wie im Web.
Die Ansicht ist lesend; nach Planänderungen erneut aufrufen. Benötigt einen
Client mit MCP-UI-Unterstützung. Für die 3D-Anzeige ist keine neue SQL-Migration
nötig; der aktualisierte Webserver muss einschließlich UI-Datei veröffentlicht sein.

Version 0.1.5 ergänzt folgende Aktionen:

| Werkzeug                                                       | Zweck                                                                                                                                                                       |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ea_plan_bearbeiten_vorschau` / `ea_plan_bearbeiten_speichern` | Fenster/Türen verschieben, ändern, löschen; Wandpunkte, Höhe, Maßstab, Norden und Nachbarn ändern; Dokument mit geprüfter Passung zuordnen                                  |
| `ea_plan_bild`                                                 | Beschriftetes 2D-Planbild mit Wand-, Punkt- und Öffnungsreferenzen; auch für einen ungespeicherten Entwurf                                                                  |
| `ea_plan_datei_hochladen`                                      | PDF/PNG/JPEG/WebP aus ChatGPT als Projektdokument hochladen, maximal 20 MB                                                                                                  |
| `ea_plan_dokumente_lesen`                                      | Dokumente und Ebenenzuordnungen lesen; Originaldatei, Seite und Rendermaße abrufen                                                                                          |
| `ea_plan_baukoerper_vorschau` / `ea_plan_baukoerper_speichern` | Geometrie ohne Duplikate übernehmen, mit vorhandenem Baukörper abgleichen (U-Werte, Konstruktionen, IDs bleiben) oder einen reinen Plugin-Planbestand ausdrücklich ersetzen |

Version 0.1.8 ergänzt weitere Geschosse:

| Werkzeug                                                                     | Zweck                                                                                              |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ea_plan_geschoss_kopieren_vorschau` / `ea_plan_geschoss_kopieren_speichern` | Vorhandenes Geschoss mit Lage, Nachbarn und wahlweise Fenstern/Türen oben anhängen (z. B. EG → OG) |
| `ea_plan_geschoss_anlegen_vorschau` / `ea_plan_geschoss_anlegen_speichern`   | Geschoss mit eigenem Umriss in Metern oben anhängen (z. B. kleineres Dachgeschoss)                 |

Je Ebene können eine Datei und eine PDF-Seite hinterlegt werden. Nach dem Upload
die Passung aus Maßstab und Bezugspunkt prüfen und separat zuordnen; bestehende
Gebäudeabmessungen und Geschosslage bleiben dabei erhalten. Dateiübergabe nutzt
[OpenAI-Dateiparameter](https://developers.openai.com/plugins/reference#define-file-inputs).
Alternativ im Web unter Dokumente hochladen und die Dokument-ID verwenden.
Version 0.1.10 ergänzt das Satteldach:

| Werkzeug                                           | Zweck                                                                                                     |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `ea_plan_dach_vorschau` / `ea_plan_dach_speichern` | Satteldach über dem obersten Geschoss (Neigung, First, Kniestock, beheizt/kalt) oder zurück auf Flachdach |

Walm-, Pult- und Mansarddächer, Innenhöfe, Innentüren und Dachfenster sind nicht enthalten.

Voraussetzung im Web-Repository: zuerst `sql/20260909_energy_plan_mcp.sql`
(sofern noch nicht vorhanden), dann `sql/20260909_energy_plan_edit.sql` und
`sql/20260909_energy_plan_transfer.sql` anwenden und den zugehörigen Webserver
bereitstellen. Beide neuen RPCs sind nur für den Service-Account ausführbar.
Ein Plugin-Update allein aktiviert die Server-Werkzeuge nicht. Danach Aktionen
in ChatGPT aktualisieren und in einem neuen Chat testen. Der MCP-Endpunkt bleibt
`https://www.knowledgecenter.at/api/mcp/energieausweis`.

## Plugin „knowledgecenter-buero-branding"

Version 0.1.0 ergänzt die vorhandene Seite **Büro-Branding** um einen MCP-Zugang.
Das Plugin liest und ändert dieselben zentralen Einstellungen: Firmenname,
Untertitel, Adresse, Telefon, E-Mail, Website, Logo-URL und Alternativtext,
Fußzeile, geschäftliche Pflichtangaben, Standard-Unterzeichner und Akzentfarbe.

| Werkzeug                   | Zweck                                                  |
| -------------------------- | ------------------------------------------------------ |
| `buero_branding_lesen`     | Büroprofil und fehlende Angaben lesen                  |
| `buero_branding_vorschau`  | Änderungen ohne Speichern prüfen und Prüfcode erhalten |
| `buero_branding_speichern` | Geprüfte Änderungen auf Nutzerauftrag speichern        |

MCP-Endpunkt: `https://www.knowledgecenter.at/api/mcp/buero-branding`.
Benötigt ein Owner-Konto; kein zusätzliches Fachmodul-Abo. Die Verbindung
arbeitet ausschließlich im angemeldeten Account. Nicht genannte Branding-Felder
und andere Account-Einstellungen bleiben erhalten. Zwischenzeitliche Änderungen
werden beim Speichern erkannt. Eine Datenbankmigration ist nicht erforderlich.

**Bereitstellung:** Zuerst den zugehörigen Webserver-Code veröffentlichen.
Die eigene ChatGPT-App `asdk_app_6aa19df282948191a5e5269bf20a5745` ist in
`knowledgecenter-buero-branding/.app.json` hinterlegt und über
`"apps": "./.app.json"` im Codex-Manifest verknüpft. Nach Veröffentlichung des
Plugin-Pakets in ChatGPT importieren beziehungsweise aktualisieren und mit dem
richtigen Kundenaccount anmelden. Die App muss den obigen MCP-Endpunkt verwenden.

Diese erste Version übernimmt Logo-URLs, keine Bilddateien. Die Vorschau ist
ein Vergleich der Angaben; die visuelle Briefkopf-Vorschau bleibt auf der
Büro-Branding-Seite. Ein Vorschau-PDF, Vorlagenänderungen und ein automatischer
Transfer zwischen Kundenaccounts sind nicht enthalten.

## Plugin „knowledgecenter-angebote"

Das Paket enthält die Manifeste für Claude Code sowie ChatGPT/Codex, die
gemeinsame MCP-Verbindung, den Skill `angebote-erstellen` und das Angebotsicon
(256 × 256 Pixel, 6.942 Bytes), das als Icon und Logo eingebunden ist.

| Werkzeug                       | Zweck                                                          |
| ------------------------------ | -------------------------------------------------------------- |
| `kunden_suchen`                | Bestehende Kunden finden und eindeutig auswählen               |
| `kunden_lesen`                 | Kundenadresse, Ansprechpartner und Vertragsrabatt lesen        |
| `kunde_anlegen`                | Neuen Kunden auf Auftrag anlegen                               |
| `kunde_aendern`                | Adresse, Kontakt oder Vertragsrabatt eines Kunden ändern       |
| `ansprechpartner_anlegen`      | Ansprechperson beim Kunden anlegen                             |
| `ansprechpartner_aendern`      | Ansprechperson ändern (ID aus `kunden_lesen`)                  |
| `produkte_suchen`              | Katalogartikel nach Name oder Artikelnummer finden             |
| `produkt_lesen`                | Katalogpreis, Einheit, Steuer und Preismodus lesen             |
| `produkt_anlegen`              | Neuen Artikel auf Auftrag in den Katalog aufnehmen             |
| `belegarten_auflisten`         | Aktive Belegarten und Standardvorlage anzeigen                 |
| `belegart_lesen`               | Struktur, Textbausteine, Spalten, Darstellung, KI-Regeln lesen |
| `angebot_vorschau`             | Angaben prüfen und mit der Web-Logik berechnen, ohne Speichern |
| `angebot_anlegen`              | Geprüftes Angebot auf Auftrag als Entwurf speichern            |
| `angebote_suchen`              | Angebote suchen, nach Status, Kunde, Datum filtern             |
| `angebot_lesen`                | Gespeichertes Angebot mit Positionsnummern und Diktat lesen    |
| `angebot_kopie_vorschau`       | Gespeichertes Angebot als Vorlage für ein neues vorbereiten    |
| `angebot_aendern`              | Titel, Datum, Gültigkeit, Notiz oder Kunde ändern              |
| `angebot_position_anlegen`     | Position hinzufügen, optional an einer bestimmten Stelle       |
| `angebot_positionen_anlegen`   | Mehrere Positionen in einem Schritt hinzufügen                 |
| `angebot_position_aendern`     | Menge, Preis, Text, Einheit oder Steuer einer Position ändern  |
| `angebot_position_loeschen`    | Position auf ausdrücklichen Auftrag entfernen                  |
| `angebot_position_verschieben` | Reihenfolge ändern, ohne Mengen, Preise oder Summen            |
| `angebot_status_setzen`        | Freigeben und Versand dokumentieren; Nummer kommt vom Server   |
| `angebot_pdf`                  | PDF des gespeicherten Stands als Download-Link erzeugen        |
| `render_angebot_vorschau`      | Vorschau als Karte im Chat, Anlegen direkt aus der Karte       |
| `render_angebot`               | Gespeichertes Angebot als Karte, mit Bearbeiten und Freigeben  |
| `render_angebote_treffer`      | Angebotstreffer als antippbare Liste im Chat                   |
| `render_kunden_treffer`        | Kundentreffer als antippbare Liste im Chat                     |
| `render_kunde`                 | Kundenkarte mit Konditionen und den jüngsten Angeboten         |

Benötigt einen persönlichen Owner-Zugang, das Angebotsmodul (`proposal`) und
Leserecht; zum Anlegen zusätzlich Schreibrecht. Kunden und Produkte werden aus
dem bestehenden Stammdatenbestand gelesen. Das Plugin enthält keine eigene
Datenbank- oder Preislogik. Neue Angebote unterstützen Katalog- und freie
Positionen in EUR, maximal 100 Positionen. Ein positiver Kundenvertragsrabatt
ersetzt Positionsrabatte. Wiederholungen desselben Speicherauftrags verwenden
dieselbe Anfrage-ID und erzeugen keinen zweiten Entwurf.

Gespeicherte Angebote lassen sich im Chat suchen, anzeigen, ändern, freigeben und
als PDF erzeugen. Die Karte kennt vier Ansichten — Vorschau, gespeichertes
Angebot, Trefferliste und Kundenkarte — und tauscht beim Antippen eines Treffers
ihren Inhalt selbst aus, ohne weiteren Werkzeugaufruf. `render_angebote_treffer`
und `render_kunden_treffer` suchen dafür selbst auf dem Server, damit keine vom
Modell erfundenen Treffer in einer Karte landen.

E-Mail-Versand, Löschen, Vorlagenwechsel, zusätzliche Vorlagenfelder, Anhänge und
die Baustellenzuordnung erfolgen weiterhin in der Web-App. Das Plugin verlinkt
den gespeicherten Beleg.

**Stand und Bereitstellung:** Der Webstand mit dem Angebotsbereich ist in
Produktion. Eine Installation ist weiterhin kein Nachweis für einen
erfolgreichen Praxistest: Der Ablauf Kundensuche → Vorschau → Entwurf →
Bearbeiten → Freigabe → PDF und das Antippen in den Trefferlisten gehören vor
der Veröffentlichung einmal durchgespielt. Die obigen
Repository-Installationsbefehle setzen voraus, dass die Paketversion im
verwendeten Marketplace veröffentlicht wurde.

Für Preview die URL in `knowledgecenter-angebote/.mcp.json` auf den tatsächlichen
Preview-Server mit Pfad `/api/mcp/angebote` setzen. Die mitgelieferte URL
`https://www.knowledgecenter.at/api/mcp/angebote` ist die vorgesehene
Produktionsadresse. Preview benötigt eine getrennte Supabase-Testumgebung mit
passenden Umgebungsvariablen und OAuth-Konfiguration. Auch der vom Backend
zurückgegebene Web-Link muss zur Testumgebung gehören; im aktuellen Backend
verwendet er noch die feste Produktionsadresse.

Vor dem passenden Web-Deployment in der gewählten Datenbank zuerst
`20260912_smart_document_atomic_save.sql`, danach
`20260912_smart_document_mcp_create.sql` aus `web/sql/` ausführen. Die SQL-Dateien
unter `web/sql/tests/` sind ausschließlich für eine wegwerfbare Testdatenbank.
Die Prüfung und Ausführung dieser Migrationen ist nicht Teil der
Plugin-Installation.

Die registrierte ChatGPT-App `asdk_app_6aa6e09cd21081918b858eab450d83c9` ist über
`knowledgecenter-angebote/.app.json` und den `apps`-Verweis im Codex-Manifest
verknüpft. Diese Verknüpfung stellt den MCP-Server nicht bereit und ersetzt
nicht die Anmeldung am verbundenen Knowledge-Center-Account.

Bei der Prüfung am 19.09.2026 antwortete der Produktionsendpunkt
`/api/mcp/angebote` ohne Anmeldung mit HTTP 401 und seine
OAuth-Ressourcenmetadaten mit HTTP 200; der Endpunkt ist also erreichbar und
verlangt die Anmeldung. Danach sollte `tools/list` bei freigeschaltetem
Angebotsmodul und Lese-/Schreibrecht die 25 oben genannten Werkzeuge liefern;
mit reinem Leserecht entfallen die schreibenden, darunter `angebot_anlegen`.

Das Plugin arbeitet über Werkzeugaufrufe im Chat; die Karte ersetzt keine
Angebotsübersicht in der Web-App. Als erster Lesetest eignet sich:
„Welche Angebotsvorlagen stehen mir zur Verfügung?“ Für die Karte:
„Zeig mir meine Angebote mit Fenster“ und einen Treffer antippen.

## Plugin „knowledgecenter-sales-pilot"

Version 0.1.0 bringt Sales Pilot in den Chat: was heute ansteht, ein Kunde aus
Vertriebssicht vor dem Gespräch, und Gespräche festhalten, ohne das Formular zu
öffnen.

| Werkzeug                     | Zweck                                                                   |
| ---------------------------- | ----------------------------------------------------------------------- |
| `sales_referenzwerte`        | Heute, Verkäufer, Gesprächsarten und Ergebnisse des Kontos              |
| `sales_cockpit`              | Tagesübersicht: offen, erledigt, überfällig, neue Leads                 |
| `sales_kunde_lesen`          | Rating, Funnel, Verkäufer, Ansprechpartner, offene Aktivitäten, Verlauf |
| `sales_aktivitaet_anlegen`   | Kontakt festhalten oder nächsten Schritt planen                         |
| `sales_aktivitaet_erledigen` | Offene Aktivität mit Ergebnis abschließen, optional mit Folgeschritt    |

Kunden und Ansprechpartner kommen aus den gemeinsamen Werkzeugen
`kunden_suchen`, `kunden_lesen`, `kunde_anlegen`, `kunde_aendern`,
`ansprechpartner_anlegen` und `ansprechpartner_aendern`.

MCP-Endpunkt: `https://www.knowledgecenter.at/api/mcp/sales-pilot`. Benötigt
ein persönliches Owner-Konto mit Sales-Pilot-Modul. Gesprächsarten und
Ergebnisse pflegt jedes Konto selbst unter Konfiguration → Sales Pilot Listen;
das Plugin verwendet nur diese Werte. Rating, Funnel, Verkäufer und
Vertriebssperre ändert Version 0.1.0 nicht, gelöscht wird nichts.

**Bereitstellung:** Zuerst im Web die SQL-Migration
`sql/20261010_sales_pilot_reference_values.sql` ausführen und den Webserver
veröffentlichen, dann das Plugin. Für ChatGPT ist noch keine eigene App
registriert; bis dahin dort die Server-Adresse im Developer mode eintragen.

## Plugin „knowledgecenter-alive"

Demo, Version 0.1.0: Der Benutzer spricht mit einem Haus, als wäre es am
Leben. Das Haus antwortet in der Ich-Form aus den Daten, die in Knowledge
Center über es erfasst sind. Alle Werkzeuge lesen nur.

Neu ist ein einziges Werkzeug; alles Weitere sind die bekannten Lese-Werkzeuge
des Energieausweis-Plugins, unverändert und unter ihrem Namen.

| Werkzeug                                  | Zweck                                                                                                      |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `haus_wecken`                             | Rolle und alles, was das Haus über sich weiß: Projektstand, Hausakte, letzte Berechnung, Fotos, Begehungen |
| `ea_haeuser_suchen`, `ea_projekte_suchen` | Haus finden                                                                                                |
| `ea_fotos_uebersicht`, `ea_foto_ansehen`  | Das Haus sieht sich selbst an                                                                              |
| `ea_begehung_lesen`                       | Was bei der Begehung notiert und diktiert wurde                                                            |
| `ea_produkte_vergleichen`                 | Was neue Fenster, Dämmung, Heizung oder PV ändern würden (Demo-Werte)                                      |

MCP-Endpunkt: `https://www.knowledgecenter.at/api/mcp/alive`. Der
Bereich hat einen eigenen Schalter (`living_house` in den Features des Kontos)
und braucht das Energieausweis-Modul. Er ist bewusst nicht Teil des
Sammelendpunkts `/api/mcp`: Im Chat stehen nur diese lesenden Werkzeuge, damit
das Modell in der Rolle bleibt.

Die Rolle liefert der Server im Ergebnis von `haus_wecken`. Sie verlangt:
nur Fakten aus den Daten, berechnete Werte als Demo kennzeichnen, bei
Förderung und Recht an den Energieberater verweisen, auf die Frage nach der
KI ehrlich antworten.

**claude.ai:** eigenen Konnektor mit der Adresse oben anlegen und im
Demo-Chat nur diesen einschalten (den Sammelkonnektor aus). **ChatGPT:** Für
den Bereich ist noch keine eigene App registriert; bis dahin die
Server-Adresse im Developer mode eintragen. ChatGPT zeigt Bilder aus
Werkzeug-Antworten nicht an.

Einstieg: „Wecke das Haus in der Dorfstraße auf, ich möchte mit ihm sprechen.“

## Versionen

- **Angebote 0.10.1** — `angebot_lesen` und `render_angebot` liefern die
  `ki_regeln` der Belegart gleich mit; ein eigener Aufruf von
  `belegart_lesen` ist bei einem gespeicherten Angebot nicht mehr nötig. Der
  Skill richtet Positionstext und Menge an den Beispielen aus und übernimmt
  Katalogbeschreibungen unverändert. Ohne den passenden Web-Stand fehlt das
  Feld; der Skill liest die Regeln dann wie bisher über `belegart_lesen`.

- **Angebote 0.10.0** — `belegart_lesen` liefert die KI-Regeln der Belegart
  (`ki_regeln`: Regeln, wahlweise nur bei bestimmten Stichwörtern, und
  Beispiele). Das Büro pflegt sie im Web unter Belegart › KI-Regeln; nach
  denselben wertet die Angebots-App ein Diktat aus. Der Skill liest die
  Belegart, bevor er Positionen aus einem Diktat oder einer Beschreibung
  zusammenstellt. Preise, Einheiten und Steuersätze kommen weiter aus dem
  Katalog oder vom Nutzer. Benötigt den Web-Stand, in dem `belegart_lesen`
  das Feld `ki_regeln` ausgibt; ohne ihn fehlt das Feld und gilt als nicht
  gepflegt.
  `angebot_lesen` und `render_angebot` liefern das `diktat` eines Angebots
  (gesprochener Text, `gekuerzt`, `aufnahmen_offen`); neu ist
  `angebot_positionen_anlegen` für bis zu 50 Positionen in einem Schritt,
  alles oder nichts. Der Skill beschreibt dazu den Ablauf 2b „Positionen aus
  dem Diktat“ — dorthin führt „Mit KI weiterarbeiten“ in der Angebots-App und
  im Web. Benötigt den Web-Stand mit beidem; ohne ihn fehlt `diktat` und das
  neue Werkzeug, der Skill weicht dann auf den eingefügten Text und
  `angebot_position_anlegen` aus.

- **Alive 0.1.0** — `haus_wecken` und sechs freigegebene
  Lese-Werkzeuge des Energieausweises; die Rolle des Hauses kommt vom Server.

- **Sales Pilot 0.1.0** — fünf Werkzeuge: Tagesübersicht, Kunde aus
  Vertriebssicht, Aktivität anlegen und mit Folgeschritt abschließen, erlaubte
  Werte. Gesprächsarten und Ergebnisse aus den Listen des Kontos. Benötigt im Web
  `sql/20261010_sales_pilot_reference_values.sql`.

- **Angebote 0.9.2** — Bezeichnung nur bei freien Positionen änderbar
  (`katalog: true` bei Katalogartikeln); Löschen und Stornieren fragen vorher nach.

- **Angebote 0.9.1** — Schnellerer Kartenaufbau: `render_angebot` und
  `render_angebot_vorschau` liefern die Daten selbst; der Skill ruft sie direkt
  auf statt vorher `angebot_lesen` bzw. `angebot_vorschau`.

- **Angebote 0.9.0** — Angebotssuche mit Filtern: `angebote_suchen` und
  `render_angebote_treffer` filtern nach Status, Kunde, Angebotsdatum und
  Gültigkeit und sortieren nach Datum oder Betrag; Anzahl (`gesamt`) und
  Bruttosumme (`summe_brutto`) aller Treffer rechnet der Server. Neuer
  Skill-Ablauf „Überblick und Nachfassen“; die Kundenkarte zeigt alle Angebote
  des Kunden.

- **Angebote 0.8.0** — Bearbeitungen tragen den gezeigten Stand
  (`erwartet_stand` aus `stand` von `angebot_lesen` oder der letzten Antwort).
  Wurde das Angebot inzwischen geändert, etwa in der Web-App umsortiert,
  speichert der Server nichts, statt eine Positionsnummer auf eine andere
  Position anzuwenden; der Skill beschreibt, wie dann neu gelesen wird.

- **Angebote 0.7.0** — Die Angebotskarte zeigt je Position den Steuersatz, dazu
  Gültigkeit und Notiz, und ändert Kopfdaten (Titel, Datum, Gültigkeit, Notiz)
  selbst. Neu: `angebot_kopie_vorschau` und der Knopf „Als Vorlage kopieren“
  machen aus einem gespeicherten Angebot eine neue Vorschau (schreibt nichts,
  aktuelle Katalogpreise, kein Vertragsrabatt des alten Kunden); angelegt wird
  wie bei jeder Vorschau. Einzelne Bearbeitungen in der Karte gehen still als Kartenstand in den
  Kontext statt als Chatnachricht; Anlegen, Freigabe und PDF meldet sie weiter
  per Nachricht. Der Skill löst bei Formulierungen wie „Angebot schreiben“ oder
  „Kostenvoranschlag“ aus und beschreibt Statuswechsel und PDF ohne
  Widersprüche.

- **Angebote 0.6.0** — Die Belegnummer vergibt der Server. Sie entsteht beim
  Speichern in der Datenbank, je Belegart schon beim Anlegen (Angebot, Aufmaß)
  oder erst bei der Freigabe (Rechnung, Lieferschein, Auftragsbestätigung).
  `angebot_status_setzen` setzt nur noch den Status und meldet die Nummer;
  setzen lässt sie sich über MCP nicht mehr, auch nicht aus einem Diktat.

- **Angebote 0.5.0** — Werkzeugnamen folgen dem Web: `belegarten_auflisten`
  und `belegart_lesen` statt `angebotsvorlagen_auflisten` und
  `angebotsvorlage_lesen`. Die Liste heißt jetzt überall Belegarten, weil sie
  Angebot, Auftragsbestätigung, Lieferschein, Rechnung und Aufmaß enthält.
  `belegart_lesen` liefert zusätzlich die Darstellung (Briefkopf-Schalter,
  Schrift, Folgeseiten), die im Web vom Angebotsdesign in die Belegart gezogen
  ist; Logo, Firma, Adresse und Akzentfarbe kommen aus dem Büro-Branding.

- **Angebote 0.4.0** — Trefferlisten, Kundenkarte und Umsortieren in derselben
  Karte: `render_angebote_treffer` und `render_kunden_treffer` zeigen Treffer als
  antippbare Liste und suchen dafür selbst auf dem Server; `render_kunde` zeigt
  Anschrift, Kontakt, Vertragsrabatt, Ansprechpartner und die fünf jüngsten
  Angebote des Kunden; `angebot_position_verschieben` ändert ausschließlich die
  Reihenfolge. Ein angetippter Treffer ersetzt den Inhalt der Karte an Ort und
  Stelle, ohne weiteren Werkzeugaufruf. Der Skill `angebote-erstellen` nennt die
  neuen Werkzeuge in den Grundregeln sowie in Ablauf 1 und 2. Keine neue
  SQL-Migration, keine Änderung an Endpunkt oder Anmeldung.

- **Angebote 0.1.0** — acht Werkzeuge für Kunden, Produktkatalog, Vorlagen,
  Angebotsvorschau und das Anlegen eines Entwurfs. Gemeinsamer Skill, MCP-Anbindung,
  Claude-/Codex-Manifeste und Marketplace-Einträge. Icon und Logo: 256 × 256 Pixel,
  unter 10 KB. Vorschau mit Prüfcode; Speichern mit wiederverwendbarer Anfrage-ID.
  Preview-Praxistest und Web-Bereitstellung stehen noch aus.

- **Baustellen 0.1.0** — elf Werkzeuge für Baustellensuche und Zusammenfassung,
  Fotos hochladen/lesen/beschriften, Chatnachrichten senden und Aufgaben erstellen.
  Aufgaben unterstützen Beschreibung, aktiven Verantwortlichen, Priorität,
  Beginn, Fälligkeit und Aufwand. Nachrichten, Aufgaben und Änderungen bestehender
  Beschriftungen verwenden eine Vorschau. Wiederholungen mit derselben Anfrage-ID
  erzeugen keine zweite Nachricht, Aufgabe oder Fotodatei-Zuordnung.
  Persönlicher Owner-Zugang mit Baustellenmodul; Web-Berechtigungen und freigegebene
  Baustellentabs gelten zusätzlich. Die vorhandene Galerie, der Baustellenchat und
  die Web-Aufgabenliste werden verwendet. Chat-Fotos: JPEG/PNG/WebP bis 10 MB und
  30 Megapixel, abhängig von der Dateiübergabe des Clients; alternativ Web-Upload.
  Keine neue SQL-Migration; Webserver zuerst bereitstellen. Die eigene ChatGPT-App
  `asdk_app_6aa409ed837081918f0bff4fe668b0df` ist über `.app.json` im Codex-Manifest
  verknüpft. Icon: 256 × 256 Pixel, 6.430 Bytes.

- **Eingangsrechnungen 0.2.0** — zwölf Werkzeuge: Belegupload mit automatischer
  Erfassung und Statusabfrage, Originalbeleg ansehen sowie Suche, Lesen, Prüfung,
  Fälligkeiten/Skonto und vollständige Auswertungen; Rechnungskorrekturen und
  Zahlungsvermerke jeweils mit Vorschau und Konfliktschutz. Owner-Zugang,
  Feature-Flag `invoice_incoming`, nur der eigene Rechnungsbestand.
  Uploads nutzen den vorhandenen Eingangskorb mit `document_processing` und
  Monatskontingent. PDF-/Bildanhänge bis 10 MB; Wiederholungen mit derselben
  Auftrags-ID legen keinen zweiten Beleg an. Bezahlt-Status mit Zahlungsdatum,
  Zahlungsart optional. Icon: 256 × 256 Pixel, unter 10 KB.
  Keine neue SQL-Migration. Zuerst Webserver bereitstellen, dann Plugin-Paket.
  Die registrierte ChatGPT-App ist über `.app.json` im Codex-Manifest verknüpft.

- **Zeiterfassung 0.1.0** — sechs Werkzeuge für eigene `time_sessions`:
  `zeit_status`, `zeit_lesen`, `zeit_starten`, `zeit_beenden`, `zeit_nachtragen`,
  `zeit_korrigieren`. Auch Owner können keine fremden Zeiten bearbeiten.
  Vor Bereitstellung die Web-Migration `20260910_mcp_time_sessions.sql` ausführen.
  Die eigene ChatGPT-App `asdk_app_6aa33b8b80588191841b79ce9e327d14` ist über
  `.app.json` im Codex-Manifest verknüpft. Das Icon hat
  256 × 256 Pixel und ist kleiner als 10 KB. Keine Änderungen an `time_entries`
  oder den Verwaltungsrechten der Web-Oberfläche.

- **Energieausweis 0.1.23 / Gutachten 0.7.2** — Begehung aus der
  Begehung-App in den Ausweis übernehmen: `ea_projekt_lesen` listet die
  verknüpften Begehungen, `ea_begehung_lesen` liest sie über den
  Energieausweis-Zugang, `ea_begehung_uebernahme_vorschau` zeigt die Werte mit
  Quelle neben dem aktuellen Stand (mit Prüfcode), `ea_begehung_uebernahme_speichern`
  übernimmt die gewählten — Überschreiben nur nach Bestätigung, Herkunft im
  Änderungsprotokoll, die Begehung bleibt unverändert. `begehung_verknuepfen`
  in beiden Plugins, `gutachten_suchen` mit `energieausweis_id`. Der Skill
  trennt die Erfassung in der Energieausweis-App von der Begehung-App
  (`references/begehung-uebernahme.md`). Braucht im Web die Migration
  `20261021_appraisals_verknuepfung.sql` (Demo).
- **Energieausweis 0.1.22** — Datenherkunft und Anhang des Ausweises:
  `anhang_*`-Felder in `ea_projekt_aktualisieren` und `ea_projekt_lesen`,
  gehen an Ecotech. Direkter U-Wert neben den Schichten:
  `ea_konstruktionen_setzen` mit `u_quelle` (`direkt` lässt `u_wert` gelten,
  `schichten` hinterlegt ihn nur), `ea_projekt_lesen` zeigt beide Werte; im
  Web zwei Karten „U aus Schichten“ und „U direkt“. Web-Migration
  `20261011_energy_konstruktion_u_direkt.sql` (nur Demo). `ea_export_xml`
  mit `anlage=false` exportiert ohne Anlage und Berechnungsdaten. Im Web wählt das ⋯-Menü beim Export per
  Häkchen „Schichtaufbau“ und „Anlage“. Keine neuen Werkzeuge.
- **Energieausweis 0.1.21** — Schichtaufbau über MCP: `ea_projekt_lesen`
  zeigt die Schichten, `ea_konstruktionen_setzen` nimmt `schichten` und
  rechnet U und Dicke wie das Web; ein freier U-Wert auf einer Konstruktion
  mit Schichten wird abgelehnt. `ea_export_xml` exportiert Schichten mit,
  `schichten=false` nur die U-Werte. Keine neuen Werkzeuge, keine SQL-Dateien.
- **Energieausweis 0.1.20** — Neue Namen im Web: Schritt 1 im Reiter
  Energie heißt „Energieausweis“ (Kennwerte des Ausweises, PDF drucken),
  der Bericht heißt „Sanierungsvorschlag“. `ea_bericht_pdf` braucht keinen
  gespeicherten Lauf mehr und zeigt auf dem Deckblatt die Werte des
  eingetragenen Ausweises. Keine neuen Werkzeuge, keine SQL-Dateien.
- **Energieausweis 0.1.19** — Ein Haus, mehrere Energieausweise: Hausakte
  und Verbrauch gehören zum Haus; neue Werkzeuge `ea_haeuser_suchen` und
  `ea_haus_lesen`; `ea_hausakte_lesen` nennt alle Ausweise des Hauses. Im
  Web hat das Haus eine eigene Seite (Hausakte, Ausweise, Haus bearbeiten);
  Zuordnen und „gleiches Haus“ beim Verdoppeln nur im Web. Benötigt im
  Web-Repository `sql/20261005_buildings.sql`.
- **Energieausweis 0.1.18** — Verbrauch in der Hausakte: neues Werkzeug
  `ea_verbrauch_eintragen`; `ea_hausakte_lesen` zeigt Verbrauch pro Jahr und
  die Wirkung erledigter Arbeiten. Benötigt im Web-Repository
  `sql/20261004_energy_haus_verbrauch.sql`.
- **Energieausweis 0.1.17** — Hausakte: neue Werkzeuge `ea_hausakte_lesen`
  und `ea_hausakte_eintragen`; im Web ist die Hausakte der erste Reiter des
  Projekts. Benötigt im Web-Repository `sql/20261003_energy_hausakte.sql`.
- **Energieausweis 0.1.16** — Web vereinfacht: Berechnung, Sanierung und
  Fahrplan sind jetzt ein Reiter „Energie“ mit den Schritten Heute → Planen
  → Teilen. Die Anleitung verweist auf die neuen Namen; Werkzeuge
  unverändert.
- **Energieausweis 0.1.15** — EcoBook 2.0: Heizungstausch und Photovoltaik
  im Simulator (Heizung auf die Heizlast nach der Dämmung ausgelegt, PV mit
  `kwp`), Sanierungsfahrplan über Jahre (`ea_fahrplan_simulieren`,
  `ea_fahrplan_speichern`, optional Budget) und `ea_kundenlinks_lesen` für
  Kundenlinks und Kundenanfragen. Benötigt im Web-Repository
  `sql/20260930_ecobook_heizung_pv.sql`, `sql/20261001_energy_fahrplan.sql`
  und `sql/20261002_energy_kundenlinks.sql`.
- **Energieausweis 0.1.14** — EcoBook 2.0: gerechnet wird mit den
  Gesamtkosten; eine Förderung nur, wenn der Benutzer einen Betrag nennt
  (`foerderung_euro` statt der früheren Beispielwerte). Produkte mit
  Hersteller, Produktlinie und Preisstand; neues Werkzeug
  `ea_produkte_vergleichen`. Benötigt im Web-Repository
  `sql/20260929_ecobook_hersteller.sql`.
- **Energieausweis 0.1.13** — EcoBook 2.0 (Demo): `ea_berechnung_starten` und
  `ea_berechnung_lesen` (simulierte Energiekennzahlen mit Klassen,
  Verbrauchsabgleich und Hinweisen), `ecobook_produkte`,
  `ea_sanierung_simulieren` und `ea_sanierung_speichern` (Fenster, Fassaden-
  und Dachdämmung mit Kosten, Förderung als Beispielwerte, Amortisation und
  Kosten des Nichtstuns) sowie `ea_bericht_pdf`. Die Simulation liefert
  Angebotspositionen für das Angebots-Plugin. Benötigt im Web-Repository
  `sql/20260928_energy_berechnungen.sql` und `sql/20260928_ecobook_produkte.sql`.
- **Energieausweis 0.1.12** — Dach wie im Ecotech-Schnellverfahren: Dachraum
  beheizt/unbeheizt, Höhen ab oberster Geschoßdecke (`first_hoehe_m`,
  `uebermauerung_m`, beim beheizten wahlweise `drempel_hoehe_m` mit kalten
  Abseiten und `zangendecke_hoehe_m` mit kaltem Spitzboden); die Neigung
  rechnet das Werkzeug. Dachflächenfenster (`dachfenster`) gehen als
  ROOFWINDOW an ihrer Dachfläche in den Baukörper. Benötigt im
  Web-Repository `sql/20260927_energy_plan_transfer_roofwindow.sql`.
- **Energieausweis 0.1.11** — Dach ohne Plan: Der Skill fragt zuerst „Was
  ist oben?“ und dann nur, was man vor Ort messen kann (Neigung, Kniestock
  innen, Dicke des Dachaufbaus). `ea_plan_dach_vorschau` zeigt die BGF des
  ausgebauten Dachgeschosses nach der 1,50-m-Regel und nennt Annahmen. Benötigt
  den Web-Stand „Dach ohne Plan“.
- **Energieausweis 0.1.10** — Satteldach über Claude: `ea_plan_dach_vorschau`
  und `ea_plan_dach_speichern` stellen Neigung, First, Kniestock und Dachraum
  beheizt/kalt ein oder setzen auf Flachdach zurück; `ea_plan_lesen` zeigt
  `dach`, die 3D-Ansicht das Dach. Benötigt im Web-Repository
  `sql/20260925_energy_floorplan_roof.sql` und
  `sql/20260926_energy_plan_edit_roof.sql`.
- **Energieausweis 0.1.9** — Boden- und Deckenbereiche mit eigenem Nachbarn
  (unterkellerter Teil, Boden über Garage oder Durchfahrt, Terrasse) über
  `ea_plan_bearbeiten_*` (`bereiche`, `bereiche_aendern`, `bereiche_loeschen`);
  `ea_plan_lesen` zeigt `bereiche`, `ea_plan_bild` zeichnet sie ein. Benötigt
  den Web-Stand mit dem Werkzeug „Boden/Decke“.
- **Energieausweis 0.1.8** — Fotos und Begehung vom Handy: `ea_fotos_uebersicht`,
  `ea_foto_ansehen` (Foto als Bild, z. B. Typenschild ablesen),
  `ea_foto_beschriften`, `ea_fotos_hochladen` (Fotos aus dem Chat),
  `ea_foto_link` (Kamera-Seite der Handy-App) und `ea_anlage_setzen`
  (Typenschild, Wärmeabgabe, Kesselart, Warmwasser, Lüftung, PV/Solar
  eintragen); `ea_projekt_aktualisieren` schreibt auch Auftraggeber und
  Aussteller; `ea_projekt_lesen` zeigt zusätzlich Warmwasser,
  Aufstellort, PV/Solar, Bereiche und den Abschluss der Begehung sowie die
  Anzahl der Fotos. Der Skill beschreibt den Ablauf „mit der Begehung
  weitermachen". Neu sind auch weitere Geschosse:
  `ea_plan_geschoss_kopieren_*` und `ea_plan_geschoss_anlegen_*`;
  `ea_plan_lesen` liefert dafür `umriss_m`. Benötigt den Web-Stand mit den
  neuen Werkzeugen.
- **Energieausweis 0.1.7** — vermeidet doppelte Prüfsummenaufrufe: nach einer
  Änderung entweder den vollständigen Projektstand inklusive Prüfsummen oder
  nur die Prüfsummen lesen. Web bündelt Katalogänderungen und Zugangsprüfung;
  geprüfte Plandateimetadaten werden je Storage-Version wiederverwendet.
- **Energieausweis 0.1.6** — interaktive 3D-Ansicht im Chat mit Drehen,
  Maus-/Touch-Zoom, Ansichtswechsel und ein-/ausblendbaren Ebenen.

- **Energieausweis 0.1.5** — bestehende Zeichnungen bearbeiten, beschriftete
  Planbilder, Originalpläne je Ebene und kontrollierte Baukörper-Übernahme.

- **Energieausweis 0.1.4** — erster Geschossplan über MCP: lesen, Vorschau,
  initial speichern; Quellenbelege und gleiche Geometrie für Plan/3D.

- **Energieausweis 0.1.0** — lesen, aktualisieren, Prüfsummen, Konstruktionen
  ableiten und Ecotech-XML; jetzt auch mit ChatGPT- und Codex-Verpackung;
  Skill mit Hersteller-Lesehilfen

- **0.7.1** — Plattform-Verpackungen klarer getrennt; Foto-Upload im gemeinsamen
  Skill clientneutral beschrieben; automatische Repository-Validierung

- **0.7.0** — Verpackung für ChatGPT und Codex (`.codex-plugin`,
  `.agents/plugins/marketplace.json`, Assets); Server liefert Titel und
  Annotations je Werkzeug

- **0.6.0** — Viele Fotos auf einmal: Kontaktabzug (`fotos_uebersicht`),
  Sammelaufruf (`fotos_zuordnen`), einheitliche Fotonamen bei Link-Uploads

- **0.5.0** — Neue Fotos über `foto_upload_link` (Upload-Seite ohne
  App-Login, Link 2 Stunden gültig)

- **0.4.0** — Anmeldung im Browser statt API-Key; Arbeitsanleitung kommt
  vom Server

- **0.3.0** — Ein Plugin je Bereich (`knowledgecenter-gutachten`), eigener
  Endpunkt `/api/mcp/gutachten`, Abo-Prüfung durch den Server

- **0.2.0** — Befüllen durch Claude (`gutachten_befuellen`), Adressbuch,
  Fotos ansehen und beschriften, Regeln des Templates in den
  Werkzeug-Antworten, MCP-Zugriff pro Template
- **0.1.0** — Lesen, Diktat über Server-KI, Felder setzen, PDF

© Entrich Technologies GmbH. Nutzung für Kunden von Knowledge Center.

## Plugin „knowledgecenter-vermietung“

Verfügbar für Konten mit aktivierter Vermietung ab der Rolle Manager und mit
persönlichem MCP-Zugang. Die [Anleitung](knowledgecenter-vermietung/skills/vermietung/SKILL.md)
beschreibt die Monatsprüfung, die Freigabe und die Rücknahme von Zuordnungen.
Die interaktive Ansicht bietet zusätzlich einen vorläufigen Jahresbericht mit
Vorjahresvergleich, Steuersimulation und PDF-Export in kompatiblen Clients.
Der Endpunkt benötigt den Web-Stand mit dem Modul `vermietung` sowie die
Datenbankmigrationen `20261212_rental_tenants_series.sql` und danach
`20261213_rental_mcp.sql`. Die Installation löst keine Hintergrundläufe aus.
