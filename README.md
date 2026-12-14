# Twingate Status GNOME Extension

A GNOME Shell extension that shows the Twingate VPN connection state in the top
bar, lists accessible resources, and opens sign-in pages when Twingate asks for
authentication.

## Features

- Panel icon reflecting the service and tunnel state
- Connect / Disconnect menu entry that starts or stops `twingate.service`
  (polkit prompts for authorization when needed)
- Connect on sign-in: starts the unit at session start when it is stopped or
  failed, e.g. after the boot-time start gave up waiting for a login
- Opens the sign-in page in the browser when Twingate asks for a login or
  re-auth, once per sign-in URL
- Signed-in user and resource list in the menu
    - resources with a browser URL open directly
    - other resources copy their address to the clipboard
    - hidden resources live in a collapsed submenu
- Opens the sign-in page when a connection from anywhere on the machine (ssh,
  curl, browser) hits a resource that needs MFA
- Settings entry in the menu
- One-time prompt when Twingate's own `twingate-desktop-notifier` user service
  is running, since both show the same sign-in prompts. "Disable Notifier"
  masks and stops it; undo with `systemctl --user unmask twingate-desktop-notifier`

## Requirements

- GNOME Shell 49 or 50
- Twingate Linux client providing the `SOCK_SEQPACKET` socket at
  `/run/twingate/auth.sock` and running as `twingate.service`

### Connecting without a password prompt

Starting a system unit needs admin authorization on most distributions, so
connect on sign-in shows a polkit prompt. To let local active sessions of
`wheel` members start and stop Twingate without one, add
`/etc/polkit-1/rules.d/50-twingate.rules`:

```js
polkit.addRule(function (action, subject) {
    if (
        action.id == 'org.freedesktop.systemd1.manage-units' &&
        action.lookup('unit') == 'twingate.service' &&
        subject.local &&
        subject.active &&
        subject.isInGroup('wheel')
    ) {
        return polkit.Result.YES;
    }
});
```

## Installation

Download or build `twingate-status@hanikesn.github.io.zip`, then:

```bash
gnome-extensions install --force twingate-status@hanikesn.github.io.zip
gnome-extensions enable twingate-status@hanikesn.github.io
```

The shell only loads a new version of an extension at session start. On
Wayland, log out and back in; on X11 you can also press `Alt+F2`, type `r`,
and press Enter.

## Development

```bash
pnpm install
pnpm run validate   # tsc, oxlint (type-aware) and oxfmt --check
pnpm run lint:fix   # apply lint autofixes
pnpm run format     # format sources with oxfmt
pnpm run build      # bundle to dist/, compile the schema, create the zip
pnpm run dist       # build and install into ~/.local/share/gnome-shell/extensions
pnpm test           # socket client tests against an in-process fake daemon
pnpm run test:live  # socket and systemd check against the real daemon
pnpm run screenshot # capture the menu in a headless shell into screenshots/
pnpm run review     # run the Shexli extensions.gnome.org review checks on the zip
```

Settings live in the GSettings schema under `src/schemas`. The zip ships only
the XML; `gnome-extensions install` and extensions.gnome.org compile it. Open the preferences with
`gnome-extensions prefs twingate-status@hanikesn.github.io`.

The build bundles the TypeScript sources with esbuild. GI and shell modules
stay external imports (`gi://…`, `resource://…`) so the bundle runs inside
GNOME Shell unchanged. `St` is imported without a version so the same bundle
works on every shell version listed in `metadata.json`.

### Trying it in a nested shell

`pnpm run shell` starts a nested GNOME Shell. It reads the same dconf
settings as the live session, so enabling the extension there enables it for
the real session as well. `scripts/screenshot.sh` shows the safe pattern: a
headless shell under its own `DCONF_PROFILE` whose `user-db` is deleted
afterwards, with the menu driven over D-Bus `Eval` in unsafe mode.

Shell logs:

```bash
journalctl -f -o cat /usr/bin/gnome-shell
```

## Protocol

Every packet on the socket is one JSON document.

Daemon to client:

| `cmd`           | Meaning                                                      |
| --------------- | ------------------------------------------------------------ |
| `status`        | `msg` is `Online`, `Offline` or `Authenticating`             |
| `status-end`    | Trailer after the initial status burst                       |
| `resources`     | Header with `content-length`; the next packet is the payload |
| `reauth`        | Re-authentication needed, `url` opens the sign-in page       |
| `login`         | Client sign-in pending, `url` opens the identity provider    |
| `auth-required` | A resource needs authentication                              |
| `auth-end`      | Authentication flow finished, `state` is the result          |

The resources payload has no `cmd` and carries `user`, `admin_url` and the
`resources` array. See `examples/resources.json`.

Client to daemon:

```json
{ "cmd": "resources" }
{ "cmd": "auth", "resource": "<resource name>" }
```

The daemon reads every packet pending on the socket into one buffer and parses
it as a single JSON document, so two commands sent back to back are both
dropped with `trailing characters at line 1 column N` in its journal. The
client keeps one command in flight and sends the next after the daemon's next
packet, or after one second if no answer comes.

## License

MIT
