# gladys-ecodevices-rt2

[Gladys Assistant](https://gladysassistant.com) integration for the **GCE
Electronics Eco-Devices RT2** (up to three in one installation), through its
local JSON API: indexes of the teleinformation and of the pulse counters
and of the power counters of the clamps you list (with their mode), relays (read only unless you list them), digital inputs,
pilot-wire zones of the X-4FP, X-THL sensors, the teleinformation details
(apparent power, current, tariff period) and the instant power of the posts.

- Indexes: never 0; a drop or a jump is held back until you accept it in
  two clicks.
- Pilot wire: Off and Frost protection go first, without any option; Eco and
  Comfort are off by default.
- Cost: no price to enter here; Gladys prices the 30-minute consumption of
  the indexes with the energy contract you create in Energy Monitoring >
  Contracts.
- Relays: read only unless listed in "Relays Gladys may drive".
- The API key is never written in the logs nor in `/data`.
- Each Eco-Devices keeps its devices (known by its address and port, the API
  giving no MAC address): a box at another address never gets their
  commands; another GCE product at the address (an IPX800 V4 speaks the same
  API) is checked before every command and gets none.

Never tested with a real device: its read answers come from a real RT2
(firmware 3.00.04); the commands were never tried on one.
Not affiliated with GCE Electronics.

User guide: [English](docs/en.md) · [Français](docs/fr.md).

## Development

```bash
npm install
npm test
npm run lint
npm run format:check
```

See `CLAUDE.md` (architecture, rules) and `TODO.md` (status, decisions).
Licensed under the Apache License 2.0; ported logic credited in
`THIRD_PARTY_NOTICES.md`.

GCE Electronics and its logo are trademarks of GCE Electronics. This integration is unofficial and is not affiliated with, endorsed or sponsored by GCE Electronics.
