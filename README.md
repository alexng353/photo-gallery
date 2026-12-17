# photo-gallery

A keyboard-driven culling gallery for camera shoots, served over HTTP from one
Python file and one HTML page. Marks go straight into darktable XMP sidecars,
so darktable picks them up on import.

- Each frame shows once: the camera JPEG when there is one, otherwise the RAW's
  embedded preview.
- Near-identical bursts (within 4 s, dHash within 12 bits) collapse into one
  stacked tile.
- Full-screen view with 1:1 zoom at the clicked point, drag to pan, and an
  EXIF panel.
- Full screen prefetches and decodes the next 6 and previous 2 frames at full
  size (two downloads at a time, 14 kept, starting once the frame on screen
  has loaded), so flipping shows the full image at once in a fixed box with no
  layout shift.
- While loading, the page shows a skeleton grid and a top progress bar, tiles
  shimmer until their thumbnail arrives, and full screen shows a thin bar until
  the full image is decoded.
- A darktable-style rating strip (✕ ○ 1–5): click one value or drag across a
  range. Colour chips cycle *only* → *except* → off.
- Shoots are sections you can fold.
- Sidecars changed by something else (darktable, a script) are re-read on page
  load.

## Requirements

Python 3.9+, [Pillow](https://pypi.org/project/pillow/), `exiftool`, and
`vipsthumbnail` (libvips) on `PATH`.

## Run

```bash
./photo-gallery ~/Pictures/shoot-a ~/Pictures/shoot-b      # http://127.0.0.1:19000/
./photo-gallery --host tailscale --port 19000              # folders from the shoots file
```

With no folders on the command line it reads `~/.config/photo-gallery/shoots`:
one folder per line, `#` comments allowed. Missing folders are skipped; if none
exist it exits non-zero, so a supervisor can retry until the disk is mounted.
`--host tailscale` binds the machine's tailnet IPv4.

The first run on a shoot builds 480 px thumbnails and an EXIF cache into
`~/.cache/photo-gallery/<hash of folder>/`; later starts read only new or
changed files and take about a second. Files added to a shoot appear after a
restart.
`gallery.html` is re-read on every request, so page edits need only a reload.

To run it permanently as a systemd user service, see the comments in
[`photo-gallery.service`](photo-gallery.service).

There is no authentication: anyone who can reach the port can mark frames.
Bind it to localhost or a private network such as a tailnet, never a public
address.

For HTTPS on a tailnet, put Tailscale Serve in front (tailnet only, never
Funnel), for example
`sudo tailscale serve --bg --https=19001 http://<tailnet-ip>:19000`. The page
is then a secure context, so copying uses the browser clipboard with the
already-cached full image. Saved filters and sizes are per origin, so the
HTTPS address starts with defaults.

## Keys

| Key | Action |
| --- | --- |
| `r` | reject (again to un-reject) |
| `1`–`5` · `0` | set stars · clear rating |
| `d` `f` `g` | red · green · no colour label |
| `Ctrl+Z` · `Ctrl+Shift+Z` | undo · redo |
| arrows / `hjkl` | move |
| `Space` / `Enter` / click | full screen |
| click / `z` in full screen | toggle fit ↔ 100%, drag to pan |
| `i` | EXIF panel in full screen |
| `Ctrl+C` / `Cmd+C` | copy the current photo, full size, as PNG (normal copy when text is selected) |
| `e` · `Shift+E` | expand/collapse this stack · all stacks |
| `x` | clear every filter |
| `?` | help |

Full screen keeps the photo in the address bar as `/p/<shoot>/<file stem>`
(for example `/p/2026-11-14%20tokyo%20day%202/DSC01907`), so a reload or a
shared link opens that photo again. Opening from the grid adds one history
entry and stepping replaces it, so Back closes full screen. A link into a
folded shoot or a collapsed stack unfolds or expands it; a photo the rating or
colour filter hides stays on the grid with a note.

### Copying a photo

Over HTTPS or `localhost` the page writes the PNG to the clipboard itself.
Browsers refuse that on plain HTTP, so there `POST /api/copy` has the server
put the PNG on its own Wayland clipboard with `wl-copy`. It does this only for
a browser on the same machine (loopback, or the address the server is bound
to); anywhere else the page says copy needs HTTPS, localhost, or this machine.
It also refuses any request that came through a proxy (`X-Forwarded-For`,
`X-Forwarded-Proto`, `Forwarded`, `Tailscale-Headers-Info`): behind a local
HTTPS proxy every client appears to come from this machine.
The server needs `wl-copy` and `WAYLAND_DISPLAY` for this; a systemd user unit
gets them from the user manager's environment. The clipboard is held by a
`wl-copy` process in the service, so restarting the service clears it.

## Sidecars

- The target is `<RAW>.xmp` when a RAW exists, else `<JPG>.xmp`.
- Rating `-1` is darktable's reject; `0`–`5` are stars. Colour labels use
  darktable's indices (0 red, 2 green) in `darktable:colorlabels`.
- An existing sidecar is edited in place: only the rating and the colour-label
  block change (plus the pre-cull tag below), and `darktable:history` is left
  alone. A missing sidecar gets a minimal one that darktable fills in on import.
- darktable reads sidecars only on import, or on startup with "look for
  updated XMP files" enabled.

## Pre-cull suggestions

A vision pre-cull can leave its verdict as the start of `dc:description`:
`[tag] keep|maybe|reject | reasons ...`. Until you mark that frame yourself,
the gallery treats the verdict as a suggestion:

- A suggested reject shows a dashed red outline and an `AI ✕?` badge instead
  of the greyed-out look of a real reject. The header counts these separately.
- Press `r` on it to confirm the reject. Any other mark overrides it.
- When you mark a frame, the gallery appends `, reviewed` to the tag. If the
  rating already differs from the suggestion, the frame counts as reviewed
  anyway.
- Filter chips under *pre-cull* show only, or hide, suggested rejects and
  unreviewed suggestions. Full screen shows the model's reasoning.
