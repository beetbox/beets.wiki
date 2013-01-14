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

*Comment: What if the server isn't capable of transcoding to EXT (or doesn't transcode at all)? Why not use HTTP's built-in Accept: headers to handle this instead of `/tracks/ID/file.EXT`? Then you could send 406 Not Acceptable for an unsupported format and avoid reimplementing content type negotiation at a higher level. If there is a practical reason I am missing why this cannot be done, please explain.*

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

TBD. Options include HTTP basic auth or cookies controlled by POST requests.

### Pagination

Also TBD. Since some queries can return many songs, it may be worthwhile to define an interface for (optionally) retrieving them in chunks to avoid, for example, blocking the browser thread with an enormous JSON decode.

### Server Information

These endpoints are related to the operation of the music server.

* `/server`: Get information about the server. Keys in the response object include:
  * `name`: The name of the HAMC host software package.
  * `version`: Version number of the same.

### Web Frontends

While many applications can use the HAMC protocol, HTML/CSS/JavaScript clients are likely to be particularly useful. In particular, a `GET /` request should yield a useful HTML page.

But multiple frontends could potentially be used with the same backend. As a practical consideration, frontends must be served from the same host as the API to avoid violating same-origin security policies. So additional interfaces can be hosted under `/fe/NAME/` where NAME is a string identifying the particular frontend. In this case, the root URL, `/`, could be an alias for one particular interface -- say, `/fe/default/`.

This API was designed so that a Web frontend can be written with static HTML, CSS, and JavaScript, so an HAMC server could conceivably ship decoupled from any particular frontend and load separate interface packages on-demand. As an example, a user of beets could run "beet web --frontend /path/to/interface" to run with a particular Web interface.

[beets query]: http://beets.readthedocs.org/page/reference/query.html

## Other Protocols

Existing proprietary or semi-open protocols like [DAAP][], [DLNA][], and [Subsonic][] play a similar role to HAMC. The goal here is to define a simple, easy-to-implement REST/JSON protocol without the legacy baggage of those efforts.

The [MPD][] and [XMMS2][] projects also use network protocols to communicate with clients. Those projects differ from this one in that they focus on remote control over a player rather than remote access to music (i.e., streaming to the client).

[daap]: http://en.wikipedia.org/wiki/Digital_Audio_Access_Protocol
[dlna]: http://www.dlna.org
[subsonic]: http://www.subsonic.org
[mpd]: http://mpd.wikia.com/wiki/Protocol_Reference
[xmms2]: http://xmms2.org/