# Flextone II Control Panel

A browser-based control panel, patch manager and backup tool for the Line 6
Flextone II guitar amp.

**[Open the app](https://xraystyle.github.io/flextone-ii-app/)**

- **Amp**: every parameter, including the ones with no front-panel control,
  mirrored live with the amp's own knobs
- **Channels**: all 36 patches by name; click one to switch
- **Library**: save patches, back up the whole amp to a `.syx` file, restore it

## What you need

- A Flextone II with MIDI in and out. Built and tested on a Flextone II XL.
- A USB-MIDI interface, connected both ways: amp MIDI OUT to interface IN, and
  interface OUT to amp MIDI IN
- Chrome or Edge on a computer. Allow MIDI access when the browser asks.

## Before you save anything

Saving to a channel and restoring write to the amp's memory. Make a full backup
first: **Library → Back up all 36 patches**.

## Running it yourself

There is no build step:

```sh
python3 -m http.server
```

Then open http://localhost:8000/.

## Support

If it's useful to you, you can [buy me a coffee](https://ko-fi.com/xraystyle).

Unofficial, and not affiliated with or endorsed by Line 6. Product names belong
to their owners. Released under the [MIT License](LICENSE).
