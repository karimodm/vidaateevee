# vidaateevee

Nuvio TV for Hisense / VIDAA TVs.

This is a build of the official open-source [NuvioWeb](https://github.com/NuvioMedia/NuvioWeb)
(Nuvio TV for Samsung Tizen and LG webOS) with an added VIDAA platform layer:

- VIDAA is treated as a TV runtime (TV performance tiers, Home row batching) instead of a desktop browser
- Remote: Back (Backspace) handling, non-standard VIDAA key codes translated, F key (fullscreen crash) suppressed
- VIDAA on-screen keyboard text reaches search and text fields
- 1920x1080 canvas requested; the vw/vh layout still fits 720p browsers
- HLS plays through the TV's native pipeline first, hls.js as fallback; direct files use the native video element
- Runtime configuration (account sync, TMDB, Trakt) is loaded live from the official Nuvio deployment, so no keys are stored here

The source changes are in `nuvio-vidaa-support.patch` (apply to NuvioWeb, then `npm run package:vidaa`).

Install on the TV as a home-screen tile with [Sidee](https://github.com/Empi9245/Sidee) pointing at
`https://l0veisintheair.github.io/vidaateevee/`.

Not affiliated with or endorsed by the Nuvio project. All credit for Nuvio belongs to its authors.
