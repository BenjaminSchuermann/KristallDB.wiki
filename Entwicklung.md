# Entwicklung

## Technik

| Bereich | Verwendet |
|---|---|
| Sprache | Kotlin 2.1 |
| UI | Jetpack Compose, Material 3 |
| Datenbank | Room 2.6 (SQLite) |
| Navigation | Navigation Compose |
| Bilder | Coil 2, ExifInterface |
| Build | Gradle 8.11, Android Gradle Plugin 8.7 |
| Android | `minSdk 26` (Android 8.0), `targetSdk/compileSdk 35` |

## Projektstruktur

```
app/src/main/java/app/kristallkammer/
├── KristallApp.kt          Application: Datenbank, Repository, Einstellungen
├── MainActivity.kt         Navigation zwischen den Bildschirmen
├── data/
│   ├── Entities.kt         Category, Stone, StonePhoto
│   ├── Dao.kt              Datenbankabfragen
│   ├── AppDatabase.kt      Room-Datenbank
│   ├── Repository.kt       Speichern/Löschen inkl. Fotodateien
│   ├── PhotoStorage.kt     Import, Drehen, Verkleinern von Fotos
│   ├── BackupManager.kt    ZIP-Export/-Import
│   ├── Catalog.kt          Auswahllisten und Steinlexikon
│   └── Settings.kt         Währung, letzte Sicherung, Formatierung
└── ui/
    ├── ViewModels.kt
    ├── components/         wiederverwendbare Bausteine
    ├── screens/            alle Bildschirme
    └── theme/              Farben
```

## Selbst bauen

Voraussetzungen: **JDK 17** und **Android SDK** (Plattform 35, Build-Tools 35.0.0).

```bash
git clone https://github.com/BenjaminSchuermann/KristallDB.git
cd KristallDB
echo "sdk.dir=/pfad/zum/android-sdk" > local.properties
./gradlew assembleRelease
```

Ergebnis: `app/build/outputs/apk/release/app-release.apk`

### Signieren

Für eine signierte APK wird `keystore/keystore.properties` erwartet (**nicht** im Repository):

```properties
storeFile=keystore/kristallkammer.jks
storePassword=…
keyAlias=kristallkammer
keyPassword=…
```

> Updates lassen sich nur installieren, wenn die neue APK mit **demselben Schlüssel** signiert ist wie die installierte. Den Keystore daher gut aufbewahren!

## Datenhaltung

- Datenbank: `kristallkammer.db` im privaten App-Speicher
- Fotos: `files/photos/<UUID>.jpg`
- Kamera-Zwischendateien: `cache/camera/` (werden beim Start aufgeräumt)
- Nicht mehr verwendete Fotodateien werden beim App-Start entfernt (wenn älter als 24 h)

## Sicherungsformat (Version 1)

ZIP-Datei mit:

- `kristallkammer.json`
- `photos/<Dateiname>.jpg`

```json
{
  "format": 1,
  "app": "Kristallkammer",
  "exportedAt": 1796493198572,
  "categories": [
    { "id": 1, "name": "Quarze", "description": "…", "coverPhoto": "….jpg", "createdAt": 0 }
  ],
  "stones": [
    {
      "id": 1, "categoryId": 1, "inventoryNumber": 1,
      "name": "Amethyst", "mineral": "Amethyst",
      "form": "Druse / Geode", "color": "Violett",
      "weightGrams": 12.5, "lengthMm": null, "widthMm": null, "heightMm": null,
      "purity": "Leichte Einschlüsse", "transparency": "Durchscheinend", "quality": 4,
      "mohsHardness": "7", "crystalSystem": "Trigonal",
      "value": 45.0, "purchasePrice": null,
      "acquisition": "Gefunden", "acquiredFrom": null, "acquiredDate": null,
      "locality": null, "country": "Brasilien", "storageLocation": "Schachtel 3",
      "favorite": false, "notes": null, "createdAt": 0, "updatedAt": 0
    }
  ],
  "photos": [
    { "id": 1, "stoneId": 1, "fileName": "….jpg", "position": 0 }
  ]
}
```

- Zeitangaben in Millisekunden seit 1970 (UTC)
- `position: 0` = Hauptfoto
- Beim Import werden Dateinamen geprüft (nur `[A-Za-z0-9._-]`), fehlende Fotos und ungültige Verweise werden übersprungen.

## Releases

| Version | Datum | Inhalt |
|---|---|---|
| 1.0 | 05.12.2026 | Erste Version |
