# Clam

[English](README.md) · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md) · Français · [Nederlands](README.nl.md)

> **Suivi officiel des retours et anomalies de Clam.**
> Clam est une application Mac native payante (code source fermé, achat unique), accompagnée d’applications gratuites sur iPhone, iPad et Android. Ce dépôt sert uniquement aux guides, aux signalements de bugs, aux suggestions et au suivi des demandes. Il ne contient pas le code source de l’application.

**Clam** est un client natif et léger pour vos agents de code sur Mac Apple Silicon : utilisez **Claude**, **Codex**, **Grok Build**, **Cursor**, **Antigravity**, **DeepSeek Harness**, **GitHub Copilot**, **OpenCode** et **Pi** dans une fenêtre Swift appuyée sur un moteur Rust en arrière-plan (`clamd`). Fermer ou mettre à jour Clam n’interrompt jamais un agent en cours, les sessions en attente passent en tête, et vous pouvez inspecter les diffs, autoriser ou refuser une commande et répondre depuis iPhone, iPad ou Android.

## Télécharger Clam

| Plateforme | Prérequis | Téléchargement | Guide |
| --- | --- | --- | --- |
| **Mac** | macOS 15 ou ultérieur, Apple Silicon | [clam.day](https://clam.day/fr/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [DMG direct](https://clam.day/download?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · `brew install --cask tw93/tap/clam` | [Aide](https://clam.day/fr/help?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **iPhone & iPad** | iOS / iPadOS 18 ou ultérieur, gratuit | [App Store](https://apps.apple.com/app/id6841946043) | [Version mobile](https://clam.day/fr/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **Android** | Android 9 ou ultérieur, gratuit | [APK direct](https://clam.day/download/android?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Bêta Google Play](https://play.google.com/apps/testing/day.clam.mobile) | [Version mobile](https://clam.day/fr/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |

Créé et maintenu par [Tw93](https://github.com/tw93). Clam exécute les CLI officiels déjà installés et connectés sur votre Mac, ne lit ni ne transmet vos identifiants de connexion, et garde vos conversations en local dans SQLite.

![Clam sur Mac, iPhone et Android](https://clam.day/img/shots/devices-en.webp)

## Ce que fait Clam

| Domaine | Points clés |
| --- | --- |
| **Neuf agents, une fenêtre** | Claude, Codex, Grok Build, Cursor, Antigravity, DeepSeek Harness, GitHub Copilot, OpenCode et Pi organisés par projet, avec import des sessions CLI existantes. |
| **Validations en premier** | Les sessions en attente remontent en tête avec commande et diff intégrés. Autorisez ou refusez en un clic sur Mac ou directement depuis la notification mobile. |
| **Changer de modèle sans perdre le fil** | Quand un quota est atteint, poursuivez avec un autre modèle en gardant contexte et modifications, ou lancez une revue en lecture seule avec `clam review <agent>`. |
| **Automatisations et arrière-plan** | Planifiez des prompts toutes les heures, chaque jour ou chaque semaine, consultez les journaux en direct des tâches d’arrière-plan et repérez l’activité de votre terminal. |
| **Plusieurs Mac et hôtes Linux** | Ajoutez d’autres Mac ou serveurs Linux via SSH, basculez avec `⌃⌘[` et `⌃⌘]`, et recevez les alertes des machines en arrière-plan. |
| **Diffs et worktrees** | Tous les fichiers modifiés avec diffs ligne par ligne, suivi des commits non poussés et worktrees Git isolés. |
| **Natif et léger** | SwiftUI + AppKit et démon Rust (`clamd`) : DMG de 15,6 Mo, environ 49 Mo de mémoire à vide avec `clamd` avant projets ou sessions (davantage en usage), 0,4 s jusqu’à la première fenêtre sur M2 Pro. |

## Démarrage rapide

1. Téléchargez Clam sur [clam.day](https://clam.day/fr/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), glissez-le dans **Applications** et ouvrez-le.
2. Clam détecte automatiquement les CLI installés sur votre Mac. Installez ou connectez un agent dans **Réglages › Agent**, ou ajoutez une clé API dans **Réglages › Services de modèles**.
3. Essayez gratuitement pendant 5 jours sans créer de compte. Pour jumeler votre téléphone, installez l’app compagnon gratuite et scannez le QR code dans **Réglages › Téléphone**.

[Blog](https://clam.day/fr/blog?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Notes de version](https://clam.day/fr/releases?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Outils navigateur gratuits](https://clam.day/tools?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)

## Retours et support

- [Signaler un bug](https://github.com/tw93/Clam/issues/new?template=bug.yml)
- [Proposer une fonctionnalité](https://github.com/tw93/Clam/issues/new?template=feature_request.yml)
- [Poser une question ou discuter](https://github.com/tw93/Clam/discussions)

Les issues et discussions sont publiques. Pour les achats, clés de licence, postes ou remboursements sous 14 jours, écrivez à [hi@clam.day](mailto:hi@clam.day). Pour un problème de sécurité, utilisez le canal privé [.github/SECURITY.md](.github/SECURITY.md).

## Questions fréquentes

### Clam est-il open source ?

Non. Ce dépôt rassemble la documentation, les discussions et le suivi public des anomalies. Le code source de l’application reste privé.

### Quel est le tarif ?

Essai gratuit complet de 5 jours, puis achat unique sans abonnement. Jusqu’au 30 janvier, remise de 20 % : $15.20 pour 2 Mac ou $23.20 pour 3 Mac, au lieu de $19 et $29. Mises à jour et apps mobiles gratuites, remboursement intégral sous 14 jours via [hi@clam.day](mailto:hi@clam.day).

### Autres apps de Tw93

[Mole](https://mole.fit/fr/) · [Yado](https://yado.house/fr/) · [Pake](https://pake.run/fr) · [MiaoYan](https://miaoyan.app/fr/) · [Kaku](https://kaku.fun)
