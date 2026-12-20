# Casualties Unknown — Standalone

A single-file build of **Casualties Unknown**: the engine, the code and all game data are inside one HTML page.
Nothing to install, no server needed.

## Download

The build is 320,862,745 bytes (306 MB), over GitHub's 100 MB limit for files in a repository, so it ships as a
release asset — see [**Releases**](https://github.com/orion222222/games/releases/latest).

    https://github.com/orion222222/games/releases/download/v1/CasualtiesUnknown-Standalone.html
    size   320862745
    sha256 7febafcc34170a0b397d221425fa39c0637761564e1f1fb2572b14f43c6ead73

## Running it

Open it in Chrome or Edge. It needs WebGL and about 300 MB of free memory while it unpacks. If it won't start from
`file://`, serve the folder with `python3 -m http.server 8000`.

## What is inside

309 `<script type="application/octet-stream" data-asset="…" data-part="…">` blocks, each a base64 slice of a
gzip-compressed asset: loader 20,680 B (JS), framework 385,130 B (JS), code 21,125,705 B (wasm), data
250,706,809 B. The boot script decodes them, checks each SHA-256 from `asset-manifest`, and starts the engine from
Blob URLs. No network access.

## Known issues

- Lighting is wrong in this build.
- 
