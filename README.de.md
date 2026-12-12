[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAudit

[Ablauf und Abnahmekriterien (Englisch)](docs/WORKFLOW.md)

**NextLife-Modul.**

![NextAudit: Unabhängige Belegprüfung](assets/module-cover.webp)

## Rolle in NextLife

Prüft Nachweise und die jeweils konkrete Fassung unabhängig. Es trifft keine Freigabeentscheidungen.

### Umfang und Schutzmaßnahmen

Prüft die betreffende Fassung und die Nachweise unabhängig von der Person, die sie erstellt hat. Fehlende oder veraltete Nachweise gelten nicht als geprüft.

## Zugehörige Module

- [NextLog](https://github.com/human-centered-computing/nextlog/blob/main/README.de.md) · Protokolliert autorisierte Betriebs- und Sicherheitsereignisse. Ein Protokoll ist kein Nachweis eines Nutzens für Menschen.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.de.md) · Bewertet anhand von Rückmeldungen und weiteren Nachweisen, welchen Nutzen und welche Schäden Menschen erfahren.
- [NextReport](https://github.com/human-centered-computing/nextreport/blob/main/README.de.md) · Berichtet über freigegebene Erkenntnisse, ohne vertrauliche Details offenzulegen.
- [NextHumanAI](https://github.com/human-centered-computing/nextroadmap/blob/main/NextHumanAI/README.de.md) · Spezialisierte Unterstützung auf Basis von NextAI. Sie ordnet Nachweise, weist auf Lücken oder Widersprüche hin und trifft keine Entscheidungen.
- [NextCouncil](https://github.com/human-centered-computing/nextcouncil/blob/main/README.de.md) · Befugte Menschen legen ethische Regeln fest und entscheiden im Rahmen ihres Mandats über Projektfreigaben. NextApproval dokumentiert die Entscheidungen.

## Vorhandene Dokumentation

> Dieses öffentliche Dokumentations-Repository basiert auf der Framework-Spezifikation. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextAudit)

> **Lokalisierungsstandard:** Englisch ist die maßgebliche Standard- und Ausweichsprache; Deutsch, Türkisch und Arabisch sind obligatorische auswählbare Übersetzungen. Bestehende zusätzliche Sprachen können beibehalten werden. Siehe [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## Rolle in NextLife

![NextAudit: Unabhängige Belegprüfung. Verifizierte Befunde.](assets/module-relationships.de.svg)

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextAudit](https://github.com/human-centered-computing/nextaudit)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextContribution](https://github.com/human-centered-computing/nextcontribution) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextContribution/README.de.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.de.md)
- [NextLog](https://github.com/human-centered-computing/nextlog) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.de.md)
- [NextID](https://github.com/human-centered-computing/nextid) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.de.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.de.md)

## Zweck

NextAudit ist der NextLife-Anwendungsarbeitsbereich für manipulationserkennbare Aktivitätsprüfungen, Rechenschaftspflicht und Prüfnachweise.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextAudit-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextAudit). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.

## NextDeveloper-Integration

Erfassen Sie unabhängige Prüf- und Testnachweise für die genaue Quellrevision, den Aufgabenumfang, den Akteur, die Genehmigung und die Freigabeentscheidung. Der erstellende Akteur darf eigene Prüfergebnisse nicht ändern oder eigene Arbeit genehmigen; bewahren Sie datenschutzgerechte Prüfpfade. Die Integration ist geplant, nicht bereitgestellt.
