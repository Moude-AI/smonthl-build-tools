# SmonthlAPI Build Tools

Automated build and release scripts for SmonthlAPI.

## Scripts

### release.sh
Interactive menu for building and releasing SmonthlAPI packages.

**Usage:**
```bash
./release.sh
```

**Options:**
1. Build HTML version only
2. Build React version only
3. Build all versions
4. Build and release to GitHub

### auto-release.sh
Automated GitHub release script (no prompts).

**Usage:**
```bash
./auto-release.sh
```

**What it does:**
1. Builds HTML version for all platforms (x64, arm64, armv7l)
2. Builds React version for all platforms
3. Creates NPM packages
4. Creates GitHub release with all artifacts
5. Uploads all packages to GitHub

## Requirements

- Node.js (v18+)
- npm
- Electron
- GitHub CLI (`gh`)
- Git

## Setup

1. Clone this repository as a submodule in your SmonthlAPI project
2. Make scripts executable:
   ```bash
   chmod +x release.sh auto-release.sh
   ```
3. Login to GitHub CLI:
   ```bash
   gh auth login
   ```

## Output

All built packages are placed in the `releases/` folder:
- `*.AppImage` - Linux universal packages
- `*.deb` - Debian/Ubuntu packages
- `*.tgz` - NPM packages

## License

Apache-2.0
