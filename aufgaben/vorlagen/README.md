# Vorlagen

Dateien zum Kopieren in das Grafikprogramm im Projektordner der Lernumgebung. In der Lernumgebung liegen die Vorlagen in `aufgaben/vorlagen/`. Keine dieser Dateien ist Teil von OpenSpec.

| Datei | Zweck | Benutzt in |
|---|---|---|
| `config/01-grafikprogramm.yaml` | ersetzt den Inhalt von `openspec/config.yaml`: Kontext des Grafikprogramms aus dem Referenzprojekt (Produkt, Technik ohne Build-Schritt, Tests mit node --test und Playwright, Testumgebung, Oberfläche), dazu die Playwright-Version | Übung: OpenSpec einrichten, alle späteren Übungen |
| `config/07-grafikprogramm-module.yaml` | dasselbe und dazu den Abschnitt „Architecture“ (`src/main.js` verbindet nur, ein Modul je Werkzeug in `src/tools/`, Oberfläche in `src/ui/`), daraus kopieren die Teilnehmenden den Abschnitt „Architecture“ ans Ende von context in `openspec/config.yaml`, die rules aus Übung 6 bleiben | Übung: Umbau ohne Verhaltensänderung |

Eine Vorlage kopieren, zum Beispiel:

```bash
cp aufgaben/vorlagen/config/01-grafikprogramm.yaml openspec/config.yaml
```

`openspec init` legt eine eigene `config.yaml` an. Die Vorlage ersetzt sie.

## Lizenz

Eigene Texte stehen unter MIT.

OpenSpec, Claude Code und Playwright sind Namen oder Marken ihrer Inhaber. Dieses Material ist unabhängig von ihren Herstellern.
