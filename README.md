<p align="center">
  <img src="strix.svg" alt="Strix, the Vulnesis mascot" width="110">
</p>

# Vulnesis Scoop Bucket

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Vulnesis/scoop-bucket)

[Scoop](https://scoop.sh/) bucket for [Vulnesis CLI](https://github.com/Vulnesis/cli) on Windows.

## Installation

```powershell
# Add the bucket
scoop bucket add vulnesis https://github.com/Vulnesis/scoop-bucket

# Install the CLI
scoop install vulnesis

# Verify installation
vulnesis version
```

## Upgrade

The CLI package was `vulnetix` until 4.27.0. It is now `vulnesis`, restarted at 0.0.1, and Scoop
cannot rename a package, so move over once:

```powershell
scoop uninstall vulnetix
scoop install vulnesis
```

After that:

```powershell
scoop update vulnesis
```

## Uninstall

```powershell
scoop uninstall vulnesis

# Optionally remove the bucket
scoop bucket rm vulnesis
```

## Available Packages

| Package | Description |
|---------|-------------|
| `vulnesis` | Vulnesis CLI for vulnerability management |
| `belai` | Role-managed, injection-safe LLM coding harness |
| `keleustes` | Desktop Software Factory that coordinates belai hosts |

## Links

- [Vulnesis CLI Documentation](https://docs.cli.vulnes.is/)
- [GitHub Releases](https://github.com/Vulnesis/cli/releases)

## License

This repository is licensed under the [GNU Affero General Public License v3.0](LICENSE). Each manifest's `license` field states the licence of the software it installs.
<!-- ci-touch: 2026-08-24T20:54:39Z -->