This page describes an early-stage effort to informally standardize a REST/JSON protocol for accessing, streaming, and manipulating music libraries. It's provisionally called HAMC (HTTP API for Music Collections), which could be pronounced like "hammock".

The goal is to define a common interface between music collections (servers) and players (clients) that allows them to interoperate. As an example, beets' [web plugin][] uses a REST/JSON API to communicate between a JavaScript frontend and a Python backend, but there's no reason the same backend couldn't be consumed by, say, an iPhone app. A common protocol would allow similar projects, like [edna2][], [ZX2C4 Music][], and others to interoperate freely.

[web plugin]: http://beets.readthedocs.org/page/plugins/web.html
[zx2c4 music]: http://git.zx2c4.com/zmusic-ng/about/
[edna2]: http://blog.adamweidner.com/edna2.html

## Other Protocols

Existing proprietary or semi-open protocols like [DAAP][], [DLNA][], and [Subsonic][] play a similar role to HAMC. The goal here is to define a simple, easy-to-implement REST/JSON protocol without the legacy baggage of those efforts.

The [MPD][] and [XMMS2][] projects also use network protocols to communicate with clients. Those projects differ from this one in that they focus on remote control over a player rather than remote access to music (i.e., streaming to the client).

[daap]: http://en.wikipedia.org/wiki/Digital_Audio_Access_Protocol
[dlna]: http://www.dlna.org
[subsonic]: http://www.subsonic.org
[mpd]: http://mpd.wikia.com/wiki/Protocol_Reference
[xmms2]: http://xmms2.org/