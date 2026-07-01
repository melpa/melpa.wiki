This is a list of packages and projects that use or depend on Melpa and/or
`package-build.el` in some way.

By members of the Melpa team:

- [myelpa](https://codeberg.org/tarsius/myelpa/wiki) Create your own ELPA with
  little effort.  By the maintainer of `package-build`.
- [emacsmirror](https://github.com/emacsmirror) Relies on Melpa to learn about
  new packages.  Mirrors nearly all packages also found on Melpa.  Does not use
  `package-build`.

Third-party projects:

- [cask](https://github.com/cask/cask) Relies on package-build to package the
  current project using the same mechanism as Melpa.  Cask is widely used for
  Elisp project management and the impact when it is affected is huge.
- [delpa](https://delpa.org) Historical snapshots of the Melpa repository.
- [elpaca](https://github.com/progfolio/elpaca) Imports Melpa recipes to derives
  recipes in its own format.
- [emacs-overlay](https://github.com/nix-community/emacs-overlay/) Periodically
  retrieves the latest set of package data from Melpa.
- [nixpkgs](https://github.com/NixOS/nixpkgs) Relies on Melpa for package
  metadata and pre-built package archives. It also uses a pinned version of
  `package-build` to build Emacs Lisp packages from source.
- [quelpa](https://github.com/quelpa/quelpa) Ventors an ancient `package-build`
  release (`1.1` from 2017) but uses modern day Melpa recipes, which are not
  fully compatible.
- [straight](https://github.com/radian-software/straight.el) Imports Melpa
  recipes to derives recipes in its own format.

Please add your own project to this list and add a short note about how it
uses Melpa.  This allows us to get a sense of whether you will be affected
by breaking changes.

Also consider "watching" the `package-build`
[repository](https://github.com/melpa/package-build) to stay ahead of breaking
changes and making your voice heard.  It is fairly low-volume.  Alternatively,
add yourself to the following list, to opt in to being pinged when we are
making breaking changes.

```
@progfolio @conao3 @jcs090218 @adisbladis
```
