The Docking Bay screen provides a full interface for managing a carrier ship's docking bay berths. It allows the assigned crew member to manage docked ships, transfer supplies and energy, vent heat, and coordinate repairs.

## Access

This screen is available when the player's ship has a `DockingBay` component with berths configured. The crew position assigned to manage docking operations can use this screen.

## Berth types

Each berth has a specific function:

| Type | Function |
|------|----------|
| **Hangar** | Launch and land docked ships (fighters, shuttles, etc.). |
| **Energy** | Transfer power between the carrier and docked ships. |
| **Supply** | Transfer missiles and probes; generate supply drops. |
| **Thermal** | Vent heat from docked ships into the carrier's heat sinks. |
| **Repair** | Repair hull and system damage on docked ships (prioritizes hull vs. systems). |
| **Storage** | Placeholder; no controls currently implemented. |

The default layout provides 9 berths: 2 hangars, 1 energy, 1 supply, 1 thermal, 1 repair, and 3 storage.

## UI layout

- **Left column**: A scrollable list of berths, each showing its type and any docked ship.
- **Right column (top)**: Details of the selected berth — entity panel, missile inventory, energy, hull, probes.
- **Right column (bottom)**: Berth-specific operation controls that change based on the selected berth's type.

## Berth operations

### Hangar
- **Launch**: Deploy the docked ship from its berth.
- **Scramble hangars**: Emergency launch all ships from hangar berths (toggle to confirm).

### Energy
- **Transfer direction slider**: Choose power flow direction (`ToCarrier`, `None`, `ToDocked`).
- Displays carrier and docked ship energy levels.

### Supply
- **Missile transfer**: `‹` and `›` buttons to move missiles between the berth and carrier.
- **Probe transfer**: Buttons to transfer scan probes.
- **Generate supply drop**: Creates a supply drop in an empty supply berth (requires a docked ship with Cargo class).

### Thermal
- **Venting direction slider**: Choose heat flow direction (`ToCarrier`, `None`, `ToDocked`).
- **Per-system heat gauges**: Shows each system's current heat level with arrows indicating the direction of change.

### Repair
- **Repair prioritization slider**: Choose whether to prioritize hull repairs or system repairs when transferring repair resources.
- **Per-system health gauges**: Shows each system's current damage state.

### Storage
- No controls currently implemented.

## Moving docked ships

Ships can be moved between berths using the move controls. A progress bar shows the transfer status, and the move can be cancelled.
