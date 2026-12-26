# Enlightenment XBPS Repository

Unofficial binary package repository for **Void Linux (x86_64, glibc)**, providing Enlightenment and related applications built against EFL 1.29.0.

Packages are built using [Void Linux XBPS](https://github.com/void-linux/void-packages) and distributed as signed XBPS binary packages.

## Contents

### Core desktop

| Package | Version | Description |
|---|---:|---|
| `efl` | 1.29.0 | Enlightenment Foundation Libraries |
| `efl-devel` | 1.29.0 | EFL development files |
| `enlightenment` | 0.28.0 | Enlightenment desktop environment |
| `enlightenment-devel` | 0.28.0 | Enlightenment development files |
| `enlightenment-wallpapers` | 0.28.0 | Official Enlightenment wallpapers |

### Display manager

| Package | Version | Description |
|---|---:|---|
| `entrance` | 3.0.1_2 | Enlightenment display manager (login manager) |

### Applications

| Package | Version | Description |
|---|---:|---|
| `terminology` | 1.14.0 | Terminal emulator |
| `rage-player` | 0.4.0 | Video and media player |
| `ephoto` | 1.6.0 | Image viewer and editor |
| `evisum` | 3.0.0 | System monitor |
| `ecrire` | 0.2.0 | Text editor |
| `entice` | 0.1.0 | Image viewer |

## Requirements

- Void Linux
- x86_64 architecture
- glibc
- XBPS package manager

These packages are not intended for musl-based Void Linux installations.

## Installation

### 1. Install the repository public key

Download and install the repository public key:

```sh
sudo mkdir -p /var/db/xbps/keys
curl -fsSL https://raw.githubusercontent.com/Paul75/enlightenment-xbps/main/xbps-repo-public-key.plist \
  | sudo tee /var/db/xbps/keys/e6:ae:4a:71:18:87:a5:e4:03:dc:ba:d6:91:c2:a8:a4.plist > /dev/null
```

**Key information:**

- Owner: Paul Borel
- Algorithm: RSA
- Key size: 4096 bits
- SHA256: `e80c029a36f662705cbbb088fa1a9a0a628df9e0d9994a436fde5acb3abc6645`

### 2. Add the repository

Create an XBPS repository configuration file:

```sh
sudo mkdir -p /etc/xbps.d

echo "repository=https://github.com/Paul75/enlightenment-xbps/releases/download/efl-1.29.0-enlightenment-0.28.0-2" \
  | sudo tee /etc/xbps.d/20-enlightenment.conf
```

### 3. Synchronize and install packages

Update repository metadata:

```sh
sudo xbps-install -S
```

Install the Enlightenment desktop:

```sh
sudo xbps-install -y enlightenment
```

### 4. Install additional applications

Install additional applications as needed:

```sh
sudo xbps-install -y terminology rage-player ephoto evisum ecrire entice
```

### 5. Install Entrance (optional)

Entrance is the Enlightenment display manager. Install it if you want to use it as your graphical login manager:

```sh
sudo xbps-install -y entrance
```

Entrance requires additional system configuration, including its runit service and graphical session setup.

## Package verification

The repository provides complementary integrity and authenticity checks:

- XBPS package signatures (`.sig2` files) authenticate packages using the repository public key.
- `SHA256SUMS` provides SHA256 checksums for all published `.xbps` archives.

To verify package checksums after downloading the files:

```sh
sha256sum -c SHA256SUMS
```

Always verify the public key fingerprint before trusting a third-party repository.

## Repository layout

The binary repository contains:

- `x86_64-repodata` — XBPS repository metadata
- `*.xbps` — binary packages
- `*.xbps.sig2` — package signatures
- `SHA256SUMS` — package checksums
- `xbps-repo-public-key.plist` — repository public key

## Disclaimer

This is an unofficial community-maintained repository. It is not affiliated with or endorsed by the Void Linux project or the Enlightenment project.

Use at your own discretion. Package availability and compatibility may change between releases.

## License

Individual packages retain their respective upstream licenses. Refer to package metadata and upstream projects for licensing information.
