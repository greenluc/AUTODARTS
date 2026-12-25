# Dartly Arena

Dartly Arena ist ein browserbasiertes Dartboard-Projekt mit einer Kamera-App und einem separaten KI-Trainer. Die Kamera-App erkennt Dartspitzen und berechnet Treffer über kalibrierte Kameras. Der Trainer dient dazu, Bilder und Spitzen-Annotationen zu prüfen, zu korrigieren und ein Tip-only-Modell zu trainieren.

## Projektdateien

| Datei | Zweck |
|---|---|
| [`index.html`](index.html) | Gateway mit Links zur Kamera-App und zum Trainer |
| [`camera_tablet.html`](camera_tablet.html) | Kameraansicht, Kalibrierung, Triangulation, Trefferbild und Datensatzaufnahme; Version 1.12 |
| [`ai_trainer.html`](ai_trainer.html) | Bilder prüfen, annotieren, kalibrieren und ein Modell trainieren; Trainer-Version 1.4 TIP-ONLY |
| `darts-dataset_tiponly.zip` | Beispiel-Datensatz, sofern die Datei im Projektordner vorhanden ist |

Die Seiten sind eigenständige HTML-Dateien. Ein Build-Schritt oder Paketmanager ist nicht erforderlich. Lege die drei HTML-Dateien in denselben Ordner. Das Gateway verlinkt auf die kurzen Dateinamen.

## Starten

Für den Kamerazugriff empfiehlt sich ein aktueller Browser wie Chrome oder Edge und ein sicherer Ursprung. Lokal lässt sich das Projekt mit Python starten:

```bash
cd /pfad/zum/projekt
python3 -m http.server 8000
```

Öffne danach `http://localhost:8000/index.html`. Alternativ kannst du die Dateien auf einem statischen Webhost wie GitHub Pages bereitstellen. Die Kamera-App benötigt eine Browserfreigabe für die angeschlossenen Kameras. Wähle oder aktiviere die Kameras in der Kameraansicht und kalibriere jede verwendete Kamera am Dartboard.

Der Trainer lädt TensorFlow.js und JSZip über externe CDNs. Die automatische Board-Kalibrierung verwendet OpenCV.js und benötigt dafür Internetzugriff. Auch Schriftarten können extern geladen werden.

## Typischer Ablauf

1. Öffne über das Gateway die Kamera-App.
2. Verbinde und kalibriere die verwendeten Kameras. Die Triangulation kombiniert die aktiven Kameraperspektiven.
3. Wirf die Darts. Treffer erscheinen im Trefferbild und in der Wurfliste.
4. Prüfe erkannte Treffer. Klicke auf eine der drei Dart-Kacheln oder auf einen Treffer in der Wurfliste, um den Score zu korrigieren. Unterstützte Eingaben sind zum Beispiel `S20`, `D20`, `T20`, `25`, `50` und `Out`.
5. Öffne den Datensatzbereich und exportiere die Aufnahmen als ZIP.
6. Öffne den KI-Trainer und lade die ZIP-Datei. Prüfe die Annotationen im Editor und bestätige die richtigen TRAIN-Bilder mit „Geprüft“.
7. Trainiere und bewerte das Modell im Trainer. TEST-Bilder dienen der Bewertung und werden nicht fürs Training verwendet.

Eine Korrektur im Trefferbild passt Trefferpunkte, Summen, Trefferhistorie und Statistik an. Eine Dart-Korrektur wird in der Korrekturstatistik nur einmal gezählt, auch wenn derselbe Treffer danach erneut angepasst wird.

## Datensatz und ZIP-Übergabe

Die automatische Datensatzaufnahme ist in der Kamera-App standardmäßig aktiviert. Bei einer abgeschlossenen Aufnahme wird ein einzelner Screenshot aus einer zufällig gewählten aktiven Kamera gespeichert. Die erkannten Spitzen-Markierungen werden in das Bild eingezeichnet. Die Triangulation kann weiterhin mehrere Kameras verwenden; für den Trainingsdatensatz wird nur dieser eine Screenshot abgelegt.

Der ZIP-Export enthält unter anderem:

- Bilder in `images/train/` oder `images/val/`.
- Tip-only-Labels im YOLO-Format unter `datasets/darts/labels/`.
- Bildmetadaten unter `datasets/darts/meta/`.
- `annotations.json` mit Bildpfaden, Spitzenkoordinaten, Aufnahmegruppen und Kamera-Metadaten.
- `calibration.json` sowie Kalibrierinformationen in den Annotationen. Kalibrierungen enthalten bis zu 19 Boardpunkte.
- `datasets/darts/data.yaml` und eine README im Archiv.

Der Trainer übernimmt Annotationen über den Bildpfad im Archiv. Die Dateinamen enthalten die erkannte Kameranummer, sodass die Bilder nach Kamera 1, 2 oder 3 zugeordnet werden können. Ältere ZIP-Formate werden weiterhin berücksichtigt, soweit sie die unterstützten Annotationen enthalten.

## Speichern und Datenschutz

Aufnahmen und Statistiken liegen zunächst im Browserprofil. Die Kamera-App speichert Trainingsbilder in IndexedDB und Einstellungen beziehungsweise Statistiken im lokalen Browserspeicher. Der Trainer verarbeitet importierte Bilder und Trainingsdaten im Browser. Für die Übergabe zwischen Apps wird die ZIP-Datei heruntergeladen und im Trainer wieder ausgewählt.

Das Löschen der Browserdaten kann lokale Aufnahmen, Kalibrierungen oder Statistiken entfernen. Exportiere wichtige Trainingsdaten deshalb als ZIP und bewahre sie außerhalb des Browserprofils auf.

## Aktueller Stand und Grenzen

Die Kamera-App führt Version 1.12. Der KI-Trainer führt weiterhin seine eigene Versionsnummer 1.4 TIP-ONLY. Der Erkennungs- und Trainingspfad ist auf Dartspitzen ausgelegt; Flights werden nicht als Trainingsklasse geführt.

Die HTML- und Inline-JavaScript-Dateien wurden auf Syntax geprüft. Der ZIP-Export wurde mit einem synthetischen Datensatz inklusive Annotation, Kamerazuordnung und 19-Punkt-Kalibrierung getestet. Eine reale Kamera, die Live-Erkennung am Dartboard und der Dateiauswahldialog in einem echten Browser wurden dabei nicht praktisch getestet. Die Erkennungsqualität hängt außerdem von Bildqualität, Kameraposition und Kalibrierung ab.
