<p align="center"><img src="assets/icon.svg" alt="Network Bandwidth Calculator logo" width="160"></p>
<h1 align="center">Network Bandwidth Calculator</h1>
<p align="center"><b>Size switch ports, uplinks and WLAN access points from a client mix</b></p>
<p align="center"><b>Live:</b> <a href="https://sg303.github.io/network-bandwidth-calculator/">sg303.github.io/network-bandwidth-calculator</a></p>

![Bandwidth calculator with a recommended uplink](assets/screenshot.png)

> [!NOTE]
> Personal project, built with AI coding agents under my supervision. Review the code carefully before you use it.

## Table of Contents

- [Overview](#overview)
- [Run](#run)
- [Interface](#interface)
- [How it works](#how-it-works)
- [Tests](#tests)
- [Disclaimer](#disclaimer)
- [Status](#status)
- [License](#license)

## Overview

A small, dependency-free web tool for network engineers. Enter a typical client
mix and it estimates the bandwidth needed on switch access ports and uplinks,
the switch size, and the load on a WLAN access point, including a verdict and
the recommended number of APs. Every number updates live, so it can be used
directly in customer conversations to justify sizing decisions.

## Run

Open `index.html` in a current browser (works offline via `file://`), or serve
the folder with any static web server, e.g. `python3 -m http.server`.
There is no build step and no external request. The last inputs of each tab are
kept in `localStorage` (`nbc-wired-v1`, `nbc-wlan-v1`); "Reset" restores the
defaults.

## Interface

The standalone calculator uses English and follows the system color scheme.
On narrow screens, tap the result strip to jump to the full recommendation.
The switch view shows used and free ports, with a port diagram for up to
four switches. The WLAN view keeps all radio settings and client assignments.

In Netdeck, a same-origin iframe with `data-netdeck="system"`, `"light"` or
`"dark"` uses the host header and the German interface, or the English one
with `data-language="en"`. When space permits,
the client mix shows each row's peak demand and a bar indicating its share of
the total. The frame follows theme changes without a reload. Opening the calculator in its own window returns to the
standalone layout. Inputs are shared within the same browser origin and
are outside Netdeck backups.

## How it works

- **Client mix**: each row is a client type, a count and a per-client demand in
  Mbit/s (presets are editable). Peak demand = Σ count × Mbit/s.
- **Switch / wired**: effective uplink load = peak demand × concurrency
  (default 25%). The uplink is the smallest of 1 / 10 / 25 / 40 / 100 Gbit/s
  that carries this load; above 85% utilization the tool suggests the next
  class. The access port speed follows the largest single-client demand
  (1 Gbit/s baseline). Switch size = smallest of 8 / 12 / 24 / 28 / 48 / 52
  ports with 20% reserve; above 52 ports, several 48-port switches.
- **WLAN**: each AP is described by its radios (1–4: band/standard, channel
  width, spatial streams, signal) and every client row is assigned to one of
  them, with its own client capability (Wi-Fi 4/5/6/6E/7, 1×1/2×2/4×4,
  preset by the client type).
  The capacity follows from the signal: the SNR, entered directly or as
  RSSI minus the noise floor (−95 dBm at 20 MHz on 5/6 GHz, −90 dBm on
  2.4 GHz, +3 dB per doubling of the width), selects the highest MCS a
  typical receiver decodes (MCS 7 needs 25 dB). Radio and client use their
  common standard, width and streams; 60% of that PHY rate is usable after
  contention, overhead and retries. Defaults: 25 dB on 5/6 GHz, 15 dB on
  2.4 GHz, where interference costs more than the noise floor shows. A wider
  channel lowers the SNR by 3 dB per doubling of the width (in SNR mode the
  entered value is adjusted when the width changes). A 4×4
  radio adds 3 dB for clients with fewer streams (about one MCS step);
  MU-MIMO is not counted. 6 GHz takes only Wi-Fi 6E/7 clients.
  Effective load = peak demand × concurrency (same slider and default 25% as
  the wired tab). Each client row needs airtime = its load / its rate, and
  the airtime of a radio's clients is its utilization, so slow clients weigh
  more than their data rate suggests. A measured capacity can replace the
  derived one per radio.
- **Verdict thresholds**: utilization ≤ 60% is OK, 60–85% borderline,
  above 85% overloaded, judged on the utilization as displayed (rounded to
  0.1%). Recommended APs per radio = ⌈utilization / 60%⌉, i.e. ⌈effective
  demand / (60% × capacity)⌉. Because one AP carries all of its radios, the AP count is
  the **highest** single-radio requirement (never the sum), at least 1.
- **AP switch port** (WLAN tab): each AP gets its own port. Its load is the
  effective load of all radios with clients, each capped at its capacity,
  divided by the recommended AP count. The tool shows two speeds: the
  minimum, the smallest of 1 / 2.5 / 5 / 10 Gbit/s that carries this load at
  no more than 85% utilization, and the recommendation, which is at least the
  smallest speed that carries what the radios could deliver together (sum of
  their capacities), so that single peaks are not capped at the port. It
  names the copper cabling that reaches 100 m at the recommended speed.

## Tests

`node --test` runs the calculation tests in `test/` with Node's built-in test
runner (Node 18+, no dependencies): PHY rates against the 802.11 rate tables,
the acceptance examples from `SPEC.md`, invariants over every
radio/client/SNR combination and the migration of saved states.

## Disclaimer

All values are planning estimates based on simple, transparent assumptions.
They do not replace a site survey or a measurement.

## Status

Personal project, built with AI coding agents under my supervision. There is
no support and no stability guarantee; review the code carefully before you
rely on it. See [LICENSE](LICENSE) for the warranty terms.

## License

MIT, see [LICENSE](LICENSE).

The bundled font JetBrains Mono is licensed under the
[SIL Open Font License 1.1](assets/jetbrains-mono-LICENSE.txt).
