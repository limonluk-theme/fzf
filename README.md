<p align="center">
    <img src="https://limonluk.com/icon-gece.svg" width="80" alt="Limonluk logo: a lemon slice with six coloured segments" />
    <h2 align="center">Limonluk for fzf</h2>
</p>

<p align="center">A soft, dusky colour scheme where every ANSI colour is the colour its name says.<br><b>Gece</b> for the night, <b>Sabah</b> for the morning.</p>

## Usage

Each file in `dist/` sets `FZF_DEFAULT_OPTS`. Source the one for your shell from its startup file:

```sh
# bash / zsh
source /path/to/limonluk-fzf/dist/limonluk-gece.sh
```

```fish
# fish
source /path/to/limonluk-fzf/dist/limonluk-gece.fish
```

```powershell
# PowerShell
. /path/to/limonluk-fzf/dist/limonluk-gece.ps1
```

Or copy the `--color=` lines straight into your own `FZF_DEFAULT_OPTS`.

## Building

The generated files come from the template and `palette.json`, which every Limonluk port shares:

```sh
for e in sh fish; do python3 build.py template.$e --ext .$e --out dist; done
python3 build.py template.ps1 --prefix @ --ext .ps1 --out dist
```

## Credits

This port is adapted from [rose-pine/fzf](https://github.com/rose-pine/fzf) by the [Rosé Pine](https://rosepinetheme.com) team and contributors. Limonluk keeps Rosé Pine's neutrals and soft character, and moves each accent to its canonical ANSI hue. Please consider supporting [the Rosé Pine project](https://github.com/rose-pine).
