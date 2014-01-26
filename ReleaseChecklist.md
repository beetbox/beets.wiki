This is a to-do list for every new release.

# Verification

  * `pylint -E beets` to check for errors.
  * Run all unit tests (`tox`).
  * Version number bump:
     * `setup.py`
     * `__version__` in root module
     * `docs/conf.py`
     * `docs/changelog.rst`
  * Check that `setup.py` is up to date (dependencies, version number, packages, etc).
  * Check that the changelog is up to date and includes a human-readable summary
    paragraph.
  * Add release date to the changelog.
  * Spell-check with [codespell](https://github.com/lucasdemarchi/codespell):
    `./codespell.py -q2 ~/beets`
  * Try all the basic built-in commands on an existing _large_
    library. Import some music, with autotagging both on (the default) and
    off (`-A`).

# Release

  * Tag the revision in Mercurial (`hg tag v1.X.Y`).
  * Submit to PyPI: 
      * Using Setuptools: `python setup.py sdist upload`
      * Or [Twine](https://github.com/dstufft/twine): `twine upload dist/beets-1.X.Y.tar.gz`, along with the eventual [Wheel](http://wheel.readthedocs.org/)
      * Ensure we can install from PyPI: `~/venv/bin/pip install beets`.
  * Tag and release dependent subprojects: [pyacoustid][], [audioread][], (bluelet, confit, mediafile, ...)
  * Paste the changelog into a [GitHub release][].

[pyacoustid]: https://github.com/sampsyo/pyacoustid
[audioread]: https://github.com/sampsyo/audioread
[github release]: https://github.com/sampsyo/beets/releases

# Announcement

  * Change "default version" on [Read the Docs](http://readthedocs.org/dashboard/beets/versions/).
  * Announce on Twitter ([@b33ts](http://twitter.com/b33ts)).
  * Announce on forums.
  * Email mailing list.
  * Update [Freshmeat listing](http://freshmeat.net/projects/beets/).

The distro packages have their own maintainers. Non-exhaustive list:
* [Arch Linux](https://www.archlinux.org/packages/community/any/beets/)
* [Debian](http://packages.qa.debian.org/b/beets.html)
* [Ubuntu](https://launchpad.net/ubuntu/+source/beets)
* [FreeBSD](http://www.freebsd.org/cgi/query-pr.cgi?pr=176087)
* [Gentoo](http://packages.gentoo.org/package/media-sound/beets)