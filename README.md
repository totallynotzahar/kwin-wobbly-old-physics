# kwin-wobbly-old-physics

Patches for KWin's Wobbly Windows effect after commit `ef71b9fe` (KDE Plasma 6.8.4, [BUG 525465](https://bugs.kde.org/show_bug.cgi?id=525465)).

## Why this exists

In KWin 6.8.4, `wobblywindows` was changed to run physics in fixed `10 ms` steps (`accumulatedTime >= 10ms`) instead of running once per frame.

On screens above 100 Hz (like 144 Hz, 6.94 ms per frame) this causes two things:

1. **Stutter / 60-72 FPS look:** roughly every 3rd frame doesn't reach 10 ms, so the physics step is skipped while `apply()` still draws straight from `wwi.position` with no interpolation. The window literally holds in place for an extra frame (`7ms / 7ms / 14ms`), while other effects like Magic Lamp stay at 144 Hz. In 6.8.4 `AnimationClock::tick()` also truncates delta to whole milliseconds (`6.94ms -> 6ms`), making it even choppier.
2. **Different physics feel:** even after adding control-point interpolation (which fixes the 144 Hz smoothness completely), the fixed 100 Hz step makes windows feel softer/looser than they did in 6.8.3 on 144 Hz, where drag and smoothing ran every frame.

Personally I prefer the old 6.8.3 physics feel on 144 Hz, so this repo keeps both patches around and will be updated for new KWin releases unless upstream changes it.

## Patches

- `wobblywindows-old-physics-6.8.4.patch` - reverts `ef71b9fe` cleanly. Brings back exact KWin 6.8.3 behavior (smooth 144 Hz, tighter feel, zero interpolation lag).
- `wobblywindows-interpolate-6.8.4.patch` - keeps the fixed 10 ms step from `#525465`, adds `std::lerp` interpolation on the 16 Bezier control points + local nanosecond timestamps (no `libkwin` ABI break). Smooth 144 Hz with the new physics.
- `wobblywindows-interpolate-master.patch` - minimal interpolation patch against KWin `master` (submitted upstream as [plasma/kwin!10616](https://invent.kde.org/plasma/kwin/-/merge_requests/10616), where `AnimationClock::tick()` already returns `std::chrono::nanoseconds`).

## Building on Arch / CachyOS

The included `PKGBUILD` builds `kwin 6.8.4` with the old-physics patch by default (`_mode=old`). Pass `_mode=interpolate` if you want the new physics with smooth 144 Hz interpolation instead.

```bash
git clone https://github.com/totallynotzahar/kwin-wobbly-old-physics.git
cd kwin-wobbly-old-physics
makepkg -si
# or for the new physics + interpolation:
_mode=interpolate makepkg -si
```

`PKGBUILD` defaults to `pkgrel=2.1` to match CachyOS (`cachyos-extra-v3`) so the next KWin update replaces it automatically (on vanilla Arch `extra`, set `pkgrel=2`). After installing, log out and back in (or reboot) to reload `kwin_wayland`.

## Supported versions

- KWin `6.8.4-2` / `6.8.4-2.1` (includes Arch's `610e4f3b` screencasting fix; tested on CachyOS, Wayland, 144 Hz eDP panel)
