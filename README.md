# Starship Sandbox

A development container environment for testing and experimenting with [Starship](https://starship.rs/) prompt configurations.

## Usage

1. Open this folder in VS Code
2. When prompted, click "Reopen in Container" (or use Command Palette → "Dev Containers: Reopen in Container")
3. Edit `starship.toml` to customize your prompt
4. Open a new terminal to see the changes applied

## What's Included

- Ubuntu 24.04 base image
- Starship prompt installed and configured
- Bash shell with Starship initialized
- Live config reloading via mounted `starship.toml`

## Files

- `.devcontainer/` - VS Code devcontainer configuration
- `starship.toml` - Starship configuration file (edit this!)

## Resources

- [Starship Documentation](https://starship.rs/)
- [Starship Configuration](https://starship.rs/config/)
