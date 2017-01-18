The **beets cookbook** features short guides on using beets to do stuff with your music collection. Whether you're new to beets or a seasoned beets veteran, this set of tips should help you discover new stuff that beets can do.


Automatically Add New Music To Your Library
-------------------------------------------

As a command-line tool, beets is perfect for automated operation via a cron job or the like. To use it this way, you might want to use these options in your [config file][conf].

    [beets]
    import_incremental: yes
    import_quiet: yes
    import_log: /path/to/log.txt

The `import_incremental` option will skip importing any directories that have been imported in the past. `import_quiet` avoids asking you any questions (since this will be run automatically, no input is possible). (You might also want to use the `import_quiet_fallback` options to configure what should happen when no near-perfect match is found -- this option depends on your level of paranoia). Finally, `import_log` will make beets record its decisions so you can come back later and see what you need to handle manually.

The last step is to set up cron or some other automation system to run `beet import /path/to/incoming/music`.

[conf]: http://beets.readthedocs.org/page/reference/config.html


Fetch Album Art
---------------

Beets automatically fetches album art for every album it imports! So, just by running `beet import /path/to/album`, you'll download an album art image and place it alongside the imported files.

By default, however, beets does not embed the cover art into the files themselves. (This is required for some players, like iPods, to view the album art.) To embed album art, enable the [embedart][] plugin.

[embedart]: http://readthedocs.org/docs/beets/en/latest/plugins/embedart.html


Deeply Customize Your Filenames
-------------------------------

When beets imports files, it can optionally copy them into your library directory with a custom filename structure. The directory and filenames are determined by the [path formats][] specified in your config file. There are a number advanced techniques you can use to do crazy stuff with your path formats.

* [Functions][func]: Path formats can be customized using included *functions* that transform text, select parts of it, or conditionally include it.
* The [inline][] plugin lets you customize path formats using Python code. You can use it to define new fields like `$artist` or `$title` based on Python expressions.

[path formats]: http://readthedocs.org/docs/beets/en/latest/reference/pathformat.html
[func]: http://readthedocs.org/docs/beets/en/latest/reference/pathformat.html#functions
[inline]: http://readthedocs.org/docs/beets/en/latest/plugins/inline.html


Useful Reports
-------------------------------

Since beets has a quite powerful query tool, This list contains some useful and powerful queries to run on your library.

* See a list of all albums which have files which are 128 bit rate `beet list bitrate:128000`
 * Replace 12800 with whatever bitrate you are looking for
* See a list of all albums with the tracks listed in order of bit rate `beet ls -f '$bitrate $artist - $title' | sort -n`
* See a list of all albums with the tracks listed in order of sample rate `beet ls -f '$samplerate $artist - $title' | sort -n`
* See a list of albums and their formats (note that beet ls --album -f '... $format' doesn't do what you want, because there is no notion of an album format). If an album's tracks exist in multiple formats, the album will appear in the list once for each format. `beet ls -f '$albumartist $album $format' | sort | uniq`