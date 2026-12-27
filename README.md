# PowerShades cloud stub

A tiny server that stands in for the PowerShades cloud on your own network, so PoE PowerShades shades can be kept off the internet without dropping off your local control (for example the [Home Assistant integration](https://github.com/vemboy200/hass-powershades)).

> [!NOTE]
> Tested on Gen 1 shades in `listen` mode. Gen 2 is untested (see [Status](#status)).

## Why

Shades are controlled locally over UDP, but each one also keeps a TCP connection to PowerShades' server on port 60. Cutting that connection off makes the shade misbehave:

| Situation | What happened |
|---|---|
| Cloud reachable (normal) | About one short drop a day, when it reconnects |
| This stub, `listen` mode | Same as normal: one short drop a day (7-day test on two Gen 1 shades) |
| DNS block (NXDOMAIN for powershades.com) | Dropped off for ~12 s every 5-10 minutes |
| The name resolves but nothing answers (this stub was down for ~10 hours after a power cut) | Green LED blinked 4 times in a loop, but the shade stayed available |
| "Disable TCP Cloud" setting on the shade | Dropped off the network every 1-2 minutes |
| Full internet outage | Untested. The shade only reaches out to the cloud when it opens a new connection: at its daily check-in, or when its open connection breaks. So an outage that doesn't overlap one of those likely goes unnoticed. If it does overlap one, which of the rows above you'd get is unknown |

The idea here: let powershades.com resolve to a machine on your network, so the shade has something to connect to. It never needs to work, it just needs the shade to be happy enough to keep answering local commands.

This does **not** implement the PowerShades cloud. The real handshake is encrypted challenge-response (the shade adds its own random data every time), and local UDP control already covers everything, so the goal is only to keep the shade happy. Fully supporting the cloud process isn't planned, but pull requests that add it are welcome.

## Modes

| Mode | What the shade gets |
|---|---|
| `listen` (recommended, default) | A connection that accepts and never replies. Never contacts PowerShades. |
| `replay` (experimental) | A recorded server handshake played back. It fails partway, then the shade reconnects every few seconds, which keeps its LED lit. Never contacts PowerShades. Needs `replay.json` (see below). |
| `relay` | Passed through to the real PowerShades server, with every byte logged. Useful for recording and debugging. |

Set the default with `MODE` and per-shade overrides with `CLIENT_MODES` (e.g. `192.168.1.51=replay`).

## Setup

1. Give your shades fixed IPs (DHCP reservations).
2. Copy this folder to a machine that's always on (a NAS works well), edit `ALLOWED_CLIENTS` in `docker-compose.yml`, and run `docker compose up -d`. Port 60 must be free on that machine.
3. Point the shades at that machine, using one of the two methods below.
4. Shades pick it up the next time they reconnect (about once a day), or after a reboot.

### Method 1: DNS rewrite (AdGuard Home, Pi-hole or your router)

Rewrite powershades.com to the stub machine's IP **for the shades only**. With AdGuard Home, add a custom filtering rule (or a blocklist file):

```
||powershades.com^$client=192.168.1.50|192.168.1.51,dnsrewrite=192.168.1.10
```

Pi-hole and many routers can do the same with a local DNS record, though that usually applies to every device on the network. The shades are left untouched, so undoing it is just removing the rule. This is the recommended method.

The shades use whichever DNS server DHCP gives them (there's no DNS server setting on the shade itself). So if your router can hand out a different DNS server to specific devices, you can point just the shades at a DNS server that has the rewrite, such as a Pi-hole, and leave everything else on your normal DNS. Not tested here, and not every router offers per-device DHCP options.

### Method 2: Server Hostname on the shade

Each shade has a Server Hostname setting (factory value `dashboard.powershades.com` on Gen 1, `cloudserver.powershades.com` on Gen 2), which you can change with the Home Assistant integration's `powershades.set_server_hostname` action or PowerShades' Config.NET app. The shade always looks this value up through your normal DNS server, so it has to be a name that DNS can answer. Tested on Gen 1:

| Server Hostname | Result |
|---|---|
| An IP address (e.g. `192.168.1.10`) | Doesn't work. The shade sends the IP to DNS as if it were a name and gets "no such name" back. |
| An mDNS name (e.g. `nas.local`) | Doesn't work. The shade doesn't use mDNS, so the lookup fails the same way. |
| A public DNS name pointing at the stub's LAN IP (e.g. `stub.example.com` → `192.168.1.10`) | Untested. Should work, since it's an ordinary DNS answer, but some routers and DNS filters block public names that resolve to private IPs (DNS rebinding protection). |
| A public DNS name pointing at a stub reachable from the internet (a VPS, or port 60 forwarded to it) | Untested. The shade would depend on your internet connection again, and the stub's `ALLOWED_CLIENTS` would need your public IP. A Home Assistant remote URL (Nabu Casa, a Cloudflare tunnel) won't do: those only carry web traffic, and the shade uses raw TCP on port 60. |

A name your DNS server resolves to the stub machine should work, but at that point Method 1 is simpler and leaves the shades untouched. If you change the hostname anyway, the Home Assistant integration will raise a repair saying the shade isn't talking to PowerShades' servers, and a factory reset puts the original hostname back.

## What to expect

In `listen` mode the shade keeps one connection open and sends a short message about every 2 minutes, which the stub ignores. Once a day it checks in by opening a new connection (sometimes two, a couple of minutes apart). Each time:

- the shade goes unavailable for about 10-15 seconds in Home Assistant, then comes back;
- its LED turns green for 2 minutes.

Shades connected to the real PowerShades cloud do the same, so this isn't caused by the stub. In testing, one shade on the real cloud also flashed its LED several times overnight; the `listen` shades didn't.

If the stub stops (for example after a power outage, if it isn't set to restart), a redirected shade can't reach anything: its green LED blinks 4 times in a loop, which PowerShades' LED guide lists as "attempting connection to PowerShades Cloud Server". It still works locally. Use `restart: unless-stopped` (the default in this compose file) so it comes back on its own.

The server only accepts the IPs in `ALLOWED_CLIENTS`, so it can't be used as an open relay.

## Logs and viewer

Every connection is logged to `logs/relay-YYYY-MM-DD.log` (readable hexdump) and `.jsonl` (one record per chunk). A read-only viewer runs on port 8060 (`WEB_PORT`, 0 turns it off): it shows which shades are connected right now, and the log for each day. Set `SHADE_NAMES` (e.g. `192.168.1.50=Kitchen,192.168.1.51=Office`) to see names instead of IPs. The page loads nothing from the internet.

Logs can contain your shades' serial numbers or keys. Keep the viewer on your home network and scrub logs before sharing them.

## Replay mode

Record a real session first, then turn it into `replay.json`:

1. Run one shade in `relay` mode and reboot it (or wait for its daily reconnect).
2. Find the connection's start time in the log, then run `python3 make_replay.py logs/relay-YYYY-MM-DD.jsonl YYYY-MM-DDTHH:MM:SS`.
3. Uncomment the `replay.json` volume in `docker-compose.yml` and set the shade to `replay`.

Each replayed step is logged with `same_as_recording` so you can see where the shade's answers diverge.

Replay keeps the shade available, but the handshake fails within seconds and the shade reconnects, thousands of times a day. Every new connection lights the LED green for 2 minutes, so in practice the LED stays on. Use `listen` unless you're experimenting.

## Status

- [x] `listen` on Gen 1: works. Tested for 7 days on two shades: one short drop and one or two LED flashes a day per shade, the same as shades on the real cloud. The two longer drops in that time came from a power cut and unplugged network gear, and also hit a shade on the real cloud.
- [x] `replay` on Gen 1: keeps the shade available, but reconnects constantly and keeps the LED lit (see [Replay mode](#replay-mode)).
- [ ] Gen 2 shades: untested. They connect to cloudserver.powershades.com instead, which the DNS rule above also covers. Reports are welcome.

## License

The code and docs are [MIT](LICENSE). Two things inside `viewer.html` aren't:

- **The PowerShades Stub and Clottie logos and the pixel icons**: all rights reserved. Running the stub as is is fine, but please don't reuse the artwork elsewhere without asking.
- **The pixel font** is a subset of [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P), under the SIL Open Font License 1.1.

Not affiliated with PowerShades. Written with AI assistance and tested on real Gen 1 shades.
