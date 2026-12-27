# FotoTagLog – GPS-Logger für Android zum Geotaggen von Fotos

**Schlanker GPS-Tracker, der im Hintergrund akkuschonend deinen Weg als GPX-Datei aufzeichnet.** Damit ordnest du Fotos deiner Kamera später ihren Aufnahmeort zu. Ohne Werbung, ohne Konto, ohne Karte und Navigation.

*Lightweight GPS logger for Android: records GPX tracks in the background for photo geotagging. [English summary below](#english).*

### [⬇ Neueste Version herunterladen (APK)](https://github.com/jenoe22/fototaglog/releases/latest/download/FotoTagLog.apk)

![Hauptseite im Nacht- und Tagmodus, Tagesübersicht mit Höhenprofil](bilder/ansichten.png)

<sub>Ansichten mit simulierten Daten</sub>

## Funktionen

- **Track aufzeichnen:** läuft tagelang im Hintergrund und startet nach einem Neustart des Handys von selbst wieder. Pro Tag entsteht eine GPX-Datei.
- **Vier Modi:** Foto (alle 60 s, am sparsamsten), Wandern (alle 25 m, spätestens nach 60 s), Sport (alle 2 s) und Flug (alle 10 s, schaltet sich im Flugzeug selbst ein). Zeit- und Entfernungsabstände sind je Modus einstellbar.
- **Höhenmesser:** Höhe über dem Meer aus GPS und Barometer, an bekannten Punkten kalibrierbar.
- **Live-Anzeige:** Koordinaten, Genauigkeit, Satelliten, Tempo und GPS-Zeit zum Abgleich der Kamerauhr.
- **Auswertung pro Tag:** Strecke, Zeit in Bewegung, Tempo, Auf- und Abstieg, Höhenprofil.
- **Export:** GPX teilen oder jeden Tag automatisch in einen Ordner sichern.
- **Tag- und Nachtmodus**

## Voraussetzungen

- Android 9 oder neuer, im Emulator getestet mit Android 9, 12, 14, 15 und 16
- GPS; ein Barometer verbessert Höhe und Höhenmeter, ist aber nicht nötig

## Installieren

1. APK auf dem Handy herunterladen, öffnen und die Installation erlauben.
2. Die Einrichtungskarten in der App abarbeiten: Standort „Immer zulassen“ und Energiesparen ausschalten.
3. „Aufzeichnung starten“ antippen.

Updates: Einstellungen → „Nach Update suchen“.

## Fotos geotaggen

1. Die GPS-Zeit in der App einmal mit der Kamera fotografieren. So siehst du, wie weit die Kamerauhr abweicht.
2. GPX-Datei des Tages auf den Computer übertragen.
3. Track und Fotos in ein Programm mit GPX-Geotagging laden, z. B. ExifTool, digiKam oder Lightroom Classic, und die Zeitabweichung eintragen.

## Datenschutz

Die Tracks liegen nur auf deinem Handy und verlassen es nur, wenn du sie teilst oder in einen Ordner sicherst. Internet nutzt die App ausschließlich, wenn du nach einem Update suchst.

## English

FotoTagLog is a small, battery-friendly GPS logger for Android 9 and later. It records your location in the background and writes one GPX file per day, so you can geotag photos from any camera.

- Four recording modes: photo, hiking, sport and flight (switches on automatically), each with adjustable time and distance intervals
- Altimeter (above mean sea level) using GPS and barometer, with calibration
- Live coordinates, accuracy, satellites, speed and GPS time
- Daily statistics: distance, speed, elevation gain and elevation profile
- No ads, no account, no tracking; internet is used only when you check for updates

The app's user interface is in German.
