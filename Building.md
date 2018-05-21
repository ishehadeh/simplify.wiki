Simplify depends on the _GNU MP 6_ and _MPFR 4_ libraries.

# Linux
Here's a short list of distributions and how to install _simplify's_ dependencies on them.

### Ubuntu (18.04+), Kubuntu, Ubuntu MATE, etc...

`# apt-get install libgmp-dev libmpfr-dev`

### Arch Linux, Manjaro, Antegros

`# pacman -S gmp mpfr`

### Void Linux
`# xbps-install -S gmp-devel mpfr-devel`

### Gentoo
`# emerge dev-libs/gmp dev-libs/mpfr`

### Other Distributions
Usually, there's a quick way to search your distro's package repository. The packages will probably be under names like `mpfr`, and `gmp`, or `gmp-dev`, and `mpfr-dev`. If they're not in the repo (really unlikely) or the version is too old (pretty likely) than use the `get-deps.sh` script that came with simplify to download and build them from source.

Once you have the dependencies run the following commands in the simplify repository root to build simplify.

```
$ mkdir build
$ cd build
$ cmake ..
$ make
```

There should now be a `simplify` executable in the `build` directory.

# Mac OS X
Install `GMP` and `MPFR` through _homebrew_:

```
# brew install gmp mpfr
```

Once `brew` is done, run the following commands in the simplify repository root to build simplify.
```
$ mkdir build
$ cd build
$ cmake ..
$ make
```
There should now be a `simplify` executable in the `build` directory.


# Windows
_WIP_

In theory, _simplify_ could be built on windows using MPFR compiled with MPIR running in GMP compatibility mode. I'm working on a script to automate this, but progress is _slow_.