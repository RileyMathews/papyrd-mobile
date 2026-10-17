# iOS App Store screenshot candidates

Captured October 17, 2026 from the running native app, using one simulator at a
time and the project-local agent-device MCP server.

| Directory | Simulator | OS | Portrait dimensions | Images |
| --- | --- | --- | --- | --- |
| `iphone-17/` | iPhone 17 | iOS 26.4 | 1206 × 2622 | 6 |
| `ipad-pro-13-m5/` | iPad Pro 13-inch (M5) | iPadOS 26.4 | 2064 × 2752 | 7 |

These dimensions match the screenshot slots recorded in `RELEASE_BLOCKERS.md`.
All images are full-screen RGB PNGs without an alpha channel. No cropping,
resizing, device frames, or promotional overlays were applied. The simulator
status bar was normalized to 9:41 and a full battery.

## Images

Both directories contain:

- `01-library.png` — downloaded book in the local library.
- `02-browse-catalog.png` — demo OPDS catalog navigation.
- `03-author-books.png` — Edgar Wallace's catalog, with the Download or Read action.
- `04-reading.png` — Chapter I, “The Men of the Moor,” rendered in the reader.
- `05-reader-settings.png` — font-size and column controls.
- `06-chapters.png` — table of contents / chapter navigation.

The iPad directory also contains `07-reading-two-columns.png`, showing the next
two-column spread. Start with `04-reading.png` and `03-author-books.png` when
choosing the store listing; the library is intentionally sparse because only one
Edgar Wallace book was available in the demo catalog.

## Content and verification

The only book shown is **The Hand of Power by Edgar Wallace**, supplied through
`https://papyrd-demo.rileymathews.com/opds` (Project Gutenberg eBook 78508).
No Brandon Sanderson titles, covers, or author listings are included in the saved
screenshots. No credential-entry screens are included.

On both devices, the authenticated catalog was added, the Edgar Wallace feed was
browsed, the EPUB was downloaded, and Chapter I was opened. Reader settings and
chapter navigation were exercised; an additional page turn was checked on iPad.
The downloaded book was also reopened on iPhone after restarting the simulator.
Offline operation was not tested.

## Build provenance and remaining release work

- App bundle: `com.rileymathews.papyrd`.
- Source: `502641e5c50cd38ab979b5c77296648075cd0f4f`.
- Local Expo Debug/development build, marketing version `1.0.0`, using Metro.
- Reader submodule initialized at the pinned commit
  `f684c521f2be0a82ca47080673b5160b2edb378d`.

These are screenshot candidates from the local source build, **not captures or
verification of TestFlight build 1.0.0 (1)**. Compare the UI with the intended
release candidate before uploading. Nothing was uploaded to App Store Connect,
and neither the screenshot-upload tasks nor native candidate/reviewer validation
are complete. The authenticated screenshot demo does not replace the separate
no-sign-in reviewer instructions currently recorded in App Store Connect.
