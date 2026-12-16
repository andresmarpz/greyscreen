# Recording and reviewing games

Open Greyscreen and set League to **Borderless** or **Windowed**. On first launch, choose **Test recording (10 s)** to check capture before you play. Greyscreen skips TFT, replays and spectator games.

## Review a match

Open **Games** and select a match. Click an event on the timeline to watch it. Press **D** to review deaths, then add a tag or note to each one.

Greyscreen saves highlights automatically. Press **F9** during a match to save a clip yourself. Open **Clips** to find it. To change which events trigger clips, the clip length or the shortcut, open Settings with **Ctrl+,**.

## Files and storage

Each match has its own folder in `Videos\Greyscreen`:

- `game.mp4` is the full recording.
- `game.json` stores the event timeline and match details.
- `clips\` contains individual highlights.

You can change the recording folder and storage limit in Settings. To uninstall Greyscreen, open **Windows Settings > Apps**. Your recordings and settings stay on disk.

## Troubleshooting

- **Black video:** Switch out of exclusive fullscreen. On a laptop with two GPUs, set Greyscreen to **High performance** in Windows Graphics settings.
- **Yellow border:** Windows 10 may draw a border around the game. It won’t appear in the recording.
- **High CPU use:** Greyscreen falls back to software encoding if it can’t use your GPU’s H.264 encoder. Update your graphics driver and check the encoder with the CLI.

Download `greyscreen-cli.exe` from [GitHub Releases](https://github.com/andresmarpz/greyscreen/releases). Open PowerShell in the download folder.

```powershell
# Check the GPU, capture support and available encoders
.\greyscreen-cli.exe doctor

# Record the primary monitor for 10 seconds
.\greyscreen-cli.exe record --seconds 10

# Record a window by title
.\greyscreen-cli.exe record --seconds 10 --window "Window title"

# Recover an unfinished recording from its match folder
.\greyscreen-cli.exe recover "C:\path\to\game.mp4.part"
```

Settings are in `%APPDATA%\Greyscreen\settings.json`. Logs are in `%LOCALAPPDATA%\Greyscreen\logs`. Check logs for player names and local paths before sharing them.
