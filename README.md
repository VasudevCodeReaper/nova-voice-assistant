# Nova

A voice assistant for Windows that runs on your own PC. Hold F8, say "Nova", and talk. It opens your apps and folders, finds files and searches the web, and it can only open what is on your list.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/VasudevCodeReaper/nova-voice-assistant/main/docs/img/f8.png">
  <img src="docs/img/f8.webp" width="100%" alt="The key F8 is held for half a second. Then a talk: Nova. I hear you. What would you like to do? Open my documents folder. Opening documents. Run delete everything. I only run named tasks from your config. Available tasks are start work, focus settings.">
</picture>

<sub>The answers are Nova's own, with the settings from this repository.</sub>

The speech recognition is [Whisper](https://github.com/SYSTRAN/faster-whisper), and it runs on your PC too. You need no account and no key, and your voice never leaves the computer.

## Start

You need Windows, a microphone and Python 3.11 or newer.

1. Get Nova and what it needs:

   ```powershell
   git clone https://github.com/VasudevCodeReaper/nova-voice-assistant.git
   cd nova-voice-assistant
   pip install -r requirements-whisper.txt
   ```

2. Open `nova.config.json` and delete the line `"inputDevice": 7,`. That is the author's microphone. Without the line, Nova takes your normal one.
3. Double-click `Start-Nova.cmd` and wait for "Whisper is ready". The first start downloads the speech model once, about 150 MB.

## Talk

Hold F8 for half a second, let go, and say "Nova". It answers "I hear you". Then you have a minute, and it starts again with everything you say. Leave the name out now:

| You say | Nova |
| --- | --- |
| open calculator | Opens an app from your list. |
| open my documents folder | Opens a folder from your list. |
| find budget | Looks in Desktop, Documents and Downloads, and asks before it opens the file. |
| search for trains to Delhi | Searches the web. |
| what is photosynthesis | Searches the web too. It doesn't make up an answer. |
| focus mode | Opens the Focus settings of Windows. |
| run start work | Asks. After "confirm" it opens everything you put into this task. |
| what time is it | Tells you. |
| stop listening | Ends the talk. |

## Make it yours

Everything is in `nova.config.json`: the name, the key, the apps, the folders and the search page. A new app is one line under `apps`:

```json
"visual studio code": "C:\\Users\\YOUR-NAME\\AppData\\Local\\Programs\\Microsoft VS Code\\Code.exe"
```

A task opens several things at once:

```json
"start work": {
  "say": "Starting your work setup.",
  "actions": [
    { "type": "path", "target": "documents" },
    { "type": "app", "target": "browser" }
  ]
}
```

## What it will not do

What you say is never run as a command. Nova opens only the names in your config. When it looks for a file, it skips programs and scripts. It can't delete, install or send anything.

## If something is wrong

- **It doesn't hear you.** `python -c "import sounddevice as sd; print(sd.query_devices())"` lists the microphones. Put the number of yours in as `inputDevice`. `python NovaWhisper.py --prepare` tells you which one Nova uses.
- **F8 does nothing.** Another program may use it. Choose a different `key` under `hotkey`, such as `F9` or `Right Ctrl`.
- **It misunderstands you.** Change `model` from `base.en` to `small.en`. It is slower and more exact.

## Without Python

`Nova.ps1` is the same assistant with the speech recognition that comes with Windows. Here you can say it all in one go: "Nova, open calculator".

```powershell
powershell -ExecutionPolicy Bypass -File .\Nova.ps1
```

You can also type to it. With `-DryRun` it only says what it would open:

```powershell
powershell -ExecutionPolicy Bypass -File .\Nova.ps1 -Command "Nova, search for coffee shops" -DryRun -NoSpeech
```

`test-nova.ps1` runs nine such commands and checks the answers.

[MIT licence](LICENSE)
