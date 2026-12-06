# getpapersh/homebrew-tap

Homebrew casks for [Paper](https://getpaper.sh).

```sh
brew install --cask getpapersh/tap/papermac
```

Use the full name. Current Homebrew refuses to load a third-party cask unless you trust the cask or its tap, and `brew tap` alone trusts neither. Installing by full name taps the repository and trusts the cask in one step.

The cask links the `papermac` command-line tool into `$(brew --prefix)/bin`, so `papermac` runs by name after install.

PaperMac updates itself with Sparkle (`auto_updates true`), so `brew upgrade` leaves it alone unless you pass `--greedy`.

If Homebrew refuses `brew upgrade --cask papermac` with an untrusted-tap error, run `brew reinstall --cask getpapersh/tap/papermac` once. It trusts the cask, and the short name works again afterwards.

If you installed PaperMac with `curl -fsSL https://getpaper.sh/install | sh`, don't also install it with Homebrew; Homebrew refuses an existing app unless you pass `--adopt`.

Uninstall: `brew uninstall --zap --cask papermac` (`--zap` also removes PaperMac's settings).

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
