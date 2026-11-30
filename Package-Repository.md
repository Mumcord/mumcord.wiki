# Package repository (Linux and FreeBSD)

Since 0.10.0 Mumcord has its own signed package repository at **<https://packages.mumcord.app>**. Add it once, and your system's normal updates keep Mumcord current:

| System | Package manager | Update with |
|---|---|---|
| Debian, Ubuntu, Linux Mint (amd64 and arm64) | APT | `sudo apt update && sudo apt upgrade` |
| Fedora | DNF | `sudo dnf upgrade` |
| openSUSE | zypper | `sudo zypper update` |
| Arch Linux | pacman | `sudo pacman -Syu` |
| FreeBSD 15.x (amd64) | pkg | `pkg upgrade` |

The repository carries stable releases only, and only the newest one. Release candidates are not published there (see [Updates](Updates#update-channel) for those). Each release is checked on every supported system before it is published. Opened in a browser, <https://packages.mumcord.app> shows the install steps and the key fingerprint.

## The easy way: the install script

**Linux:**

```sh
curl -fsSL https://github.com/Mumcord/mumcord/releases/latest/download/install.sh | sh
```

**FreeBSD:**

```sh
fetch -qo - https://github.com/Mumcord/mumcord/releases/latest/download/install.sh | sh
```

The script asks how you want to install Mumcord. Where your system supports it, the package repository is the default; the other choices are a downloaded package (`.deb`, `.rpm`, the AUR package `mumcord-bin` on Arch, or the `.pkg` on FreeBSD) and, on Linux, the AppImage. To choose without being asked, add `-s -- --method repo` (or `package`, `appimage`) after `sh`. On other Linux distributions only the AppImage is offered.

To remove Mumcord again, add `-s -- --uninstall` after `sh`. It also removes the repository setup and the key; your settings and your certificate stay.

## Signing key

The repository metadata and the packages are signed, so a changed package or index is rejected by your package manager.

APT, RPM and pacman use one OpenPGP key:

- **Name:** Mumcord Package Signing `<packages@mumcord.app>`
- **Fingerprint:** `A409 6249 A499 587C 9AEF  13E7 F022 C81D 47D2 BBEB`
- **Download:** <https://packages.mumcord.app/mumcord.asc>
- **Valid until:** 2031-11-15

FreeBSD's `pkg` uses its own RSA key: <https://packages.mumcord.app/mumcord.pub>, SHA-256 of the file `9c03cc83f882d84192c8489d070c519ac2ec190c7eb61a53161913d330aeafa6`.

Compare the fingerprint before you trust the key, for example with `gpg --show-keys mumcord.asc`. How the keys are kept and replaced is described in the [code signing policy](https://github.com/Mumcord/mumcord/blob/main/CODE_SIGNING.md#linux-and-freebsd-package-repository).

## Setting it up by hand

These steps do the same as the install script.

### Debian, Ubuntu, Linux Mint (APT)

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/mumcord.asc https://packages.mumcord.app/mumcord.asc
sudo curl -fsSLo /etc/apt/sources.list.d/mumcord.sources https://packages.mumcord.app/mumcord.sources
sudo apt update
sudo apt install mumcord
```

The key is used only for this repository (`Signed-By:` in `mumcord.sources`), not for your whole system; `apt-key` is not needed.

### Fedora (DNF)

```sh
sudo rpm --import https://packages.mumcord.app/mumcord.asc
sudo curl -fsSLo /etc/yum.repos.d/mumcord.repo https://packages.mumcord.app/mumcord.repo
sudo dnf install mumcord
```

### openSUSE (zypper)

```sh
sudo rpm --import https://packages.mumcord.app/mumcord.asc
sudo zypper addrepo https://packages.mumcord.app/mumcord.repo
sudo zypper refresh
sudo zypper install mumcord
```

### Arch Linux (pacman)

```sh
curl -fsSLO https://packages.mumcord.app/mumcord.asc
sudo pacman-key --add mumcord.asc
sudo pacman-key --lsign-key A4096249A499587C9AEF13E7F022C81D47D2BBEB
```

Then add this to the end of `/etc/pacman.conf`:

```ini
[mumcord]
Server = https://packages.mumcord.app/arch/$arch
```

and install with `sudo pacman -Syu mumcord-bin`. The package has the same name as the AUR package `mumcord-bin`, so an AUR install switches to the repository by itself on the next `pacman -Syu`.

### FreeBSD 15.x (pkg)

As root:

```sh
mkdir -p /usr/local/etc/pkg/keys /usr/local/etc/pkg/repos
fetch -o /usr/local/etc/pkg/keys/mumcord.pub https://packages.mumcord.app/mumcord.pub
fetch -o /usr/local/etc/pkg/repos/mumcord.conf https://packages.mumcord.app/mumcord.conf
pkg update
pkg install mumcord
```

Its dependencies come from the official FreeBSD repository as usual.

## Updates

Mumcord installed from the repository does not update itself. When a new version is out, the **Update available** dialog shows the command for your package manager instead (for example `sudo apt update && sudo apt install --only-upgrade mumcord`). See [Updates](Updates).

## Removing the repository

- **APT:** `sudo rm /etc/apt/sources.list.d/mumcord.sources /etc/apt/keyrings/mumcord.asc`
- **DNF:** `sudo rm /etc/yum.repos.d/mumcord.repo`
- **zypper:** `sudo zypper removerepo mumcord`
- **pacman:** remove the `[mumcord]` block from `/etc/pacman.conf`, then `sudo pacman-key --delete A4096249A499587C9AEF13E7F022C81D47D2BBEB`
- **FreeBSD:** `rm /usr/local/etc/pkg/repos/mumcord.conf /usr/local/etc/pkg/keys/mumcord.pub`

The install script's `--uninstall` does this for you as well.
