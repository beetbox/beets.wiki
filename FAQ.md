We get some Frequently Asked Questions in the #beets IRC channel from time to
time. Here's an attempt to answer a few.


## <a name="nomatch"></a>1. Why can't beets find a match?

Yes, this can happen. There are a number of possibilities: 

* First, make sure the album is in [the MusicBrainz
  database](http://musicbrainz.org/) the MusicBrainz database. You can search
  on their site to make sure it's cataloged there. (If not, anyone can edit
  MusicBrainz -- so consider adding the data yourself.)
* Beets won't show you possibilities from MusicBrainz with too *few* tracks.
  That is, if your album has additional tracks
  beyond what the MB database reflects, then you'll never see a match for that
  album.
  [Issue #292](http://code.google.com/p/beets/issues/detail?id=292)
  proposes rectifying this situation.
* There are also some issues with multi-disc albums. See the relevant FAQ
  answer below.
* If the track by itself contains no metadata at all, beets won't be able to
  guess the artist and album. Beets currently can't derive that information
  from the filesystem hierarchy. Consider using [acoustic
  fingerprinting](http://beets.readthedocs.org/en/latest/plugins/chroma.html)
  for these files.

If none of these situations apply and you're still having trouble tagging
something, please [file a bug
report](http://code.google.com/p/beets/issues/entry).


## <a name="multidisc"></a> 2. How does beets handle multi-disc albums?

As of 1.0b11, beets tags multi-disc albums as a _single unit_. To get a good
match, it needs to treat all of the album's parts together as a single release.

To help with this, the importer uses a simple heuristic to guess when a
directory represents a multi-disc album that's been divided into multiple
subdirectories. When it finds a situation like this, it collapses all of the
items in the subdirectories into a single release for tagging.

The heuristic works by looking at the names of a directory's subdirectories. If
every subdirectory has "disc N" in the name, where N is a number, then the
directory is collapsed. This also works for other magic words besides "disc",
including "volume", "vol.", "part", and "CD", but every subdirectory must use
the same keyword.

If you have trouble tagging a multi-disc album, consider just putting all of its
tracks into a single directory to force them to be tagged together.


## <a name="mbid"></a> 3. What is a MusicBrainz ID?

An MBID looks like one of these:

* `http://musicbrainz.org/release/ded77dcf-7279-457e-955d-625bd3801b87`
* `d569deba-8c6b-4d08-8c43-d0e5a1b8c7f3`

Beets can recognize either the hex-with-dashes UUID-style string or the full URL
that contains it (as of 1.0b11).

You can get these IDs by [searching on the MusicBrainz web
site](http://musicbrainz.org/)  and going to a _release_ page (when tagging full
albums) or a _recording_ page (when tagging singletons). Then, copy the URL of
the page and paste it into beets.


## <a name="plugins"></a> 4. Why can't I use some of the included plugins?

Please make sure you're using the latest version of beets -- you might be using
a version earlier than the one that introduced the plugin. In many cases, the
plugin may be introduced in beets "trunk" (the latest source version) and might
not be released yet. Take a look at [the
changelog](http://readthedocs.org/docs/beets/en/latest/changelog.html) to see
which version added the plugin. (You can type `beet version` to check which
version of beets you have installed.)

If you want to live on the bleeding edge and use the latest source version of
beets, you can [[check out the source|Hacking]].

To see the beets documentation for your version (and avoid confusion with new
features in trunk), [head to the docs](http://beets.readthedocs.org/) and select
your version from the left-hand sidebar (or the buttons at the bottom of the
screen).


## <a name="src"></a> 5. How can I run the latest source version of beets?

Beets sees regular releases (about every six weeks or so), but sometimes it's
helpful to run on the "bleeding edge". To run the latest source:

  1. Uninstall beets. If you installed using `pip`, you can just run `pip uninstall beets`.
  2. Install from source. There are a few easy ways to do this:
    * Use `pip` to install the latest snapshot: just type `pip install beets==dev`.
    * Grab the source using Mercurial (`hg clone https://bitbucket.org/adrian/beets`) or git (`git clone https://github.com/sampsyo/beets.git`). Then `cd beets` and type `python setup.py install`.
    * Use `pip` to install an "editable" version of beets based on an automatic source checkout. For example, run `pip install -e hg+https://bitbucket.org/adrian/beets#egg=beets` to clone beets from BitBucket using Mercurial and install it, allowing you to modify the source in-place to try out changes.

More details about the beets source are available on the [[Hacking]] page.

## <a name="bugs"></a> 6. How do I report a bug in beets?

The [bug tracker](http://code.google.com/p/beets/issues/list) is currently hosted at Google Code. (It will eventually move to GitHub.) [Enter a new issue](http://code.google.com/p/beets/issues/entry) there to report a bug. Please follow these guidelines when reporting an issue:

  * Most importantly: if beets is crashing, please [include the traceback](http://imgur.com/jacoj). Tracebacks can be more readable if you put them in a pastebin (e.g., [Gist](https://gist.github.com/) or [Hastebin](http://hastebin.com/)), especially when communicating over IRC or email.
  * Turn on beets' debug output (using the -v option: for example, ``beet -v import ...``) and include that with your bug report. Look through this verbose output for any red flags that might point to the problem.
  * If you can, try installing the latest beets source code to see if the bug is fixed in an unreleased version. You can also look at the [latest changelog entries](http://beets.readthedocs.org/en/latest/changelog.html) for descriptions of the problem you're seeing.
  * Try to narrow your problem down to something specific. Is a particular plugin causing the problem? (You can disable plugins to see whether the problem goes away.) Is a some music file or a single album leading to the crash? (Try importing individual albums to determine which one is causing the problem.) Is some entry in your configuration file causing it? Et cetera.
  * If you do narrow the problem down to a particular audio file or album, include it with your bug report so the developers can run tests.

If you've never reported a bug before, Mozilla has some well-written [general guidelines for good bug reports](http://www.mozilla.org/bugs/).

## <a name="kill"></a> 7. Control-C does not cancel a "beet import". How do I kill a running import?

Typing a ^C (control-C) control sequence will not halt beets' multithreaded importer while it is waiting at a prompt for user input. Instead, hit "return" (dismissing the prompt) after typing ^C. Alternatively, just type a "b" for "aBort" at most prompts. Typing ^C *will* work if the importer interface is between prompts.

Also note that beets may take some time to quit after ^C is typed; it tries to clean up after itself briefly even when canceled.

(For developers: this is because the UI thread is blocking on `raw_input` and cannot be interrupted by the main thread, which is trying to close all pipeline stages in the exception handler by setting a flag. There is no simple way to remedy this.)

## <a name="locked"></a> 8. The importer crashes, saying "sqlite3.OperationalError: database is locked".

This is a known issue. It affects certain users intermittently and nondeterministically. Unfortunately, the developer can't reproduce the problem and no pattern has yet been discovered among the users that it does affect. Here are some things you can do:

* Adjust your [`timeout` setting](http://beets.readthedocs.org/en/latest/reference/config.html#timeout). Increasing this beyond the default value of 5.0 seems to solve the problem for most users.
* Disable the multithreaded importer with the [`threaded` setting](http://beets.readthedocs.org/en/latest/reference/config.html#threaded). This will certainly solve the problem at the cost of performance.
* Please [email me](mailto:adrian@radbox.org) with details about your setup (OS, Python version, hardware, disk and filesystem, network connection speed). If the error occurs frequently, it would be extremely helpful if you can give me a temporary guest account on your machine to reproduce the problem there.
