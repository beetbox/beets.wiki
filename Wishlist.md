This page is for brainstorming ideas that should make into beets after the core
functionality is basically working. When will we get around to any of it? Nobody
knows!

# Ideas

## General

  * distributedness (play music elsewhere, store a subset of music, edit tags elsewhere...)
  * more extensible (multiple-file) artwork handling
  * convert from iTunes
  * playlists
  * query strings
    * "quoted phrases"
    * -exclusion (i.e., NotQuery)
  * more robust destination filename production
    * deal with duplicates (iTunes' solution: append a serial number to uniquify)
  * tag-based organizing of music (with tags fetched from last.fm)
  * data collection during imports to help optimize thresholds and such
  * major refactoring of importer workflow to be UI-agnostic
    * Specifically: importing in the Web UI? Or a native UI of some kind?
  * Somebody in the IRC channel (martian?) suggested that there could be an asynchronous, extensible API for making decisions for the autotagger. This way, the command-line autotagger could have a simple Web-based decision-making interface where you provide all the necessary input at once. As part of this, you can imagine a revamping of the importer workflow that has several atomic steps: (1) add files (in place) to the library, marked as unprocessed; (2) manipulate the database tags, doing the real autotagging work; (3) moving/copying; (4) writing tags. The progress through this workflow could be recorded in the database and thus be paused and restarted.

## Interfaces

  * iTunes library exporter? If you remove the binary database file, it will be
    regenerated from the XML file ([iTunes
    module](http://www.math.columbia.edu/~bayer/Python/iTunes/index.html))
  * Library Cleaner GUI (add & fix bad tags)
  * back-end plugin for media players (Banshee, for instance)? 
  * a Web interface (with a well-defined REST/JSON API)

## Little utilities

  * crap checker: report 128kbps MP3s, releases ripped by different encoders...
  * new release finder: what else is available by artists I already have some
    of? ([pylbum](http://code.google.com/p/pylbum/source/browse/) has a similar
    idea)
  * also which albums are not on a specified tracker and can be uploaded
  * evict: list items in my library folder that aren't in the database (or delete them)
  * manage your [MusicBrainz
    "collection"](http://wiki.musicbrainz.org/MusicCollection)

## Plugins

  * plugin for moving additional files (like cuesheets, scans etc.) into library on import
  * This would work in the following way:
in the config file you would enable the "move additional files" plugin (maybe "filemove" plugin for short) and configure it based on file type.
Also it would be very useful to define the level of files, that is the album folder level (move the album folder files to the associated $album folder and the artist level (move the files found in the artist root folder to the $albumartist/$artist) folder. Also a move/copy option and a delete previous/empty folder could also be great
in terms of the config file i assume it would look like this
`plugins: bpd fetchart embedart replaygain mpdupdate fromfilename filemove `
`filemove:
    type: *.jpg *.png *.lyric *.lyrics`
    `level: 2`

Then when you start beet import it will move/copy the audio files and arrange them but in addition will move/copy the associated files to the respective locations based on the configs that is:
album level files -> album folder
artist levelfiles -> artist root folder

