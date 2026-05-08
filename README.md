# Codex Pet: Ayumu

A custom Codex pet package for Ayumu.

## Install

Copy the pet folder into your Codex pets directory.

### Windows PowerShell

```powershell
$dest = "$env:USERPROFILE\.codex\pets\ayumu"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Recurse -Force ".\pets\ayumu\*" $dest
```

Then restart Codex, or reload pets if your Codex build exposes a reload action.

### macOS / Linux

```bash
mkdir -p "$HOME/.codex/pets/ayumu"
cp -R ./pets/ayumu/* "$HOME/.codex/pets/ayumu/"
```

Then restart Codex, or reload pets if your Codex build exposes a reload action.

## Files

- `pets/ayumu/pet.json` - pet manifest
- `pets/ayumu/spritesheet.webp` - animated spritesheet

The local `runs/` directory is ignored by git by default because it contains large generation intermediates and source references. Keep it locally if you want the full hatch-pet work history.
