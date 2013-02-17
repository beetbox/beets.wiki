This is a to-do list for every new release.

# Verification

  * `pylint -E beets` to check for errors.
  * Run all unit tests (`nosetests`, or `python -m test.testall`, or `python
    setup.py test`).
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
    `./codespell.py -rq2 data/dictionary.txt ~/beets`
  * Make sure everything is checked in by [browsing
    source](http://code.google.com/p/beets/source/browse/) and `hg st`.
  * Try all the basic built-in commands and switches on existing _large_
    library.
  * Autotag some music, ensuring that at least some has Unicode metadata. (Also
    import some music without autotagging (`-A`) as it's a completely different
    codepath.)
  * Try all known third-party plugins.
  * Uninstall all dependencies. Install into a virtualenv from a source
    distribution (`python setup.py sdist; ~/venv/bin/pip install
    dist/beets-XXX.tar.gz`) and repeat the above.

# Release

  * Tag the revision in Mercurial (`hg tag v1.X.Y`).
  * Submit to PyPI: `python setup.py sdist upload`. Ensure we can install from
    PyPI: `~/venv/bin/pip install beets`.
  * Upload source distribution to Google Code. Change "Featured" label.
  * Tag and release dependent subprojects: pyacoustid, audioread, (bluelet, confit, ...)

# Announcement

  * Change "default version" on [Read the Docs](http://readthedocs.org/dashboard/beets/versions/).
  * Announce on Twitter ([@b33ts](http://twitter.com/b33ts)).
  * Announce on forums.
  * Email mailing list.
  * Update [Freshmeat listing](http://freshmeat.net/projects/beets/).
  * Update [AUR PKGBUILD](http://aur.archlinux.org/packages.php?ID=39577).
     * `makepkg -g` generates checksums if necessary.
     * `makepkg --source` builds the tarball.
     * Use [burp](https://github.com/falconindy/burp) to upload: ``burp -c multimedia beets-1.XbX-1.src.tar.gz``