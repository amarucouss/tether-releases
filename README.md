# Tether

Your Claude Code and Codex chats in a desktop app: read them, start them and follow them while they work. They run on
your own computer, with your own accounts.

These are the installable builds, for Windows 10 and 11 and for Linux. The app updates itself from here.

## Windows

1. Download [Tether.exe](https://github.com/amarucouss/tether-releases/releases/latest/download/Tether.exe) and open it.
2. Windows does not know the program yet and says "Windows protected your PC". Press **More info**, then **Run anyway**.
   It asks once.
3. Choose where your chats run and sign in. If Claude Code or Codex is missing, Tether installs it with its maker's own
   installer.

It installs for you alone, with no administrator. To take it off: Settings, Apps, Tether, Uninstall. Your chats stay.

## Linux

1. Download [tether-linux-amd64.tar.gz](https://github.com/amarucouss/tether-releases/releases/latest/download/tether-linux-amd64.tar.gz)
   and extract it.
2. Open `tether-desktop`. At the end of its setup it adds itself to your applications.

It works on Ubuntu 22.04, Debian 12, Fedora 36 and anything newer, on 64-bit Intel or AMD, with Vulkan graphics.

## Checking a download

Each release has a `manifest.json` with the size, the SHA-256 and an Ed25519 signature of every file. The app takes an
update only when that signature is good.
