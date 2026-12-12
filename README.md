# Noxid

Voice calls and screen sharing for small groups, connecting participants
directly to each other over [iroh](https://github.com/n0-computer/iroh).

<img src="public/noxid-main.png">

A call is voice first: you can join and only talk. Anyone can share a screen
mid-call, and everyone else sees it. Media runs on
[iroh-live](https://github.com/n0-computer/iroh-live) (Media over QUIC), with
no server in the middle.

Built for up to about six people. Every participant sends to every other one,
so upload bandwidth is what limits the size of a call.

<img src="public/noxid-call.png">

## Install

**Windows** (per user, no Administrator prompt). In PowerShell:

```powershell
irm https://raw.githubusercontent.com/neozmmv/noxid/master/scripts/install.ps1 | iex
```

Then search for "Noxid" in the Start menu.

**Linux** (x86_64):

```sh
curl -fsSL https://raw.githubusercontent.com/neozmmv/noxid/master/scripts/install.sh | sh
```

On Debian and Ubuntu this installs the `.deb` through apt, and on Fedora the
`.rpm` through dnf. Elsewhere it installs the AppImage under `~/.local` and
adds a menu entry.

The prebuilt packages need glibc 2.39 or newer: Ubuntu 24.04, Debian 13,
Fedora 40, a current Arch, or later. On older systems, build with `--local`.

**macOS** (Apple Silicon): download `noxid-macos-aarch64.dmg` from the
[latest release](https://github.com/neozmmv/noxid/releases/latest), open it
and drag Noxid into Applications.

The app is not notarized by Apple, so the first time macOS refuses to open
it. Open it once, then go to System Settings → Privacy & Security, find
"Noxid was blocked" near the bottom and click Open Anyway. After that it
opens normally. Noxid asks for the microphone on first use, and for Screen
Recording the first time you share your screen.

The Windows and Linux scripts take `--version`/`-Version` to pick a release, `--local`/`-Local`
to build from a checkout, and `--uninstall`/`-Uninstall`.

## Using it

- **Start a room** to host one. As the host you decide who comes in.
- Click **Invite people** to share either:
  - the **room code**, which anyone can use to ask to join, and you let them
    in or turn them away; or
  - an **invite**, which lets one person straight in, once, within 30
    minutes.
- **Join a room** takes either kind of code.
- When the host leaves, the next person to have joined becomes the host and
  the call carries on; the room code changes to theirs. The host can also
  choose to end the room for everyone.

### Friends

- Your **Noxid ID** is in your profile (bottom left). It is the same code as
  your room code, so share it with people you'd let knock. It also names the
  relay that reaches you, so friends connect where iroh's address lookup is
  blocked; friends keep each other's relays current whenever both are online.
  A plain 64-character ID still works for adding someone.
- **Add friend** with someone's ID sends a request. You're friends once they
  accept; until then it shows as sent, and whether it has reached them.
- There is no server holding requests: a request (or a removal) reaches the
  other person the next time you're both online, and Noxid keeps retrying
  until then.
- **Call** rings a friend into your room (starting one if you're in none).
  They have 20 seconds to pick up. Once they're in, it's an ordinary room:
  others can still knock with the room code or use an invite.
- Being friends lets nobody into a room on its own: only the host's own
  invite, carried by a ring, does.

## Custom Relay

Noxid lets you use a custom [iroh-relay](https://github.com/n0-computer/iroh/tree/main/iroh-relay). If the default iroh relays are blocked by your firewall or network (happens mostly on corporate / university networks, not residential), try using my free relay at:

```
https://relay.neozmmv.dev
```

Room codes and invites carry the host's relay, and the room shares every
member's, so people reach each other through it even on networks that block
iroh's address lookup. Codes made by this version need this version or newer
to join with.

If you talk to people on a network that blocks the default relays, turn on
**Use only this relay** in Settings, all of you. Your codes then always name
the custom relay instead of whichever default relay is closest. Calls that
can't go direct use that relay's bandwidth, and if it goes down Noxid says so
rather than quietly switching back to the default relays.

## Build from source

You need Rust 1.91 or newer and [Bun](https://bun.sh) 1.4 or newer. The
frontend is Svelte 5 in TypeScript.

Linux build dependencies (Debian and Ubuntu):

```sh
sudo apt install libasound2-dev libpipewire-0.3-dev libjack-jackd2-dev libspa-0.2-dev \
  libclang-dev nasm libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev \
  libxdo-dev libssl-dev build-essential
```

Windows needs the MSVC build tools and [NASM](https://www.nasm.us/) on `PATH`.
macOS needs the Xcode command line tools (`xcode-select --install`).

```sh
cd app
bun install
bun run tauri dev      # run the app
bun run check          # type-check the frontend
bun run tauri build    # build installers into target/release/bundle
```

## Layout

| Path | What it is |
|---|---|
| `crates/noxid-core` | Identity, rooms and invites, friends, the mesh, media. No UI |
| `crates/noxid-cli` | A development harness that drives the core from a terminal |
| `app` | The Tauri app: Rust shell in `src-tauri`, Svelte frontend in `src` |
| `scripts` | Install scripts |

To run several nodes on one machine, give each its own state directory with
`NOXID_HOME`:

```sh
NOXID_HOME=/tmp/a cargo run -p noxid-cli -- call --name a --test-mic
```

Type `help` in it for the commands.

## Releases

Pushing a tag of the form `vX.Y.Z` (for example `v0.1.0`) builds the Windows
installer, the `.deb`, the `.rpm`, the AppImage and the macOS `.dmg`, and publishes them as a
GitHub release named "Noxid vX.Y.Z", each with a `.sha256` file. The install scripts check that
hash before installing anything.

Clippy, the tests and the frontend type check run as part of that workflow,
before anything is built. If any of them fails, no release is published. They
do not run on ordinary pushes; run them locally before tagging:

```sh
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
(cd app && bun run check)
```
