# python-efl: Debian packaging for Bodhi Linux

Debian packaging (`python3-efl`) of an **unmodified snapshot** of
[python-efl](https://github.com/DaveMDS/python-efl), intended for
Debian 13 "trixie" and Ubuntu 24.04 "noble", or any distribution that ships EFL 1.28 or newer.
All Debian-specific files live in the `debian/` directory. The upstream sources
are **not modified**: `master` of this fork is kept identical to upstream, and
the only adaptation, a one-file patch, is applied at build time from `debian/patches/`
## Trixie - Noble dependency

| | |
|---|---|
| Upstream | python-efl master, version string `1.26.99` (a development snapshot, **not a release**) |
| Package version | `1.26.99+git20261129-1` |
| Built and tested with | Debian 13 (trixie) + Moksha, Ubuntu 24.04.05 + Moksha

| | Debian 13 (trixie) | Ubuntu 24.04 (noble) |
|---|---|---|
| Python | 3.13 | 3.12 |
| Cython | 3.0.11 | 3.0.8 (`3.0.8-1ubuntu3`) |
| setuptools | 78.1.1-0.1 | 68.1.2 |
| libefl-dev | 1.28.99 | 1.28.99 |

This package is **not meant for Debian's own EFL packages**. It is built
against the monolithic `libefl` / `libefl-dev` from the Bodhi repository, and
the runtime dependency on those libraries is generated automatically by
`dh_shlibdeps`.

## Notes on the packaging
- **The `.deb` is not portable between distributions.** The compiled modules
  are tied to the Python ABI (`cpython-313` vs `cpython-312`), and the generated
  dependencies follow the build distribution. Rebuild on each target.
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

## Patch

`debian/patches/0001-license-table-form.patch` rewrites two fields of
`pyproject.toml`:

- `license = "LGPL-3.0-only"` becomes `license = {text = "LGPL-3.0-only"}`;
- the `license-files` line is removed.

Upstream uses the SPDX string form (PEP 639), which needs setuptools >= 77.
Ubuntu noble ships setuptools 68.1.2, which rejects it with
`project.license must be valid exactly by one definition` and the build stops
at `debian/rules clean`. The patch changes **metadata only**: no code is
touched and the built modules are the same. The license itself is unchanged
(LGPL-3+).

## License

python-efl is licensed under the **LGPL-3+**. `COPYING`, `COPYING.LESSER` and
`AUTHORS` are kept as in upstream, and the packaging in `debian/` uses the same
license. All credit for python-efl goes to Davide Andreoli and the python-efl
contributors.
