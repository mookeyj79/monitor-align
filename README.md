# monitor-align

A LittleBigMouse-style helper for Linux Mint, Debian and Ubuntu. It shows
real-world rulers on every screen, you slide them until they line up across the
bezels, and it writes a matching layout into the display settings so the mouse
crosses between monitors where you expect. Nothing keeps running afterwards.

```sh
./monitor-align status     # what you have, and how far off the seams are (read-only)
./monitor-align ruler      # the interactive rulers
./monitor-align help       # the full guide
./monitor-align install    # optional: link into ~/.local/bin
```

Two modes, switched with `M` in the ruler:

| mode | what it does | stored in |
|---|---|---|
| `offset` | only moves monitors; native resolution, fully sharp; exact at the middle of each seam | the desktop's own display settings (Cinnamon, GNOME) |
| `scale` | also resamples every monitor to one common DPI (`xrandr --scale`), exact along the whole seam; X11 only | a one-shot login entry that runs and exits |

Every apply has a 15-second keep/revert countdown.

Needs `xrandr`, `python3-gi`, `python3-gi-cairo` and `gir1.2-gtk-3.0`, which
Mint, Ubuntu and Debian desktops install by default.

## License

MIT - see [LICENSE](LICENSE).
