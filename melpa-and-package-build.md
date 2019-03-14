# melpa and package-build

There are now two repos: [melpa/melpa](https://github.com/melpa/melpa) and [melpa/package-build](https://github.com/melpa/package-build)

melpa/melpa is the repo that contains all the recipes for building melpa packages but it also contains a snapshot of the melpa/package-build repo.

melpa/package-build contains only the elisp used to build melpa packages.

## Pulling changes from package-build to melpa

The first time you pull changes you need to add the remote for melpa/package-build

```shell
make add-package-build-remote
```

To pull a new snapshot of package-build run,

```shell
make pull-package-build
```

## Development of package-build

To avoid having to merge changes made to package-build just so you can test them locally, tell MELPA to use the development version:

```shell
cd /path/to/melpa
echo "LOAD_PATH = ~/path/to/separate/package-build" > .config.mk
```

Now you can edit package-build in its directory and test them in the MELPA package directory.

