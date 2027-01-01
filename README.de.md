# Clam

[English](README.md) · [简体中文](README.zh-CN.md) · Deutsch · [Français](README.fr.md) · [Nederlands](README.nl.md)

> **Offizieller Feedback- und Issue-Tracker für Clam.**
> Clam ist eine Closed-Source, einmalig kostenpflichtige native Mac-App mit kostenlosen Begleit-Apps für iPhone, iPad und Android. Dieses Repository dient ausschließlich Anleitungen, Fehlerberichten, Funktionswünschen und der Nachverfolgung von Problemen. Es enthält keinen Quellcode der App.

**Clam** ist ein nativer, leichter Client für Coding-Agents auf Apple-Silicon-Macs: Nutze **Claude**, **Codex**, **Grok Build**, **Cursor**, **Antigravity**, **DeepSeek Harness**, **GitHub Copilot**, **OpenCode** und **Pi** in einem Swift-Fenster mit einer eigenen Rust-Hintergrundengine (`clamd`). Das Schließen oder Aktualisieren von Clam unterbricht laufende Agents nicht, wartende Sitzungen stehen ganz oben, und du kannst Diffs prüfen, Berechtigungen freigeben und Antworten direkt auf iPhone, iPad oder Android senden.

## Clam laden

| Plattform | Voraussetzungen | Download | Hilfe |
| --- | --- | --- | --- |
| **Mac** | macOS 15 oder neuer, Apple Silicon | [clam.day](https://clam.day/de/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Direkt-DMG](https://clam.day/download?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · `brew install --cask tw93/tap/clam` | [Hilfe](https://clam.day/de/help?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **iPhone & iPad** | iOS / iPadOS 18 oder neuer, kostenlos | [App Store](https://apps.apple.com/app/id6841946043) | [Mobil-Überblick](https://clam.day/de/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **Android** | Android 9 oder neuer, kostenlos | [Direkt-APK](https://clam.day/download/android?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Google Play Test](https://play.google.com/apps/testing/day.clam.mobile) | [Mobil-Überblick](https://clam.day/de/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |

Entwickelt und gepflegt von [Tw93](https://github.com/tw93). Clam startet die offiziellen CLIs, die du lokal installiert und angemeldet hast, liest und speichert keine CLI-Anmeldedaten und hält Gespräche lokal in SQLite.

![Clam auf Mac, iPhone und Android](https://clam.day/img/shots/devices-en.webp)

## Funktionen im Überblick

| Bereich | Vorteile |
| --- | --- |
| **Neun Agents in einem Fenster** | Claude, Codex, Grok Build, Cursor, Antigravity, DeepSeek Harness, GitHub Copilot, OpenCode und Pi nach Projekt geordnet, inklusive Import früherer CLI-Sitzungen. |
| **Freigaben zuerst** | Wartende Sitzungen stehen ganz oben mit Befehls- und Diff-Karten. Mit einem Klick am Mac oder direkt in der Handy-Mitteilung erlauben oder ablehnen. |
| **Modell wechseln und weitermachen** | Ist das Limit eines Agents erschöpft, übernimmt ein anderes Modell samt Verlauf und Projektstand, oder ein zweiter Agent macht über `clam review <agent>` ein reines Lese-Review. |
| **Automationen & Hintergrundaufgaben** | Prompts stündlich, täglich oder wöchentlich automatisch ausführen, Live-Protokolle von Agent-Hintergrundbefehlen ansehen und den Status der eigenen Shell im Blick behalten. |
| **Mehrere Macs & Linux-Hosts** | Weitere Macs oder Linux-Server per SSH verbinden, mit `⌃⌘[` und `⌃⌘]` wechseln und Benachrichtigungen auch von nicht geöffneten Rechnern erhalten. |
| **Diffs & Worktrees** | Alle geänderten Dateien mit Zeilen-Diff, offenen Commits und isolierten Git-Worktrees für parallele Arbeit. |
| **Nativ & leicht** | SwiftUI + AppKit und Rust-Daemon (`clamd`): 15,6 MB DMG, rund 49 MB Leerlauf-Speicher inklusive `clamd` vor Projekten oder Sitzungen (im Betrieb mehr), 0,4 s bis zum ersten Fenster auf einem M2 Pro. |

## Schnellstart

1. Lade Clam für Mac auf [clam.day](https://clam.day/de/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), ziehe die App in **Programme** und starte sie.
2. Clam erkennt vorhandene Agent-CLIs automatisch. Fehlende Agents installierst und meldest du unter **Einstellungen › Agent** an, oder du hinterlegst einen API-Schlüssel unter **Einstellungen › Modelldienste**.
3. Alle Funktionen sind 5 Tage kostenlos testbar. Für das Telefon installierst du die kostenlose Begleit-App und scannst den QR-Code unter **Einstellungen › Telefon**.

[Blog](https://clam.day/de/blog?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Versionshinweise](https://clam.day/de/releases?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Kostenlose Browser-Tools](https://clam.day/tools?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)

## Feedback

- [Fehler melden](https://github.com/tw93/Clam/issues/new?template=bug.yml)
- [Funktion vorschlagen](https://github.com/tw93/Clam/issues/new?template=feature_request.yml)
- [Frage stellen oder mitdiskutieren](https://github.com/tw93/Clam/discussions)

Issues und Diskussionen sind öffentlich. Bei Fragen zu Kauf, Lizenzschlüssel, Gerätesitzen oder 14-Tage-Rückerstattung schreib an [hi@clam.day](mailto:hi@clam.day). Sicherheitsmeldungen bitte privat über [.github/SECURITY.md](.github/SECURITY.md).

## Häufige Fragen

### Ist Clam Open Source?

Nein. Dieses Repository enthält Anleitungen, Diskussionen und öffentliches Issue-Tracking. Der Quellcode der App ist privat.

### Was kostet Clam?

5 Tage kostenlos testen, danach einmalig kaufen statt abonnieren. Bis 30. Januar gilt 20 % Frühbucherrabatt: $15.20 für 2 Macs oder $23.20 für 3 Macs, regulär $19 und $29. Updates und mobile Apps sind kostenlos, 14 Tage volle Rückerstattung per Mail an [hi@clam.day](mailto:hi@clam.day).

### Weitere Apps von Tw93

[Mole](https://mole.fit/de/) · [Yado](https://yado.house/de/) · [Pake](https://pake.run/de) · [MiaoYan](https://miaoyan.app/de/) · [Kaku](https://kaku.fun)
