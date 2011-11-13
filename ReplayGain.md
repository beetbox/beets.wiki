Utilizes rgain (http://pypi.python.org/pypi/rgain) library to calculate and tag imported files.

Installation
---
Install rgain library: `pip install rgain`


Add `replaygain` to the `plugins` line within ~/.beetsconfig
```
[beets]
plugins = replaygain
```

Configuring
---
Add a replaygain block to ~/.beetsconfig (optional)
```
[replaygain]
   mp3_format: fb2k
   overwrite: False
```

*Options:*

* `mp3_format` (optional) - The format to use when writing mp3 tags. Values: ql, fb2k, mp3gain. For more information see [rgain](https://bitbucket.org/fk/rgain).
* `overwrite` (optional) - Overwrite existing replaygain tags. Values: True, False


# Notes
Here are some notes about folding ReplayGain support into beets. The effort will be based on [beets-replaygain](https://github.com/Lugoues/beets-replaygain) by Lugoues, but it would be great to remove the dependency on [rgain](https://bitbucket.org/fk/rgain/).

Tags
----

There are four values to be stored: track gain, track peak, album gain, and album peak. The gains are formatted, according to the [spec][rg], as "[-]x.xx dB". The peaks are formatted as "x.xxxxxx" (six digits after the decimal point). The spec lists a number of things that should be tolerated, such as missing/malformed "dB" suffixes, a leading + character, etc.

The spec does not specify a "reference loudness" field, but apparently some tools use it. The standard seems to have settled on 89 dB as a reference gain, so perhaps it's not necessary to keep track of this.

Vorbis/FLAC/etc field names: `replaygain_{track,album}_{peak,gain}`, `replaygain_reference_loudness`.

ID3 in the style of Quod Libet: `RVA2` frame with `desc` set to "track" or "album". `channel=1`, and the frame contains `gain` and `peak` fields. Also, a `TXXX` frame is used with `desc="QuodLibet::replaygain_reference_loudness"` is used.

ID3/AAC in the style of foobar2000: `TXXX` frames with `desc` set to the names used in Vorbis/FLAC/etc. This style seems to be blessed in the [ReplayGain standard][rg].

[rg]: http://wiki.hydrogenaudio.org/index.php?title=ReplayGain_1.0_specification#Metadata_format

ID3 in the style of iTunes: `iTunNORM` frame. Contents seem to be packed in hexadecimal. This is perhaps future work; some ideas could come from [this hard-to-read script](http://media.scottr.org/album_soundcheck.py) that converts between ReplayGain and iTunes format.