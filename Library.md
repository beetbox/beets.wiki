Library Design
==============

In beets, the *library* is the database of music files and their tags. It forms the core of beets, abstracting songs and albums for manipulation in various ways. This page describes some design details about the library component. 

Modification Times (mtime)
--------------------------

In beets 1.0b11, we added filesystem mtime tracking to help speed up the `update` command (which needs to check whether the database is in sync with the filesystem). Here's the original [ticket on Google Code][ticket]. This feature turns out to be sort of complicated, so this page explains the design motivation for this feature (in the hopes that mtimes will be useful for other functionality in the future).

For any Item, there are two mtimes: the *on-disk* mtime (maintained by the OS) and the *database* mtime (maintained by beets). Correspondingly, there is on-disk metadata (ID3 tags, for example) and DB metadata. The goal with the mtime is to ensure that the on-disk and DB mtimes match when the on-disk and DB metadata are in sync; this lets beets do a quick mtime check and avoid rereading files in some circumstances.

Specifically, beets attempts to maintain the following invariant: *If the on-disk metadata differs from the DB metadata, then the on-disk mtime must be greater than the DB mtime.* As a result, it is always valid for the DB mtime to be zero (assuming that real disk mtimes are always positive). However, whenever possible, beets *tries* to set `db_mtime = disk_mtime` at points where it knows the metadata is synchronized. When it is possible that the metadata is out of sync, beets can then just set `db_mtime = 0` to return to a consistent state.

This leads to the following implementation policy:

* On every write of disk metadata (`Item.write()`), the DB mtime is updated to match the post-write disk mtime.
* Same for metadata reads (`Item.read()`).
* On every modification to DB metadata (`item.field = ...`), the DB mtime is reset to zero.

[ticket]: http://code.google.com/p/beets/issues/detail?id=227