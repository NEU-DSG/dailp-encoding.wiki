# 1. Development Environment Setup
## Nix
We use the nix package manager for builds and environments for
- Reproducible environments across systems
- Pinned versions of tooling
Nix replaces usage of multiple other package managers

### MacOS Setup

Run this command in the terminal.
Then, run the following commands:
```
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" > ~/.config/nix/nix.conf
```
### Windows Setup
Windows sucks for development.
Instead, use Linux inside of Windows!
WSL install guide
Install nix with this command
Might be relevant advice here

### Linux Setup (non-NixOS)

Follow these instructions for multi-user installation.
Then, run the following commands:
```
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" > ~/.config/nix/nix.conf
```
Install direnv

2. Git

3. Front-end

4. Rust Back-end

5. Infrastructure

6. One Type to Rule Them All
