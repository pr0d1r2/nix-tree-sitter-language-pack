# nix-tree-sitter-language-pack

<!-- hallucinogen:autonomy-disclaimer start -->
> Read [LLM-DISCLAIMER](docs/LLM-DISCLAIMER.md) first. This repository is
> tended by an autonomous loop, and that file says what the loop may do here,
> what it may not, and what to check before trusting anything in this tree.
<!-- hallucinogen:autonomy-disclaimer end -->

[![CI](https://github.com/pr0d1r2/nix-tree-sitter-language-pack/actions/workflows/ci.yml/badge.svg)](https://github.com/pr0d1r2/nix-tree-sitter-language-pack/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![NixOS 26.05](https://img.shields.io/badge/NixOS-26.05-blue.svg?logo=nixos)](https://nixos.org)

Nix package for [tree-sitter-language-pack](https://github.com/kreuzberg-dev/tree-sitter-language-pack) — pre-compiled tree-sitter grammars for 305 programming languages. Pre-built binaries served via [cachix](https://pr0d1r2.cachix.org).

Backport of version 1.8.1 (nixpkgs ships 0.10.0, but semble and other tools require >=1.0).

## Usage

### As a flake input

```nix
{
  inputs.nix-tree-sitter-language-pack = {
    url = "github:pr0d1r2/nix-tree-sitter-language-pack";
    inputs.nixpkgs.follows = "nixpkgs";
  };

  # In devShell packages or Python overlay:
  nix-tree-sitter-language-pack.packages.${system}.default
}
```

## Binary cache

tree-sitter-language-pack is cached via [cachix](https://pr0d1r2.cachix.org). The flake includes `nixConfig` with the substituter, so `nix build` pulls pre-built binaries instead of compiling.

To accept the cache without prompts, add to `~/.config/nix/nix.conf`:

```ini
trusted-substituters = https://pr0d1r2.cachix.org
trusted-public-keys = pr0d1r2.cachix.org-1:NfWjbhgAj41byXhCKiaE+av3Vnphm1fTezHXEGsiQIM=
```

## Architecture

```mermaid
flowchart LR
    pypi[PyPI cp310-abi3 wheel] -->|fetchurl, per-system hash| pkg[tree-sitter-language-pack.nix]
    ts[tree-sitter from nixpkgs] --> pkg
    pkg --> flake[flake.nix packages.default]
    flake --> consumer[Consumer flake input]
    cachix[(pr0d1r2.cachix.org)] -.->|pre-built binaries| consumer
```

## Development architecture

```mermaid
flowchart LR
    dev[nix develop] --> shell[devShell: package + linters]
    shell --> hooks[lefthook pre-commit / pre-push]
    ci[GitHub Actions CI] -->|nix build| push[cachix push]
    push --> cachix[(pr0d1r2.cachix.org)]
```

## License

MIT
