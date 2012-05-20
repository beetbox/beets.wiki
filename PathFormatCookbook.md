Path Format Cookbook
====================

This page collects useful incantations for accomplishing cool stuff with beets' [path formats][].

[path formats]: http://readthedocs.org/docs/beets/-/reference/pathformat.html
[inline]: http://readthedocs.org/docs/beets/-/plugins/inline.html

Disc Directories
----------------

For multi-disc releases, you might want to create "Disc N" directories inside each album directory. Use the [inline plugin][inline] along with the `%if{}` function to accomplish this.

    [beets]
    plugins: inline

    [paths]
    default: $albumartist/$album%aunique{}/%if{$multidisc,Disc $disc/}$track $title

    [pathfields]
    multidisc: 1 if disctotal > 1 else 0
