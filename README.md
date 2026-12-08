# PopcornOS updates

The signed apt repository PopcornOS installs its own updates from (the shell, Instadrop, PopcornOS's settings), served at https://mtb-studios.github.io/popcornos-updates.

PopcornOS is already set up for it (`/etc/apt/sources.list.d/popcornos.sources`, key in `/usr/share/keyrings/popcornos-archive-keyring.gpg`); Instadrop shows what's new and installs it. Built and signed by `distro/publish-updates.sh` in the PopcornOS project.
