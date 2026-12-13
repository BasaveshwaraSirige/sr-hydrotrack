# SR HydroTrack — Java Micro Project

SR HydroTrack is a small daily water-intake tracker demo. It displays a 2,000 ml daily goal, lets a user log 150 ml, 250 ml, or 500 ml, updates progress, lists today's entries, and can undo the latest entry. The supplied SR logo is included in the app window and in `assets/sr-hydrotrack-logo.png`.

## Important platform note

This demo uses Java Swing, so it runs as a desktop app on your Mac. It is **not an iPhone app** and cannot be installed on your friend's iPhone. To share it with her, send the project folder (or ZIP) and report for review, or show her the running demo over a video call. A real iPhone installation would require a native iOS implementation in Swift or a cross-platform framework and Apple signing/distribution.

## Run on your Mac

Requires a JDK (Java 17 or newer recommended). In Terminal, from this folder:

```sh
./run.sh
```

Or run manually:

```sh
javac -d out src/hydrotrack/HydroTrackApp.java
cp assets/sr-hydrotrack-logo.png out/sr-hydrotrack-logo.png
java -cp out hydrotrack.HydroTrackApp
```

No external dependencies are required. The demo keeps entries in memory and clears them when it closes.

## Share with your friend

1. Zip the `HydroTrack` folder.
2. Send the ZIP and `docs/PROJECT_REPORT.md` using AirDrop, Messages, Mail, or a shared drive.
3. Your friend can read the report and see the logo on iPhone. The Java desktop demo itself needs a Mac or other desktop with Java.

## Project files

- `src/hydrotrack/HydroTrackApp.java` — UI and interaction logic.
- `assets/sr-hydrotrack-logo.png` — supplied SR brand logo.
- `docs/PROJECT_REPORT.md` — student micro-project report.
- `run.sh` — compile and launch helper.
