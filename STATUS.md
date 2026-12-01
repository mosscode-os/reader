# STATUS – Leser (`org.mosscode.reader`)

## Aktueller Stand
- Abgelöst (01.12.2026) durch den eingebauten Leser in Mosscode 0.31.0; aus `spores` entfernt, keine Weiterentwicklung.
- Version 1.2.0 (Deutsch und Englisch, Gate-ABI 0.14), im Store-Katalog `spores`. Bis 30.11.2026 als Beispiel im SDK (`examples/reader`), mit Historie hierher umgezogen.

## Offene Aufgaben
- Auf dem echten Gerät prüfen (Hardware ab 16.12.2026).

## Entscheidungen
- Eigenes Repo pro App: App-Version = Repo-Version (`app.json`, Tags `vX.Y.Z`); das SDK bleibt frei von App-Releases. Gebaut wird mit der SDK-Version, die `spores/sdk.txt` festlegt.

## Bekannte Probleme
- Keine bekannt.
