<p align="center"><img src="./assets/thumbnail.png" alt="U1Deck — four Snapmaker U1 toolheads and filament spools on Stream Deck" width="960"></p>

# U1Deck

**Your Snapmaker U1, at a glance on Stream Deck.**

Version **1.0.0** is prepared for owner checks and Elgato Marketplace review. It has not yet been submitted or approved. This repository is the public showcase and documentation; the proprietary plugin source is not published here.

U1Deck adapts the BambuDeck visual language to the U1's four toolheads, with an orange and white identity, matching filament spools and freely arranged actions. Communication uses the printer's local Moonraker interface.

## Four heads, four filaments

<img src="./assets/gallery-01-four-toolheads.png" alt="Four toolhead views with matching filament spools beneath them" width="960">

- Watch each head's temperature, mounted or parked state and reported filament colour.
- Open a head's details with a key press, then return to your personal layout.
- See RFID properties and maintenance counters when the U1 reports them. Nominal RFID weight is not remaining filament.

## Filament controls on the keys

<img src="./assets/gallery-02-filament-controls.png" alt="On-key head selection and separate load and unload controls" width="960">

Select one or several heads directly on Stream Deck. Confirm a load or unload operation; selected heads run sequentially. The busy indicator follows the active head. Stop Next cancels the remaining sequence after the active head finishes. Filament procedures require an idle printer and are blocked in printing, paused or unknown states. The chamber light toggles with one press.

## Live Build and camera

<img src="./assets/gallery-03-live-build.png" alt="Actual Live Build renderer showing illustrative G-code across four keys" width="960">

Live Build reads supported G-code and reconstructs the geometry as completed layers accumulate. The expanded view spans four keys and supports saved quarter-turn rotation. Unsupported geometry reports an error instead of inventing a model.

Camera keeps a live thumbnail on its key and can expand to **4, 9, 12 or 15 keys**, reduced when the LCD layout is smaller. One local image source is shared by the visible camera keys for each printer. The current target is up to five acquisitions per second; the printer's image production and network determine the actual rate. There is no guaranteed frame rate and no 10/15-fps claim.

## Your layout, your printers

<img src="./assets/gallery-04-your-layout.png" alt="Illustrative layouts assigned to two independently registered U1 printers" width="960">

Register multiple U1 printers and choose the printer assigned to each key. With several printers registered, press a Printer Status key to start assigning newly added keys to that U1; Save or a second press ends assignment. Existing key assignments are preserved.

Detail layouts are bundled with the plugin and selected automatically for the available LCD grid. No manual profile import or imposed home arrangement is needed. Back restores the previous layout. Pagination appears only when the page needs it.

## Requirements and setup

- Windows, Stream Deck **7.1 or later**, and supported LCD keys.
- A Snapmaker U1 reachable from the PC through its local Moonraker interface, normally port 7125.
- Remote cloud-only access is not implemented. A printer linked to Snapmaker Cloud still needs local API reachability for U1Deck.
- Detail profiles target supported LCD grids. Pedals, dials and controllers without LCD keys are outside their scope. Physical validation of every model is not claimed.

Start with **Printer Status**, enter the local printer address and a custom name, and wait for READY. Add any actions where you want them. See the [setup guide](./docs/SETUP.md) and [action catalogue](./docs/FEATURES.md).

## Validation and release status

The software checks cover **107 tests**, **252 SVG/PNG render variants** and **591 LCD profile formats**. SDK/Edge integration uses a real U1 for telemetry and camera and a simulated profile host. A second unreachable address checks multi-printer isolation; two physical U1 printers have not been tested together.

The owner has confirmed connection and Live Build on a physical Stream Deck. This candidate still needs the owner's final physical checks. Recent physical validation of every head/combination for sequential load/unload is not claimed. Neither scene-to-screen latency nor physical Stream Deck responsiveness at true 10/15 fps has been measured.

The gallery uses actual plugin renderers with clearly labelled illustrative values and original illustrative G-code. It is not a photograph of a complete physical Stream Deck layout. See [visual provenance and AI assistance](./docs/VISUAL-ASSETS.md).

## Documentation and support

- [Setup](./docs/SETUP.md)
- [Available actions](./docs/FEATURES.md)
- [Release notes](./docs/RELEASE-NOTES.md)
- [Privacy and local data](./docs/PRIVACY.md)
- [Visual provenance](./docs/VISUAL-ASSETS.md)
- [Report an issue](https://github.com/rmncld/U1Deck/issues)

## Independence

U1Deck is an independent integration by LEMYO. It is not affiliated with or endorsed by Snapmaker or Elgato. Product names and trademarks belong to their respective owners.