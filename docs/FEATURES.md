# Available actions — U1Deck 1.0.0

- **Printer Status**: Printer model, custom name and current state. Press to reconnect with one U1, or start/save new-key assignment with multiple U1 printers.
- **Camera**: Live U1 camera image.
- **All Toolheads**: Overview of all four toolheads. Press for head details.
- **One Toolhead**: Choose one head and the information shown on this key.
- **Filament Spool**: Filament color, material or presence for a chosen head.
- **Machine Phase**: Current printer phase: idle, printing, calibration or filament operation.
- **Printer Alerts**: Active printer alerts and full messages.
- **Toolhead Maintenance**: Service counters and an optional reminder threshold.
- **Chamber Light**: One press toggles the chamber light. Displays the actual ON/OFF state.
- **Load / Unload Filament**: Select heads and run Load or Unload from the Stream Deck.
- **Print Progress**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Print Preview**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Nozzle Temperature**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Nozzle Target**: Read the reported temperature target; does not set it.
- **Bed Temperature**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Bed Target**: Read the reported temperature target; does not set it.
- **Chamber Temperature**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Part Fan Speed**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Hotend Fan Speed**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Chamber Fan Speed**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Print Speed Factor**: Read the current print speed multiplier; does not change it.
- **Print Layers**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Job Name**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Filament RFID Data**: Read nominal properties from an identified RFID spool; unavailable without RFID.
- **Toolhead Offsets / Pressure Advance**: Read current nozzle offsets or pressure advance. Does not run calibration.
- **Alert Message**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Elapsed Print Time**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Estimated Time Remaining**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Filament Used**: Separate U1 reading adapted from the supplied BambuDeck action.
- **Live Build**: Layer-synchronized G-code geometry with saved rotation.

All displayed readings depend on the U1 telemetry. RFID nominal weight is not remaining filament. Offsets and pressure advance are read-only. Bambu speed presets, AMS humidity, remaining spool quantities, auxiliary fan data and BambuBuddy are not offered.

Only Chamber Light and confirmed Load / Unload Filament send printer commands. Camera monitoring uses its existing local monitoring lease; Live Build downloads supported G-code without executing it.
