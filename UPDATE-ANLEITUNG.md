# Sanctuary-Updates

Dieses Repository veröffentlicht Update-Dateien für die Sanctuary-Haupt-App im Bereich **Releases**.

## Für Nutzer

Die Haupt-App ab Version 1.0.141 kennt den Updatekanal bereits. Die automatische Suche kann unter **Einstellungen → Updates** ein- oder ausgeschaltet werden. Eine neue Version wird erst nach Zustimmung heruntergeladen und installiert.

Version 1.0.140 kann einmalig über die vorhandene Update-Funktion aktualisiert werden: Unter **Einstellungen → Updates** diese Adresse eintragen und **Nach Updates suchen** wählen:

```
https://github.com/GwensNeonCity/Sanctuary-Updates/releases/latest/download/updates.json
```

Der Kanal funktioniert, sobald der erste Release samt Installer und `updates.json` veröffentlicht ist.

## Veröffentlichung

Jeder stabile Release verwendet einen Tag wie `v1.0.141` und enthält zwei Dateien:

- `Sanctuary-Update-1.0.141.exe`: das Update für eine bereits installierte Haupt-App.
- `updates.json`: Version, Downloadadresse und SHA-256-Prüfsumme genau dieses Installers.

Beide Dateien immer gemeinsam veröffentlichen. Der Release darf für den normalen Updatekanal nicht als Entwurf oder Vorabversion markiert bleiben. Dieses Repository enthält keine persönlichen App-Daten; der Anwendungsquellcode wird hier nicht separat veröffentlicht.
