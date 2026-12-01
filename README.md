# Leser

> **Abgelöst:** Ab Mosscode 0.31.0 ist der Leser fest eingebaut (`os.mosscode.reader`, EPUB und Text, siehe [mosscode](https://github.com/mosscode-os/mosscode) `apps/app_reader`). Diese Store-App ist nicht mehr im Katalog und wird nicht weiterentwickelt; sie bleibt als Beispiel für das Seiten-Widget `MC_UI_PAGE`.

Liest Textdateien (`.txt`) aus dem Ordner `/books` der SD-Karte, Seite für Seite. Ein Tipp auf die rechten zwei Drittel blättert vor, aufs linke Drittel zurück. Die Stelle in jedem Buch bleibt gespeichert, das zuletzt gelesene Buch öffnet wieder. Große Schrift (Standard) oder normale Schrift wählt man auf der Bücherliste.

| | |
| --- | --- |
| ID | `org.mosscode.reader` |
| Version | 1.2.0 (aus `app.json`; Tags `vX.Y.Z`) |
| Gate-ABI | ab 0.14 |
| Rechte | `SD` |

Zeigt: Dateien (`mc_fs_*`, Recht `SD`) und das Seiten-Widget `MC_UI_PAGE` (Gate-ABI 0.4).

Sprachen: Deutsch und Englisch (Texte in `assets/strings.txt`, Name und Beschreibung in `app.json` unter `i18n`); die App folgt der Systemsprache.

## Bauen

Braucht das [Mosscode-SDK](https://github.com/mosscode-os/sdk) (clang mit dem Ziel `wasm32`, `wasm-ld`) und das Werkzeug `spore` aus dem OS-Repo. Liegen `sdk/` und `mosscode/` neben diesem Repo oder eine Ebene höher (Arbeitsordner mit `apps/<app>`), genügt:

```sh
./build.sh            # -> build/org.mosscode.reader-1.2.0.spore
```

Sonst das SDK mit `MOSSCODE_SDK=/pfad/zum/sdk` angeben. In den Store kommt die App über den Katalog [mosscode-os/spores](https://github.com/mosscode-os/spores) (`apps/org.mosscode.reader/spore.json`), der sie aus einem festen Commit dieses Repos baut und signiert.

Zum Ausprobieren im Simulator: App entpackt nach `sd/apps/org.mosscode.reader/` legen (`app.json`, `app.wasm`) und in den Einstellungen den Entwicklermodus einschalten, siehe SDK-README.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
