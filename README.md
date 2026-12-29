# id_vfiles

Crate `id_vfiles`, binary `vfiles` (formerly `rust/tools/vfiles` in Industrial/nixos-dotfiles).

A declarative file linker: places NixOS-declared user files atomically, owns them through a manifest, removes what it owned, and reports hand edits instead of clobbering them.

Its NixOS module is in nixos-dotfiles; this repository is the program.
