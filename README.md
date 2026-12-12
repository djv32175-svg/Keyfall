# Keyfall

An ad-free piano tiles game. Play it at https://djv32175-svg.github.io/Keyfall/

- 12 built-in public-domain songs, all unlocked
- Play any song file from your phone (beat detection in the browser)
- Spotify mode: search a song, it plays in your Spotify app, tiles follow it.
  Tempo is tapped once per song and remembered on the phone.

Spotify setup: put your app's Client ID in `SP_ID` in index.html, and add
`https://djv32175-svg.github.io/Keyfall/` as a Redirect URI in the Spotify
Developer Dashboard. Uses Authorization Code with PKCE; no Client Secret.
