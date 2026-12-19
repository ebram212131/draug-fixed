# Draugnorak

See files/instructions.md for how to play.

## Building this fork

This fork is fixed for **NVGT 0.90.0-dev** (the old `pack` class moved to the legacy_sound plugin, and `keys_pressed()` now returns `int[]`).

Requirements:
- [NVGT 0.90.0-dev](https://github.com/samtupy/nvgt/releases/tag/latest) compiler
- git with git-lfs (sounds are stored in LFS)

```
git clone --recursive https://github.com/ebram212131/draug-fixed.git
cd draug-fixed
nvgt -c draugnorak.nvgt
```

### Fixes applied (3 lines)

- `src/audio_utils.nvgt` line 8: `pack` -> `pack_file`
- `libstorm-nvgt/learn_sounds.nvgt` line 194: `pack` -> `pack_file`
- `libstorm-nvgt/character_dialog.nvgt` line 128: `key_code[]` -> `int[]`

Do NOT use `#pragma plugin legacy_sound` — on 0.90.0-dev it fails with "Name conflict. 'sound_default_mixer' is a global property" and swaps the audio engine for the old BASS one.
