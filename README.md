# python-efl: Debian packaging for Bodhi Linux

Debian packaging (`python3-efl`) of an **unmodified snapshot** of
[python-efl](https://github.com/DaveMDS/python-efl), intended for
trixie-based distributions that ship EFL 1.28 or newer, such as Bodhi Linux.

All Debian-specific files live in the `debian/` directory on the
`bodhi8-debian` branch. The upstream sources are not changed; `master` of this
fork is kept identical to upstream.

## What this is

| | |
|---|---|
| Upstream | python-efl master, version string `1.26.99` (a development snapshot, **not a release**) |
| Package version | `1.26.99+git20261129-1` |
| Built and tested with | Debian 13 (trixie) + Moksha, Python 3.13, Cython 3.0.11 from trixie, libefl 1.28.0 from the Bodhi repository |
| Requires | EFL >= 1.28.0 (`EFL_MIN_VER` in upstream `setup.py`) |

This package is **not meant for Debian's own EFL packages**. It is built
against the monolithic `libefl` / `libefl-dev` from the Bodhi repository, and
the runtime dependency on those libraries is generated automatically by
`dh_shlibdeps`.

## Notes on the packaging

- **Cython 3.1.x is not required.** Upstream `pyproject.toml` pins
  `cython==3.1.2`, but that pin only applies to isolated pip builds. Building
  with `setup.py` and the distribution's Cython 3.0.x compiles all 16 extension
  modules. Cython is a build dependency only.
- `debian/rules` therefore sets `PYBUILD_SYSTEM=distutils`, so that pybuild uses
  `setup.py` and does not trigger the isolated `pyproject.toml` build.

## Building

```
sudo apt install build-essential debhelper dh-python fakeroot cython3 \
  python3-all-dev python3-setuptools python3-dbus python-dbus-dev \
  libefl-dev pkg-config
chmod +x debian/rules
dpkg-buildpackage -us -uc -b
sudo apt install ../python3-efl_*.deb
```
`chmod +x debian/rules` is needed if the executable bit was lost (for example
after a web upload).

## License

python-efl is licensed under the **LGPL-3+**. `COPYING`, `COPYING.LESSER` and
`AUTHORS` are kept as in upstream, and the packaging in `debian/` uses the same
license. All credit for python-efl goes to Davide Andreoli and the python-efl
contributors.
