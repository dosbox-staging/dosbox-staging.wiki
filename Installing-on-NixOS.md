### Official NixOS Package

Submitted to [NixOS/nixpkgs#85744](https://github.com/NixOS/nixpkgs/pull/85744), awaiting review.

### Nix User Repository (NUR)

dosbox-staging has been packaged unofficially in the NUR, below is an example module you can import or integrate into your existing `/etc/nixos/configuration.nix`:
```
{ config, ... }:
{
  # Add the binary cache so we don't have to compile
  nix.binaryCaches = [ "https://joshuafern.cachix.org" ];
  nix.binaryCachePublicKeys = [ "joshuafern.cachix.org-1:+Iaod2iqmYEzxx231/1FyibBOLwZko9ckDJ2PG1uJH0="];

  # Add the NUR repository to our packageOverrides
  nixpkgs.config.packageOverrides = pkgs: { nur = import (builtins.fetchTarball "https://github.com/nix-community/NUR/archive/master.tar.gz") {inherit pkgs;};};

  # Add dosbox-staging to our systemPackages
  environment.systemPackages = with pkgs; [ nur.repos.joshuafern.dosbox-staging ];
}
```

Check the [NUR Documentation](https://github.com/nix-community/NUR) for more info.

### Run Release Binaries

You can run the binary directly with `steam-run ./dosbox`

You can also run it with [Boxtron](https://github.com/dreamer/boxtron) by editing `~/.config/boxtron.conf` to include `cmd = ~/path_to_dosbox-staging/dosbox`