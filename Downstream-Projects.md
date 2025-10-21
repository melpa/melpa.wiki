This is a list of packages and projects that use or depend on Melpa and/or
`package-build.el` in some way.

- [cask](https://github.com/cask/cask) Relies on package-build to
  package the current project using the same mechanism as MELPA.  cask is
  widely used as Elisp project management and the impact when
  it is affected is huge.
- [elpaca](https://github.com/progfolio/elpaca) Consumes MELPA recipes which are used to construct similar package recipes.
- [emacsmirror](https://github.com/emacsmirror) Relies on Melpa to learn about
  new packages.  Mirrors nearly all packages also found on Melpa.  While it does
  not use it directly, changes in `package-build` affect it greatly.
- [straight](https://github.com/radian-software/straight.el) Consumes MELPA recipes which are used to construct similar package recipes.
- [quelpa](https://github.com/quelpa/quelpa) Ventors an ancient version (`1.1`) of `package-build` and used modern day recipes from Melpa (which are not 100% compatible).
- [nixpkgs](https://github.com/NixOS/nixpkgs) Relies on Melpa for package metadata and pre-built package archives. It also uses a pinned version of `package-build` to build Emacs Lisp packages from source.
- [emacs-overlay](https://github.com/nix-community/emacs-overlay/) Periodically retrieves the latest set of package data from Melpa.
- [Delpa](https://delpa.org) Historical snapshots of the Melpa repository.

Please add your own project to this list and add a short note about how it
uses Melpa.  This allows us to get a sense of whether you will be affected by
breaking changes.

Also consider "watching" the `package-build.el`
[repository](https://github.com/melpa/package-build) to stay ahead of breaking
changes and making your voice heard.  It is fairly low-volume.  Alternatively,
add yourself to the following list, to opt in to being pinged when we are
making breaking changes.

```
@progfolio @conao3 @jcs090218 @dickmao @adisbladis
```
