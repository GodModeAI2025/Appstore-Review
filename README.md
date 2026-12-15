# App-Store-Freigabe-Check

Ein Skill für Claude (Claude Code, Cowork, Claude.ai) und kompatible KI-Agenten, der App-Code und Store-Metadaten gegen Apples App Review Guidelines prüft – bevor Apple es tut.

**Autor:** Mark Zimmermann
**Sprache:** Deutsch
**Stand:** App Review Guidelines vom 8. Juni 2026 (geprüft September 2026)
**Plattformen:** iOS, iPadOS, macOS, watchOS, tvOS, visionOS
**Codebasen:** Swift/SwiftUI, Objective-C, React Native, Expo

Projektseite: https://godmodeai2025.github.io/Appstore-Review/

## Was der Skill leistet

Der Skill arbeitet wie ein Gutachter, der eine App vor der Einreichung durchleuchtet. Er erkennt zuerst, was für ein Projekt vorliegt, bestimmt daraus ein Risikoprofil, lädt nur die passenden Regelmodule und liefert am Ende einen Befundbericht, den ein Entwicklerteam direkt abarbeiten kann: Freigabe-Ampel, kritische und hohe Befunde mit Fundstelle und Behebung, mittlere Befunde als Tabelle, offene Fragen an das Team, Einreichungs-Checkliste und ein Vorschlag für die Review-Notizen in App Store Connect.

Alle fünf Abschnitte der Guidelines sind vollständig abgedeckt, jeder Punkt mit Kern der Regel, Risikostufe, Erkennungsmustern für Swift und React Native/Expo, typischen Verstößen, Prüfliste und Behebungsempfehlung:

| Modul | Inhalt |
|---|---|
| 1 Sicherheit | Anstößige Inhalte, nutzergenerierte Inhalte, Kids-Kategorie, körperliche Schäden, Entwicklerinformationen, Datensicherheit, Meldung krimineller Aktivitäten |
| 2 Leistung | Vollständigkeit, Betatests, Metadaten, Hardware-Kompatibilität, Mac-App-Store-Regeln, Software-Anforderungen (private APIs, nachgeladener Code, Hintergrundmodi, IPv6, Erweiterungen, Werbung), MCP-Apps mit Entitlement-Begründung für die Review-Notizen |
| 3 Geschäft | In-App-Kauf, externe Kauf-Links mit regionalen Sonderregeln, Abonnements, Reader-Apps, Kryptowährungen, zulässige und unzulässige Geschäftsmodelle, Paywall-Prüfung, Entscheidungsbaum für digitale Güter |
| 4 Design | Nachahmer, Mindestfunktionalität, Spam samt vorbeugendem Eigenleistungsnachweis (4.3/4.2.6), Erweiterungen, Apple-Dienste, Push-Benachrichtigungen, Mini-Apps und Emulatoren, Login-Dienste, Apple Pay, Monetarisierung von Systemfunktionen |
| 5 Recht | Datenschutz (Erklärung, Einwilligung, Purpose-Strings, Kontolöschung, Privacy-Manifest, ATT), Gesundheitsdaten, Kinder, Standort, geistiges Eigentum, Glücksspiel, VPN, MDM, Verhaltenskodex |
| 6 Pflege (kein Apple-Guideline-Abschnitt) | Bewertungen beantworten mit Vorlagen, „Was ist neu"-Texte, Support-Kanal und öffentliche Links, Abrechnung und Erstattungen, Datenanfragen und Kontolöschung nach der Freigabe, Störungskommunikation, Versionspflege, Ton und Dark Patterns, Pflegeplan |

Dazu kommt ein Schnellscan-Skript, das ein Projekt in Sekunden nach bekannten Mustern durchsucht: private APIs, hartcodierte Schlüssel, externe Checkout-URLs, fehlende oder vage Purpose-Strings, im nativen Code genutzte, aber nicht deklarierte Required-Reason-APIs, Aufrufe von KI-Diensten Dritter, Tracking-SDKs ohne ATT, Kontoerstellung ohne Kontolöschung, Drittanbieter-Login ohne Alternative, In-App-Käufe ohne Wiederherstellung, Android-Verweise, Hintergrundmodi, OTA-Update-Konfiguration und Debug-Reste.

## Installation

### Claude Code

```bash
git clone https://github.com/GodModeAI2025/Appstore-Review.git ~/.claude/skills/app-store-freigabe-check
```

Alternativ das Repository in ein Projekt unter `.claude/skills/app-store-freigabe-check/` legen, dann gilt der Skill nur dort.

### Cowork / Claude.ai

Die Datei `SKILL.md` zusammen mit den Ordnern `references/` und `scripts/` als Skill hochladen bzw. das Repository als ZIP importieren. Alle Verweise innerhalb des Skills sind relativ, der Ordnername ist frei wählbar.

### Andere Agenten

Jeder Agent, der Skills im SKILL.md-Format liest (Cursor, Windsurf, Codex u. a.), kann das Repository als Skill-Verzeichnis einbinden.

## Nutzung

Den Agenten im Projektverzeichnis starten und eine der folgenden Aufgaben stellen:

```
Prüfe diese App auf App-Store-Tauglichkeit.
Wird Apple das durchwinken? Schau dir besonders die Paywall an.
Apple hat uns wegen Guideline 5.1.1(v) abgelehnt – was fehlt?
Ist ATT bei unserem SDK-Setup nötig?
Prüfe die Purpose-Strings und das Privacy-Manifest.
Wir bauen Chat mit Bildupload – was verlangt Apple dafür?
Formuliere eine Antwort auf diese Bewertung: „Seit dem Update stürzt die App beim Export ab.“
Schreib den Was-ist-neu-Text für Version 2.4 aus dem Changelog.
Ein Kunde verlangt Auskunft nach DSGVO – was muss ich beachten?
```

Der Schnellscan lässt sich auch direkt aufrufen:

```bash
python3 scripts/schnellscan.py /pfad/zum/projekt
python3 scripts/schnellscan.py /pfad/zum/projekt --json
```

Die Ausgabe ist eine Rohliste und ersetzt nicht die Bewertung im Kontext.

## Aufbau

```
app-store-freigabe-check/
├── SKILL.md                    Ablauf, Risikostufen, Fehlurteile, Umgang mit Ablehnungen
├── README.md
├── scripts/
│   └── schnellscan.py          musterbasierter Rohscan (Python 3, keine Abhängigkeiten)
└── references/
    ├── befund-vorlage.md       verbindliche Berichtsstruktur
    ├── 1-sicherheit.md
    ├── 2-leistung.md
    ├── 3-geschaeft.md
    ├── 4-design.md
    ├── 5-recht.md
    └── 6-pflege.md
```

## Grenzen

Der Skill ersetzt keine Rechtsberatung zu DSGVO, COPPA, Finanz- oder Glücksspielrecht und prüft kein Design gegen die Human Interface Guidelines. Die Pflege-Texte aus Modul 6 sind Entwürfe; senden und veröffentlichen müssen sie Menschen. Metadaten in App Store Connect kann er nicht einsehen; Beschreibung, Screenshots, Altersfreigabe-Fragebogen und Review-Notizen müssen dem Agenten bei Bedarf mitgegeben werden.

## Lizenz

Privates Forschungs- und Schulungsprojekt. Für den eigenen Skill gilt die [MIT-Lizenz](LICENSE).

## Nutzung und Haftung

Mit der Veröffentlichung meiner Beiträge übernehme ich **keine Garantie** für Fehlerfreiheit, Sicherheit oder Eignung für einen bestimmten Zweck. Ich verpflichte mich damit auch nicht zu Support, Wartung oder Updates.

Bei **leichter Fahrlässigkeit** hafte ich nur für die Verletzung wesentlicher Vertragspflichten. Wesentlich sind Pflichten, die eine ordnungsgemäße Durchführung des Vertrags erst ermöglichen und auf deren Einhaltung die andere Vertragspartei regelmäßig vertrauen darf. Der Ersatz ist dann auf den bei Vertragsschluss vorhersehbaren, vertragstypischen Schaden begrenzt.

Diese Grenzen gelten **nicht** bei Vorsatz, grober Fahrlässigkeit, Schäden aus der Verletzung von Leben, Körper oder Gesundheit, arglistig verschwiegenen Mängeln oder im Umfang einer übernommenen Garantie. Dieselben Regeln gelten für das Verhalten meiner gesetzlichen Vertreter und Erfüllungsgehilfen.

Zwingende gesetzliche Ansprüche, insbesondere aus der Produkthaftung, bleiben unberührt. Diese Hinweise ändern keine Lizenz und erweitern meine Haftung nicht.

[Impressum](https://godmodeai2025.github.io/MarkZimmermann/#haftung)
