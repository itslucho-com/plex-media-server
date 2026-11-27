# 7. Watch it on the Apple TV

1. On the Apple TV, open the **App Store**, search for **Plex** and install it.
2. Open it and choose sign in: it shows a **4-character code** (sometimes a QR code).
3. On your phone or computer, signed in to plex.tv, go to **plex.tv/link** and type the code.
4. Pick your server → **Movies** → *Tears of Steel* → **Play**.

The movie travels from the container to the Apple TV over your home network, through port **32400** (step 3). Nothing goes through the internet.

## Is it playing directly?

In Plex Web, the activity panel (*Dashboard*) shows whether a stream is **Direct Play** (the server just sends the file) or **Transcode** (the server converts it on the fly). *Tears of Steel* (H.264) should play directly. If it transcodes, set the app's playback quality to Original / Maximum.

## Free or not?

Running the server, the apps and watching on your home network is free. Watching your own media **away from home** now requires a paid Plex plan; check plex.tv for the current plans.

## Tip: recording the Apple TV screen

On a Mac on the same network: **QuickTime → New Movie Recording → choose the Apple TV** as camera and microphone, and accept the prompt on the TV. DRM-protected content won't record (your own Plex media isn't protected).
