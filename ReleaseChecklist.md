This is a to-do list for every new release. Many steps can be automated with the `extras/release.py` script.

## Prepare

1. Fix/close any bugs labeled [blocker](https://github.com/beetbox/beets/labels/blocker)

## Finalize

1. Run all the tests: `tox` or `detox`
2. Check manually that `setup.py` looks up to date (dependencies, version number, packages, etc).
3. Add a human-readable summary paragraph to the top of the changelog. Clean up any changelog typos.
4. Datestamp the changelog: `release.py datestamp`
5. Commit the finalized changelog: `git commit -a`

## Release

1. Run `release.py prep`. This will:
    * Tag the revision: `git tag v1.X.Y`
    * Build the source distribution: `python setup.py sdist`
    * Generate the changelog as a Markdown doc for upload as a [GitHub release][] in a file called `changelog.md`.
    * Bump the version number in `setup.py`, `__version__` in `__init__.py`, `docs/conf.py`, and `docs/changelog.rst`.
2. Look around to make sure everything looks good. Then, commit the new bumped
   version: `git commit -a`
3. Run `release.py publish`. This will:
    * Push to GitHub: `git push ; git push --tags`
    * Upload the release: `twine upload ...`
4. Run `GITHUB_TOKEN=... release.py ghrelease` to create a [GitHub release][] with the generated Markdown changelog. This requires the [github-release](https://github.com/aktau/github-release) command-line tool and an access token.

This is also a good time to tag and release the other libraries in the beets ecosystem if they've seen any updates. Specifically, this includes [pyacoustid][] and [audioread][] and will eventually encompass Confit and MediaFile.

[pyacoustid]: https://github.com/sampsyo/pyacoustid
[audioread]: https://github.com/sampsyo/audioread
[github release]: https://github.com/sampsyo/beets/releases

# Announcement

1. Change "default version" on [Read the Docs](http://readthedocs.org/dashboard/beets/versions/).
2. Announce on Twitter ([@b33ts](http://twitter.com/b33ts)).
3. Announce on [Discourse](http://discourse.beets.io).
4. Email mailing list.

The distro packages have their own maintainers. Non-exhaustive list:

* [Arch Linux](https://www.archlinux.org/packages/community/any/beets/)
* [Debian](http://packages.qa.debian.org/b/beets.html)
* [Ubuntu](https://launchpad.net/ubuntu/+source/beets)
* [FreeBSD](http://www.freebsd.org/cgi/query-pr.cgi?pr=176087)
* [Gentoo](http://packages.gentoo.org/package/media-sound/beets)