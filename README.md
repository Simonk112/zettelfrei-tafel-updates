# Zettelfrei-Tafel – Updates

Hier liegen die fertigen Update-Pakete für die **Zettelfrei-Tafel**, die Punktetafel mit 7"-Touchdisplay für den
Spieleabend.

## Update installieren

Die Tafel holt sich Updates selbst: auf dem Touchdisplay **⚙ → Updates** antippen. Dafür braucht sie nur WLAN
(**⚙ → WLAN**). Von Hand ist hier nichts zu laden oder zu installieren, und die Spielstände bleiben erhalten.

Gefällt eine neue Version nicht, führt **⚙ → Updates → „Zurück zu …“** zur vorigen.

## Welche Version ist aktuell?

| Gerät | Aktuelle Version |
|---|---|
| Raspberry Pi Zero 2 W | [neuestes Release](../../releases/latest) |

Unter [Releases](../../releases) steht zu jeder Version, was sich geändert hat.

## Was hier liegt

- **`updates.json`**: die Liste, in der jede Tafel nachsieht, welche Version für sie aktuell ist. Sie wird bei jeder
  Veröffentlichung automatisch fortgeschrieben.
- **`zettelfrei-tafel-pi-zero-2w-X.Y.Z.tar.gz`** (in den Releases): das Update-Paket.
- **`zettelfrei-tafel-X.Y.Z.tar.gz`**: dasselbe Paket unter dem früheren Namen, für Tafeln mit Version 0.3.10 oder älter.
- **`….sha256`**: die Prüfsumme zum jeweiligen Paket.

Der Quellcode und die Images für die SD-Karte liegen nicht in diesem Repository.
