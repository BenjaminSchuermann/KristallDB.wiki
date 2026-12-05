# Installation

## Voraussetzungen

- Android-Handy oder -Tablet mit **Android 8.0 oder neuer**
- ca. 30 MB freier Speicher (plus Platz für die Fotos – ca. 0,3–1 MB pro Foto)

## App installieren

1. Auf dem Handy die Seite **[Releases](https://github.com/BenjaminSchuermann/KristallDB/releases/latest)** öffnen.
2. Die Datei **`Kristallkammer-1.0.apk`** herunterladen.
3. Die heruntergeladene Datei antippen.
4. Android fragt beim ersten Mal, ob der Browser bzw. Dateimanager **Apps installieren darf** → *Einstellungen* → *Aus dieser Quelle zulassen* aktivieren → zurück.
5. **Installieren** antippen.

> ⚠️ Android/Google Play Protect warnt eventuell vor einer „unbekannten App“. Das ist normal, weil die App nicht aus dem Play Store kommt. Mit *Trotzdem installieren* geht es weiter.

### Alternative: per USB/WLAN mit `adb`

```bash
adb install Kristallkammer-1.0.apk
```

## App aktualisieren

Neue Version herunterladen und genauso installieren – die App wird **über die alte Version** installiert. **Alle Steine und Fotos bleiben erhalten.**

> Trotzdem vor jedem Update sicherheitshalber eine [[Sicherung]] erstellen.

## Berechtigungen

Die App braucht **keine** Berechtigungen. Fotos werden über die Kamera-App bzw. die Fotoauswahl des Systems übergeben – die App sieht also nur die Fotos, die du ausdrücklich auswählst.

## Deinstallieren

⚠️ Beim Deinstallieren werden **alle Steine und Fotos gelöscht**. Vorher eine [[Sicherung]] erstellen!
