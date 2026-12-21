<p align="center">
  <img src="assets/logo.png" alt="Gatekeeper Guest Portal" width="320">
</p>

<h1 align="center">Gatekeeper Guest Portal — Lovelace Card</h1>
<p align="center">
  <a href="https://buymeacoffee.com/rusty4" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="50">
  </a>
</p>



<p align="center"><strong>A Lovelace dashboard card for <a href="https://github.com/rusty4444/gatekeeper-ha">Gatekeeper HA</a> that provides a full UI for managing guest access tokens and toggling guest mode — all from your Home Assistant dashboard.</strong></p>

![Gatekeeper Guest Portal Screenshot](assets/screenshot.png)

## Features

- **Guest Mode toggle** — Activate/deactivate guest mode with a single switch. Shows remaining time when auto-disable is active.
- **Token management** — Create, view, and revoke guest access tokens.
- **Token creation form** — Set label, duration, entity scopes, domain scopes, and allowed services per token.
- **QR code display** — In-browser QR code generation (no external API calls) for easy sharing.
- **Guest URL sharing** — Copy-to-clipboard or native share sheet (iOS/Android).
- **Token expiry indicators** — Colour-coded status (ok / soon / expiring / revoked) with remaining time.
- **Visual editor** — Configure the card from Home Assistant, including a **Show remaining clicks** checkbox for use-limited tokens.

## Installation

### 1. Install the Gatekeeper HA Integration

This card requires the [Gatekeeper HA](https://github.com/rusty4444/gatekeeper-ha) integration to be installed first.

1. In HACS, add as a **Custom Repository**:
   - URL: `https://github.com/rusty4444/gatekeeper-ha`
   - Category: Integration
2. Download and install the **Gatekeeper HA** integration
3. Restart Home Assistant
4. Go to **Settings → Devices & Services → Add Integration**
5. Search for "Gatekeeper HA" and configure the guest page port (default: 8921)

### 2. Install the Card via HACS (recommended)

1. Add this repository as a **Custom Repository** in HACS:
   - **URL:** `https://github.com/rusty4444/gatekeeper-card`
   - **Category:** `Dashboard`

2. Search for "Gatekeeper Guest Portal" in HACS and install.

3. Add the resource to your dashboard:
   ```
   /hacsfiles/gatekeeper-card/gatekeeper-card.js
   ```
   **Type:** JavaScript Module

4. Add the card to any Lovelace view:
   ```yaml
   type: custom:gatekeeper-card
   ```

### 3. Manual Installation

1. Download `gatekeeper-card.js` from the [latest release](https://github.com/rusty4444/gatekeeper-card/releases).

2. Copy it to your `config/www/` directory.

3. Add as a resource in Lovelace (Settings → Dashboards → Resources):
   ```
   /local/gatekeeper-card.js
   ```
   **Type:** JavaScript Module

4. Add the card to any view.

## Configuration

The Home Assistant visual card editor exposes all options below. Enable **Show remaining clicks** to display `max_uses - use_count` beside each use-limited token.

```yaml
type: custom:gatekeeper-card
title: "Guest Access"                       # Card title (default: "Guest Access")
show_qr: true                               # Show QR code (default: true)
show_remaining_uses: true                   # Show remaining uses per token (default: false)
default_duration: 24                        # Default token duration in hours (default: 24)
mode_entity: binary_sensor.guest_mode_active # Entity to read guest-mode state from (default shown)
# auto_disable_after: 24                    # Optional; if unset the integration's own default applies
```

## Card Preview

The card displays:
- **Header** with title and guest mode toggle switch
- **Status banner** showing guest mode active/inactive state
- **Active Tokens** section with create/revoke controls and expiry indicators
- **Guest Access QR** section with scannable QR code, guest URL, and share/copy buttons

## Prerequisites

- Home Assistant 2023.8+ (for `return_response` service call support)

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Watch mode
npm run watch
```

The build output is written to `dist/gatekeeper-card.js`.

This project was developed with the assistance of AI tools.

## Licence

MIT
