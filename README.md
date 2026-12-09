# Flame for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Flame](https://github.com/pawelmalak/flame)
— a self-hosted startpage: a personal dashboard of
your applications and bookmarks with search and
weather — for TerraMaster NAS devices running
TOS 7.0+.

Single container, no external database. Packaged
from the official Flame container image,
`pawelmalak/flame:multiarch2.4.0` (the plain
`2.4.0` tag is amd64-only; this is the same 2.4.0
release for amd64 + arm64). Dashboard data,
configuration and the login password file are
stored in the TOS data folder.

## License

Flame is licensed under the **MIT License**; see
`upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop. On first start
a random login password is generated and saved as
`.password` in the TOS data folder — open that
file to sign in and edit the dashboard (editing
the file and restarting changes the password).
Viewing the dashboard needs no login and the
connection is unencrypted HTTP, so anyone who can
reach the port can see your dashboard links. Use
it only on a trusted LAN, never expose it to the
internet. The first download is about 71 MB.

## Package contents

The submitted package
(`flame-fe2131art.tar.gz`, one per architecture)
contains `config.ini`, `docker-compose.yml`,
`flame-fe2131art.lang` and `flame-fe2131art.svg`.
Run `python3 build_packages.py` to rebuild both
packages deterministically; the resulting sha256
values match the submitted release assets.
