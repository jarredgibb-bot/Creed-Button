THE CREED BUTTON — single-session playback prototype

1. Host index.html and icon.png together on an HTTPS static site (e.g. GitHub Pages).
2. Open the published page. Copy the exact redirect URI displayed under One-time setup.
3. At https://developer.spotify.com/dashboard create a Web API app and add that redirect URI to the app settings. Spotify Premium is required. Copy the Client ID (not the secret) into the page.
4. Connect Spotify. On iPhone add the published page to the Home Screen from Safari. If standalone login does not carry over, use Safari or connect from the Home Screen app again.
5. Open Spotify and start playback once so the phone appears as a Spotify Connect device. Return to the button, press PLAY once, keep the page in the foreground. STOP pauses early. It never repeats automatically.

The timer starts when Spotify acknowledges playback, not when audible playback begins, so timing is approximate. If iOS suspends the page, the pause may be delayed or fail; pause manually. The app does not count streams or predict Wrapped. Spotify may exclude artificial streams. No credentials are embedded; the OAuth tokens stay in local browser storage. Disconnect removes them locally; revoke access in Spotify account settings if desired.

Local syntax checked, not tested with a live Spotify account or iPhone. Use your own developer app and Spotify account.
