# Keyfall

An ad-free piano tiles game. Play it at https://djv32175-svg.github.io/Keyfall/

- 12 built-in public-domain songs, all unlocked
- Play any song file from your phone (beat detection in the browser)
- Four levels: Easy, Medium, Hard, Extreme, with a song preview screen
- Spotify mode: genres, search and your playlists; the song plays in your Spotify
  app and tiles follow it. Tempo comes from ReccoBeats, then Deezer, with
  tap-along as a fallback. Fails pause Spotify and get a sad trombone.
- Play history and best scores per level, saved on the phone

Spotify setup: put your app's Client ID in `SP_ID` in index.html, and add
`https://djv32175-svg.github.io/Keyfall/` as a Redirect URI in the Spotify
Developer Dashboard. Uses Authorization Code with PKCE; no Client Secret.
