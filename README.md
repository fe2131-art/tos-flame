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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-flame#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
