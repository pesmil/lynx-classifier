# Luchs-Classifier (Lynx lynx)

BirdNET-basierte Classifier zur Detektion der Paarungsrufe des Eurasischen Luchses (*Lynx lynx*).

## Modelle

| Modell | Trainingsdaten | Synthetische Rufe |
|---|---|---|
| klein, ohne synth. | 135 Segmente (3 s), | nein |
| klein, mit synth. | 1185 Segmente (3 s), | ja |
| gross, ohne synth. | 1292 Segmente (3 s), | nein |
| gross, mit synth. | 2342 Segmente (3 s), | ja |

Alle Modelle verwenden denselben Background (1882 Segmente à 3 s) und wurden mit BirdNET 2.4.0 trainiert.

## Verwendung

- BirdNET 2.4.0 (GUI oder Analyzer), Modell (`.tflite`) und die zugehörige Labels-Datei als Custom Classifier laden.
- Einstellungen: Minimum-Konfidenz 0,1, Überlappung 0 s, Bandpass 0 bis 12 kHz.
