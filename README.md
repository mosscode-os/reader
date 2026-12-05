# Reader

**English** · [Deutsch](README.de.md)

> [!WARNING]
> **Never tested on real hardware.** Mosscode has so far only run in the desktop simulator and in host tests. The drivers for the M5Stack PaperMono (e-paper, touch, LoRa, NFC, power) have not run on a real device yet; hardware bring-up starts in mid-December 2026. Flashing may fail or leave the device in a state that needs recovery. Use at your own risk.

> **Superseded:** Since Mosscode 0.31.0 the reader is built in (`os.mosscode.reader`, EPUB and text, see [mosscode](https://github.com/mosscode-os/mosscode) `apps/app_reader`). This store app is no longer in the catalog and is not developed further; it remains as an example for the page widget `MC_UI_PAGE`.

Reads text files (`.txt`) from the `/books` folder on the SD card, page by page. A tap on the right two thirds turns the page forward, a tap on the left third turns back. The position in each book is saved, and the book you read last opens again. Large type (default) or normal type is chosen on the book list.

|  |  |  |  |
| --- | --- | --- | --- |
| <img src="docs/images/12-leser-im-store.png" width="200" alt="Reader in the store"> | <img src="docs/images/13-leser-buecher.png" width="200" alt="Book list"> | <img src="docs/images/14-leser-seite-1.png" width="200" alt="Reading, page 1"> | <img src="docs/images/15-leser-seite-2.png" width="200" alt="Reading, page 2"> |
| In the store | Book list | Page 1 | Page 2 |

Screenshots from the simulator, German UI, still showing the older Mosscode interface (before November 2026).

| | |
| --- | --- |
| ID | `org.mosscode.reader` |
| Version | 1.2.0 (from `app.json`; tags `vX.Y.Z`) |
| Gate ABI | from 0.14 |
| Permissions | `SD` |

Shows: files (`mc_fs_*`, permission `SD`) and the page widget `MC_UI_PAGE` (Gate ABI 0.4).

Languages: German and English (texts in `assets/strings.txt`, name and description in `app.json` under `i18n`); the app follows the system language.

## Building

Needs the [Mosscode SDK](https://github.com/mosscode-os/sdk) (clang targeting `wasm32`, `wasm-ld`) and the `spore` tool from the OS repo. If `sdk/` and `mosscode/` sit next to this repo or one level up (a working folder with `apps/<app>`), this is enough:

```sh
./build.sh            # -> build/org.mosscode.reader-1.2.0.spore
```

Otherwise point to the SDK with `MOSSCODE_SDK=/path/to/sdk`. The app reaches the store through the catalog [mosscode-os/spores](https://github.com/mosscode-os/spores) (`apps/org.mosscode.reader/spore.json`), which builds it from a pinned commit of this repo and signs it.

To try it in the simulator: put the unpacked app into `sd/apps/org.mosscode.reader/` (`app.json`, `app.wasm`) and switch on developer mode in the settings, see the SDK README.

## License

MIT, see [LICENSE](LICENSE).
