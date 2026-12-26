# Grim Sweeper

A Downloads checker for The Sims 2, for Windows and Mac. It reads your `Downloads` folder, finds the files that fight each other, are broken or are not installed, and shows everything in a report in your browser. It never deletes anything: files are only moved, unzipped or put back when you press a button.

Version 0.35. Made by Yavive Herrera.

## What it finds

- **Social Worker**: broken or unreadable files, files cut short, empty packages, files made for another Sims game, archives and Sims2Packs not installed yet, files switched off or misnamed, files buried too deep or with paths too long, junk files and empty folders.
- **Mrs. Crumplebottom's Disapprovals**: mod conflicts, objects that share the same ID (same name, similar names, different names), content replaced by another file.
- **Dag Dag Duplicates**: identical files, same name with different content, identical shared pieces.
- **The Repo Man**: takes a mod out of Downloads for testing (into `Grimsweeper_Mods tested out`, keeping its folders) and puts it back.
- **Boobasnot?**: type a mod's name to see every other file that edits the same thing.
- **Wabadebadoo?**: describe a problem and get a ready prompt for an AI chat, with what the scan found about the matching files.

It also unzips archives in place (`Grimsweeper_rars`), moves empty packages out (`Grimsweeper_empty`) and, on Windows, installs Sims2Pack files through the Sims2Pack Clean Installer (`GrimSweeper_Sims2Packs`).

Languages: English, Español, Português (Brasil), Français, Deutsch, Italiano.

## How to use it

**Windows**: unzip `GrimSweeper-0.35-windows.zip` and run `GrimSweeper.exe`. A black window opens (keep it open) and your browser shows the welcome screen. Choose your language and press the button to start.

**Mac** (macOS 13 or later, Apple Silicon and Intel): unzip `GrimSweeper-0.35-mac.zip` and move `Grim Sweeper.app` to Applications. The app is signed ad hoc, so the first time macOS asks: on macOS 13 or 14 right click it and choose Open; on macOS 15 or later open it once, then go to System Settings > Privacy & Security and click "Open Anyway". Close it with "Close Grim Sweeper" at the top of the report.

The program finds the Downloads folder of the Ultimate Collection, the Legacy Collection, the disc versions and the Mac Super Collection by itself. You can also drag a folder onto `GrimSweeper.exe`.

## How to build it

Needs Go 1.24 or newer. The Go code uses only the standard library.

1. Copy every file from `SOURCE.md` into a folder, keeping the names and subfolders.
2. Put the four asset files in an `assets` folder (see "Files not included").
3. Build:

**Windows**

    GOOS=windows GOARCH=amd64 go build -trimpath -ldflags "-s -w" -o GrimSweeper.exe .

To give the exe its icon, first make `rsrc_windows_amd64.syso` in the source folder with the tool in `tools/mkrsrc` (it takes square PNG files of the logo at 16, 24, 32, 48, 64, 128 and 256 pixels):

    go run ./tools/mkrsrc rsrc_windows_amd64.syso i16.png i24.png i32.png i48.png i64.png i128.png i256.png

Go picks the `.syso` file up by itself when it builds for Windows.

**Mac**

    sh build_mac.sh

It builds one app for Apple Silicon and Intel. On a Mac it uses Apple's `lipo` and `codesign`; elsewhere it uses `rcodesign` (`cargo install apple-codesign`). It needs `app.icns` (see below) next to `Info.plist`.

**Other command line options**

    GrimSweeper -dir "path to Downloads"     check this folder
    GrimSweeper -out report.html             where to save the plain copy of the report
    GrimSweeper -no-open                     scan in the window and only save the report
    GrimSweeper -no-browser                  run the live report without opening a browser

## What each file does

- `main.go`: start up, finding the Downloads folder, version number.
- `scan.go`: all the checks.
- `dbpf.go`: reads Sims 2 package files (DBPF index 7.1 and 7.2, QFS compression).
- `names.go`: how alike two file names are (for the Same ID sections).
- `index.go`: the per file findings used by Boobasnot? and Wabadebadoo?.
- `report.go`: the report page, its look, its screens and button bar.
- `ask.go`: Wabadebadoo?, the AI prompt maker.
- `conflict.go`: Boobasnot?, the conflict lookup.
- `live.go`: the buttons that move, unzip and install files.
- `server.go`: the local server on 127.0.0.1, file moves and saved settings.
- `welcome.go`: the welcome screen with the start button.
- `dialog.go`: the system window to choose a folder.
- `unzip.go`: unpacking zip, rar and 7z files.
- `s2pack.go`: installing Sims2Pack files with the Clean Installer (Windows).
- `assets.go`: puts the fonts and the logo inside the program.
- `i18n.go`: the language picker and all translations of the report (generated, see below).
- `lang.go`: the console messages in every language.
- `macapp.go`: what changes when it runs as the Mac app.
- `build_mac.sh`, `Info.plist`: the Mac app.
- `tools/mkrsrc/main.go`: writes the Windows icon resource.
- `i18n/`: the source of the translations. `dict.py` holds the English texts and Spanish, `tr/c1.py` to `tr/c5.py` the Portuguese, French, German and Italian texts in the same order, `rules.py` the texts with numbers, `engine2.js` the translation script. Run `python3 i18n/build.py` to write them into `i18n.go` (edit the paths at the top of the script first).

## Files not included

These are binary files, so they are not in `SOURCE.md`:

- `assets/logo.png` (192 px) and `assets/icon.png` (64 px): the Grim Sweeper logo, cropped to its content.
- `assets/civet.otf` and `assets/engravers.otf`: the fonts OPTICivet Cond Medium (text) and OPTIEngravers Old English (titles). **These fonts are commercial and licensed for personal use only. Do not publish them on GitHub or anywhere else.** For a public release, replace them with free fonts (SIL Open Font License) and change the two names in `assets.go`.
- `app.icns`: the Mac icon, made from the logo (16 to 1024 px).
- `rsrc_windows_amd64.syso`: the Windows icon, made with `tools/mkrsrc`.

## Safety and privacy

- The scan only reads files. Moves never overwrite anything and every moved file can be put back.
- The program does not connect to the internet. The report is served on your own computer (127.0.0.1) with a random key for each run, so other computers and other websites cannot use its buttons.
- Settings (test folder, Clean Installer folder, language) are saved in `GrimSweeper/settings.json` in your user settings folder.
- The AI prompt shows file and folder names from inside Downloads only, never your user name or full paths.

## Known limits

- Missing meshes and textures are not checked yet.
- "Loads last" follows the usual rule (alphabetical, loose files after subfolders), so treat it as a strong hint.
- The Mac app was built on Linux and still needs a test on a real Mac.
- Wabadebadoo? understands problem descriptions in English and Spanish; in other languages it works with file and creator names.
