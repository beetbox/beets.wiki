We get some Frequently Asked Questions in the #beets IRC channel from time to
time and usually the answers people comes up with themselves, though at first
logical, are not correct because an understanding of the inner workings of beets
is lacking.

Here's an attempt to answer a few.


# 1. Beets can't find a match

Yes, this can happen. There are a number of possibilities: 

* First, make sure the album is in [the MusicBrainz
  database](http://musicbrainz.org/) the MusicBrainz database. You can search
  on their site to make sure it's cataloged there. (If not, anyone can edit
  MusicBrainz -- so consider adding the data yourself.)
* Beets won't show you possibilities from MusicBrainz with a mismatched number
  of tracks. That is, if your album is missing tracks or has additional tracks
  beyond what the MB database reflects, then you'll never see a match for that
  album. (This is because beets wouldn't know how to apply metadata to your
  files in this case.) 
  [Issue #33](http://code.google.com/p/beets/issues/detail?id=33)
  proposes adding a system that automatically detects and reports
  this situation. In the mean time, you might consider adding the tracks you
  do have -- if you have a partial album -- using the "singleton" import mode
  (choose T for "as Tracks" at the tagger prompt).
* There are also some issues with multi-disc albums. See the relevant FAQ
  answer below.
* If the track by itself contains no metadata at all, beets won't be able to
  guess the artist and album. Beets currently can't derive that information
  from the filesystem hierarchy. Consider using [acoustic
  fingerprinting](http://beets.readthedocs.org/en/latest/plugins/lastid.html)
  for these files.

If none of these situations apply and you're still having trouble tagging
something, please [file a bug
report](http://code.google.com/p/beets/issues/entry).

## 1.1. But I entered the exact MusicBrainz ID

Unfortunately, entering an MBID won't help if there's a mismatch in the number
of tracks (see above).


# 2. Beets doesn't seem to query MusicBrainz

Beets will exit with an error if it can't contact MusicBrainz. It's more likely
that there's no match for your album -- please see the previous question.


# 3. How does beets handle multi-disc albums?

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


# 4. What is a MusicBrainz ID?

An MBID looks like one of these:

* `http://musicbrainz.org/release/ded77dcf-7279-457e-955d-625bd3801b87`
* `d569deba-8c6b-4d08-8c43-d0e5a1b8c7f3`

Beets can recognize either the hex-with-dashes UUID-style string or the full URL
that contains it (as of 1.0b11).

You can get these IDs by [searching on the MusicBrainz web
site](http://musicbrainz.org/)  and going to a _release_ page (when tagging full
albums) or a _recording_ page (when tagging singletons). Then, copy the URL of
the page and paste it into beets.


# 5. Why can't I use some of the included plugins?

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
