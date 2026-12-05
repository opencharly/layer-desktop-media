# layer-desktop-media — agent rules

> The org rulebook is the umbrella `AGENTS.md` (opencharly/opencharly). It governs this repo.
> This file adds the rules only this repo has; read the org rulebook first.

## C0 for this repo

- `/charly-selkies:desktop-media` — before editing, building or troubleshooting the `desktop-media` candy: the KDE workstation media stack (GStreamer/VLC codecs, thumbnailers, the ALSA↔PipeWire bridge), its packages and the `plan:` checks that prove them.
- `/charly-selkies:pipewire` — before changing the ALSA bridge, which routes through PipeWire.
- `/charly-selkies:ffmpeg` — before changing a codec claim: the full FFmpeg build (RPM Fusion free on Fedora, core/extra on Arch) that downstream media consumers use.
- `/charly-image:layer` — before editing any field or plan step of `charly.yml`.

## Every media claim is a check on the arch arm

*Enforces: C8.* **When:** a change adds, removes or relies on a package or file of the candy.
**Do:** state it as an observable `check:` step in the candy's `plan:` (a GStreamer `libav`/`va`
plugin `.so`, the `pipewire-alsa` package and its `/etc/alsa/conf.d/99-pipewire-default.conf`
drop-in, the `pavucontrol` and `ffmpegthumbnailer` binaries), valid on the `arch` arm it runs
on. **Done when:** `charly check box` on a box composing the candy passes every step.
*Detail:* `/charly-selkies:desktop-media`.

## No host firmware

*Enforces: C4.* **When:** a change touches the candy's packages. **Do:** keep host-firmware
packages (`alsa-firmware`, `sof-firmware`) out: the streamed VM has no physical audio hardware.
**Done when:** the candy lists neither. *Detail:* `/charly-selkies:desktop-media`.

## The gate

| Change class | Command |
|---|---|
| candy (`charly.yml`) | `charly check box <box>` on a box composing the candy (`CHARLY_REPO_OVERRIDE=github.com/opencharly/layer-desktop-media=<worktree>`), then the bed whose image stacks it |
| guidance (`*.md`) | `node scripts/check-guidance.mjs --root <worktree> --umbrella <umbrella>` reports OK |

## Where things are documented

- `charly.yml` — the `desktop-media:` candy and its `desktop-media-skill:` node.
- `.agents/skills/desktop-media/SKILL.md` — the skill `/charly-selkies:desktop-media`.
- `README.md` — what the candy provides and how to compose it.
