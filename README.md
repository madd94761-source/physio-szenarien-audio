# Szenario-Audio

600 Audiofiles (mp3), nach Level sortiert. Jeder Ordner enthaelt zwei Batches:
die 001er-Reihe und die 201er-Reihe.

| Ordner | Dateien |
|--------|---------|
| a1     | 80      |
| a2     | 120     |
| b1     | 140     |
| b2     | 140     |
| c1     | 120     |

Privates Material, nicht zur Weitergabe.

## Datendateien

- `scenarios_final.json` - 300 Szenarien (a1_001 bis c1_060): Transkript (`lines`), Titel, Level, Umgebung, Sprecher und je sechs Fragen mit Optionen, richtiger Antwort (`correct_index`) und Erklaerung.
- `Szenarien_300_Neue.json` - 300 Szenarien (a1_201 bis c1_260), gleicher Aufbau.

Das Feld `audio_file` verweist auf die jeweilige mp3, Format `<level>/<scenario_id>.mp3`.
