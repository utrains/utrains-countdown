# Utrains Live Countdown

A full-screen "Starting soon" page for Utrains YouTube lives. It shows the event flyer with a countdown timer underneath, and you share it in Zoom before the session starts.

Everything is in one file, `index.html`, including the flyer image. You don't need a server, a build step, or an internet connection apart from loading the font.

## Run it

**On your computer:** double-click `index.html`. It opens in Chrome, and that's all you need.

**On GitHub Pages (if you want a link):**

1. Create a public repository, for example `utrains-countdown`.
2. Upload `index.html` (Add file > Upload files > Commit changes).
3. Go to **Settings > Pages**, set Source to **Deploy from a branch**, then select `main` and `/ (root)` and click Save.
4. After about a minute, the page is at `https://<your-username>.github.io/utrains-countdown/`.

## Controls

| Key | Button | What it does |
|-----|--------|--------------|
| Space | Start / Pause | Starts, pauses or resumes the timer |
| R | Reset | Puts the timer back to its full length |
| ↑ | +1 min | Adds one minute, even while it's running |
| ↓ | −1 min | Takes away one minute |
| F | Full screen | Switches full screen on or off (Esc also exits) |

The control bar and the mouse cursor hide after about 2 seconds without mouse movement. The keys keep working while they're hidden.

The timer runs for 10 minutes by default. For a different length, add `?min=` to the address, for example `index.html?min=15`.

When the timer reaches zero, the screen shows **"We're live!"** and plays a short chime.

## Sharing it on the live (Zoom)

1. Open the page in Chrome and press **F** for full screen. This hides the tabs, the address bar and the taskbar.
2. Wait about 3 seconds for Chrome's "Press Esc to exit full screen" notice to disappear.
3. In Zoom, click **Share Screen**, choose your **whole screen** (not the Chrome window), and tick **Share sound** if you want viewers to hear the chime.
4. Press **Space** to start the countdown, then leave the mouse still so the controls fade out.
5. When it says "We're live!", stop sharing and switch to your camera.

Before the real live, run a quick test in a private Zoom meeting.

## Using it for another event

The flyer is embedded in `index.html` as base64 text. To use a different flyer:

1. Prepare a 16:9 image (1280×720 or 1920×1080) and save it as JPEG.
2. Convert it to base64:
   - macOS / Linux: `base64 -i flyer.jpg | tr -d '\n' > flyer.b64`
   - Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("flyer.jpg")) > flyer.b64`
3. In `index.html`, find the two `url(data:image/jpeg;base64,...)` values: `.flyer` holds the sharp image and `.bg` holds the blurred background. Replace the text after `base64,` with the contents of `flyer.b64`. You can use the same image for both.

To change the on-screen text ("Starting soon", "The class begins in", the message on the right), edit those words directly in `index.html`. The messages shown at the end are in the `draw()` function in the script at the bottom of the file.

## Troubleshooting

- **The font looks plain:** the page loads Poppins from Google Fonts. Without internet, it falls back to the system font. It still works, it just looks slightly different.
- **No chime at the end:** browsers only allow sound after you've interacted with the page. Pressing Space to start counts, so this is rarely an issue. In Zoom, also make sure **Share sound** is ticked.
- **Full screen doesn't work:** click once inside the page, then press F. Browsers only allow full screen after a click or key press.
