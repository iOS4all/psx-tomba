# Arabic build branch

This branch is `arabic` (the Arabic support commit, also offered upstream as a pull request) plus an automatic build:
`.github/workflows/arabic-build.yml` replays it on upstream psx-tomba `main`, applies `psxport-arabic.patch` (built-in
visual packs, art pieces, the smooth Arabic letters and the Arabic label font) on upstream psxport `main`, and
publishes the AppImage under Releases. Bring the Arabic disc (translation by abodora, @abodora2 on X).

The optional 4x title picture is not here (it is the game's art); install it as a user visual pack.
