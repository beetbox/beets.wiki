This is a to-do list for every new release. Many steps can be automated with the `extras/release.py` script.

# Verification

  * Run all the tests (`tox` or `detox`).
  * Check that `setup.py` is up to date (dependencies, version number, packages, etc).
  * Check that the changelog is up to date and includes a human-readable summary
    paragraph.
  * Add release date to the changelog.
  * Spell-check with [codespell](https://github.com/lucasdemarchi/codespell):
    `./codespell.py -q2 ~/beets`

# Release

  * Tag the revision (`git tag v1.X.Y`) and push to GitHub (`git push --tags`).
  * Submit to PyPI:
      * Create the tarball: `python setup.py sdist` or `release.py build`
      * Upload to PyPI using [Twine](https://github.com/dstufft/twine): `twine upload dist/beets-1.X.Y.tar.gz` (eventually, also upload a [Wheel](http://wheel.readthedocs.org/))
      * Ensure we can install from PyPI: e.g., `~/venv/bin/pip install beets`.
  * Tag and release dependent subprojects: [pyacoustid][], [audioread][], (bluelet, confit, mediafile, ...)
  * Paste the changelog into a [GitHub release][]. Use `release.py changelog` to generate.
  * Version number bump for the next version. Use `release.py bump` or modify:
     * `setup.py`
     * `__version__` in root module
     * `docs/conf.py`
     * `docs/changelog.rst`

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