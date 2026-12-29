# Flextone II Control Panel

A browser-based control panel, patch manager and backup tool for the Line 6
Flextone II guitar amp.

**[Open the app](https://xraystyle.github.io/flextone-ii-app/)**

<p>
  <img src="screenshots/plexi.png" width="32%" alt="Amp tab with the Marshall Plexi model selected and a gold panel">
  <img src="screenshots/soldano.png" width="32%" alt="Amp tab with the Soldano X88R model selected and a purple panel">
  <img src="screenshots/ac30.png" width="32%" alt="Amp tab with the Vox AC30 model selected and a red panel">
</p>

*Screenshots taken on an iPad in the MIDIWeb Browser app.*

- **Amp**: every parameter, including the ones with no front-panel control,
  mirrored live with the amp's own knobs
- **Channels**: all 36 patches by name; click one to switch
- **Library**: save patches, back up the whole amp to a `.syx` file, restore it

## What you need

- A Flextone II with MIDI in and out. Built and tested on a Flextone II XL.
- A USB-MIDI interface, connected both ways: amp MIDI OUT to interface IN, and
  interface OUT to amp MIDI IN. Tested with a Roland UM-ONE mk2.
- A computer with Chrome or Edge, or an iPad (below)

Allow MIDI access when the browser asks. The app then reads the amp's channels,
which changes nothing on the amp.

### On an iPad

Safari has no Web MIDI, so use the free
[MIDIWeb Browser](https://apps.apple.com/us/app/id6757226617) app. Tested on an
iPad mini (6th generation).

1. If your interface has a tablet switch, set it before plugging in. On the
   UM-ONE mk2 that's **TAB**.
2. Connect the interface with a USB-C to USB adapter.
3. Open the app's address in MIDIWeb Browser.

For gigs, save the page for offline use in MIDIWeb and test it in airplane mode
beforehand. A saved copy may not pick up later updates.

## Before you save anything

Saving to a channel and restoring write to the amp's memory. Make a full backup
first: **Library → Back up all 36 patches**.

Changes you make are temporary until you press **Save to channel…**. Each save
is read back and checked, and the last one can be undone.

## If something's wrong

| What you see | What to try |
|---|---|
| No channel names | Open the MIDI status at the top right and check both ports are set to your interface. Check both cables are connected and not swapped |
| "Muted? Amp not answering" | The amp is in tuner mode. Pick any channel to leave it |
| The panel doesn't match the amp | Press **Load** |
| Still nothing | The [MIDI input test](https://xraystyle.github.io/flextone-ii-app/web/miditest.html) shows whether anything from the amp reaches the browser |

## Running it yourself

There is no build step:

```sh
python3 -m http.server
```

Then open http://localhost:8000/.

`web/index.html` carries its own copy of the files in `data/` and `patches/` so
that it works offline. To have it read your edited files instead, delete the
`window.BUNDLED` script near the top.

## Support

If it's useful to you, you can [buy me a coffee](https://ko-fi.com/xraystyle).

Unofficial, and not affiliated with or endorsed by Line 6. Product names belong
to their owners. Released under the [MIT License](LICENSE),
except the Michroma font, which has [its own](web/michroma-OFL.txt).
