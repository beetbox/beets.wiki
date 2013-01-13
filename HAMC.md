This page describes an early-stage effort to informally standardize a REST/JSON protocol for accessing, streaming, and manipulating music libraries. It's provisionally called HAMC (HTTP API for Music Collections), which could be pronounced like "hammock".

The goal is to define a common interface between music collections (servers) and players (clients) that allows them to interoperate. As an example, beets' [web plugin][] uses a REST/JSON API to communicate between a JavaScript frontend and a Python backend, but there's no reason the same backend couldn't be consumed by, say, an iPhone app. A common protocol would allow similar projects, like [edna2][], [ZX2C4 Music][], and others to interoperate freely.

[web plugin]: http://beets.readthedocs.org/page/plugins/web.html
[zx2c4 music]: http://git.zx2c4.com/zmusic-ng/about/
[edna2]: http://blog.adamweidner.com/edna2.html

## Protocol

This section is currently a *very* rough first stab at defining the very beginnings of a protocol. It's possible it will need to be thrown out entirely and restarted from scratch.

### The Basics

Most endpoints respond with a JSON object. When the response has an HTTP code other than 200, the object must contain a key "error" whose value is a short string describing the error. If the HTTP response code is 200, the object must *not* have an "error" key.

### Tracks

These read-only endpoints give information about individual tracks (i.e., audio files).

* `/tracks/query/QUERY`: Here, `QUERY` is a human-writable, textual description of songs to be matched. The query syntax is implementation-defined. (As an example, here's [beets' query syntax][beets query]; ZX2C4 Music's syntax is similar.) In the response, the "tracks" key contains a list of objects. Each object in the list represents a single matching track.
* `/tracks/ID`: In which `ID` is an integer. In the response, the "track" key contains a single JSON object representing the identified track.
* `/tracks/ID/file`: Rather than a JSON object, this endpoint responds with the audio file corresponding to the identified track. The file is in its native format and the HTTP Content-Type header must be set appropriately. The Content-Disposition header must contain `attachment` and `filename=NAME.EXT`.
* `/tracks/ID/file.EXT`: As with the above endpoint, this responds with an audio file but the file must be in the format indicated by EXT. The available values for EXT are implementation-defined but must at least include "mp3" and "ogg". If the file is already in the requested format, it is returned unmodified; otherwise, a transcoded version is returned.

Each JSON object that represents a track must contain at least the `id` key, which is an integer identifier as described above. Other metadata keys may include:

* `title`
* `artist`
* `albumartist`
* `album`
* `track`
* `tracktotal`
* `disc`
* `disctotal`

(Et cetera. We could probably come up with a very long list here -- the goal being to standardize on a common set of key names for a reasonable subset of possible music metadata.)

### Authentication

TBD.

[beets query]: http://beets.readthedocs.org/page/reference/query.html

## Other Protocols

Existing proprietary or semi-open protocols like [DAAP][], [DLNA][], and [Subsonic][] play a similar role to HAMC. The goal here is to define a simple, easy-to-implement REST/JSON protocol without the legacy baggage of those efforts.

The [MPD][] and [XMMS2][] projects also use network protocols to communicate with clients. Those projects differ from this one in that they focus on remote control over a player rather than remote access to music (i.e., streaming to the client).

[daap]: http://en.wikipedia.org/wiki/Digital_Audio_Access_Protocol
[dlna]: http://www.dlna.org
[subsonic]: http://www.subsonic.org
[mpd]: http://mpd.wikia.com/wiki/Protocol_Reference
[xmms2]: http://xmms2.org/