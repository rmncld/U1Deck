# Setup

U1Deck 1.0.0 is a release candidate prepared for owner checks and Marketplace review. No approved Marketplace listing is announced yet.

1. Use Windows and Stream Deck 7.1 or later. Install the supplied `.streamDeckPlugin` candidate if you are testing it.
2. Drag **Printer Status** to an LCD key. Enter the U1's local IP address, Moonraker port (normally 7125), and a custom printer name. Select Register / Update.
3. Wait for READY. An address being saved does not mean the printer is connected.
4. Add the actions you want anywhere in your layout. Choose a head or sensor in the action's inspector when applicable.
5. Press a head, spool or another action with details to open its built-in page. Back restores the previous arrangement. Profiles are bundled and selected automatically; do not import a home profile manually.

## Camera

Camera shows a local preview on its key. Choose **Expanded view** in its inspector: 4, 9, 12 or 15 keys. The plugin reduces the size to fit a smaller LCD grid. A click opens the mosaic. Tap the image to return, or use Back where it is displayed. The physical spaces between keys remain visible.

Size selection remains available when the printer is offline. The camera target is up to five acquisitions per second; actual distinct images depend on the U1 and network. There is no guaranteed 5/10/15-fps output and no direct WebRTC player in this release.

## Multiple U1 printers

In Printer Status, select **Add U1…** and register another local address and name. Each key's **PRINTER** selector chooses its printer. With multiple printers registered, pressing a Status key starts **ASSIGNING** for new keys on that Stream Deck. Add the keys, then use Save or press Status again. Existing keys do not silently change printer.

## Filament

Use **Load / Unload Filament** to open the control page. Select the heads on the device, choose Load or Unload and confirm within the indicated period. The selected heads run one after another. **Stop Next** cancels the remaining sequence after the active head; it does not interrupt that head's procedure.

These are real printer commands. Keep the printer idle and observe its procedure. A recently completed physical test of every head/combination is not claimed for this candidate.

## Connection scope

U1Deck communicates through local HTTP/WebSocket Moonraker endpoints. Linking the U1 to Snapmaker Cloud does not provide a remote transport for this plugin. The local address must remain reachable from the PC. No Snapmaker account login or port-forwarding setup is required by U1Deck.

LCD profile variants are bundled for supported grids. Physical testing of every Stream Deck model is not claimed; pedals, dials and devices without LCD keys do not use these detail pages.
