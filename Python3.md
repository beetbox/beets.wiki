Porting to Python 3
===================
We're in the process of porting the entire beets codebase and its dependencies to [Python 3.x][py3k].


Coding conventions
------------------

 * all python 2 files must contain `from __future__ import division, absolute_import, print_function`
 * exceptions must use `except A as B:` instead of `except A, B:`
 * `str.format()` should be used instead of the `%` operator
 * calls to `map()` should be wrapped in `list()` when a list is expected as it returns an `iter` in python 3

Outstanding concerns
--------------------

One eventual hurdle: We're currently using the `buffer` object to force SQLite to store byte strings in the database. In 3.x, you just use `bytes` objects instead of `buffer`s to accomplish this.

 * minimum python 3 version? (likely 3.3 initially due to `u'`)
 * `ur'` cannot be used in py 3 even though `u'` is allowed
 * use a helper like six or python-future

[py3k]: http://docs.python.org/dev/


Post transition
---------------

 * remove `u'` (and `u"`) prefixes
 * run 2to3 to make sure we got everything (but be careful of all the `list(map())` wraps, we don't need them all)
 * audit all calls to open() (or any other I/O) to see if we can read/write them as text vs binary
 * remove any  PY2/3 version checks and the related code