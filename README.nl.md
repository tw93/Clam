# Clam

[English](README.md) · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · Nederlands

> **Officiële feedback- en issue-tracker voor Clam.**
> Clam is een closed-source, eenmalig betaalde native Mac-app met gratis companion-apps voor iPhone, iPad en Android. Deze repository is uitsluitend bedoeld voor handleidingen, bugmeldingen, functieverzoeken en het volgen van meldingen. Ze bevat geen broncode van de app.

**Clam** is een native, lichte client voor je coding agents op Apple Silicon Macs: draai **Claude**, **Codex**, **Grok Build**, **Cursor**, **Antigravity**, **DeepSeek Harness**, **GitHub Copilot**, **OpenCode** en **Pi** in één Swift-venster op een aparte Rust-achtergrondengine (`clamd`). Clam sluiten of updaten onderbreekt geen lopende agents, wachtende sessies komen bovenaan en je kunt diffs bekijken, opdrachten goedkeuren en antwoorden vanaf iPhone, iPad of Android.

## Clam downloaden

| Platform | Vereisten | Download | Hulp |
| --- | --- | --- | --- |
| **Mac** | macOS 15 of nieuwer, Apple Silicon | [clam.day](https://clam.day/nl/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Directe DMG](https://clam.day/download?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · `brew install --cask tw93/tap/clam` | [Hulp](https://clam.day/nl/help?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **iPhone & iPad** | iOS / iPadOS 18 of nieuwer, gratis | [App Store](https://apps.apple.com/app/id6841946043) | [Mobiele app](https://clam.day/nl/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **Android** | Android 9 of nieuwer, gratis | [Directe APK](https://clam.day/download/android?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Google Play bèta](https://play.google.com/apps/testing/day.clam.mobile) | [Mobiele app](https://clam.day/nl/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |

Gemaakt en onderhouden door [Tw93](https://github.com/tw93). Clam start de officiële CLI’s die je zelf op je Mac hebt geïnstalleerd en aangemeld, leest of verstuurt nooit je CLI-inloggegevens en bewaart gesprekken lokaal in SQLite.

![Clam op Mac, iPhone en Android](https://clam.day/img/shots/devices-en.webp)

## Wat Clam doet

| Onderdeel | Mogelijkheden |
| --- | --- |
| **Negen agents in één venster** | Claude, Codex, Grok Build, Cursor, Antigravity, DeepSeek Harness, GitHub Copilot, OpenCode en Pi gegroepeerd per project, met import van eerdere CLI-sessies. |
| **Goedkeuringen voorop** | Sessies die op jou wachten staan bovenaan met opdracht- en diff-kaarten. Sta toe of weiger met één klik op Mac of direct vanuit telefoonmeldingen. |
| **Wisselen van model** | Raakt een limiet op, dan ga je verder met een ander model inclusief gesprek en wijzigingen, of vraag je via `clam review <agent>` een alleen-lezen code-review aan. |
| **Automatiseringen & achtergrondtaken** | Plan prompts per uur, dag of week, bekijk live logboeken van achtergrondopdrachten en zie via het terminalpuntje of je eigen shell nog draait. |
| **Meerdere Macs & Linux-hosts** | Verbind extra Macs of Linux-servers via SSH, schakel met `⌃⌘[` en `⌃⌘]` en ontvang meldingen van hosts die je niet open hebt staan. |
| **Diffs & worktrees** | Overzicht van gewijzigde bestanden met regel-diffs, aantallen niet-gecommitte bestanden en geïsoleerde Git-worktrees. |
| **Native & licht** | SwiftUI + AppKit met Rust-daemon (`clamd`): 15,6 MB DMG, rond 49 MB leeg geheugen inclusief `clamd` vóór projecten of sessies (meer in gebruik), 0,4 s tot het eerste venster op een M2 Pro. |

## Snel starten

1. Download Clam voor Mac via [clam.day](https://clam.day/nl/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), sleep de app naar **Apps** en open haar.
2. Clam herkent geïnstalleerde agent-CLI’s automatisch. Installeer of meld extra agents aan via **Instellingen › Agent**, of voeg een API-sleutel toe via **Instellingen › Modeldiensten**.
3. Probeer alles 5 dagen gratis zonder account. Voor je telefoon installeer je de gratis companion-app en scan je de QR-code onder **Instellingen › Telefoon**.

[Blog](https://clam.day/nl/blog?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Releases](https://clam.day/nl/releases?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Gratis browsertools](https://clam.day/tools?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)

## Feedback

- [Bug melden](https://github.com/tw93/Clam/issues/new?template=bug.yml)
- [Functie voorstellen](https://github.com/tw93/Clam/issues/new?template=feature_request.yml)
- [Vraag stellen of meepraten](https://github.com/tw93/Clam/discussions)

Issues en discussies zijn openbaar. Voor vragen over aankoop, licentiesleutels, apparaten of 14 dagen geld terug mail je naar [hi@clam.day](mailto:hi@clam.day). Beveiligingsmeldingen graag privé via [.github/SECURITY.md](.github/SECURITY.md).

## Veelgestelde vragen

### Is Clam open source?

Nee. Deze repository bevat officiële handleidingen, discussies en openbare issue-tracking. De broncode van de app is privé.

### Wat kost Clam?

5 dagen volledig gratis proberen, daarna eenmalig betalen zonder abonnement. Tot 30 januari geldt 20% vroegboekkorting: $15.20 voor 2 Macs of $23.20 voor 3 Macs, normaal $19 en $29. Gratis updates, gratis telefoon-apps en 14 dagen geld terug via [hi@clam.day](mailto:hi@clam.day).

### Meer apps van Tw93

[Mole](https://mole.fit/nl/) · [Yado](https://yado.house/nl/) · [Pake](https://pake.run/nl) · [MiaoYan](https://miaoyan.app/nl/) · [Kaku](https://kaku.fun)
