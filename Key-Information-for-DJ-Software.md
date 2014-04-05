### Traktor

Stores the key in the following tags

* ID3: TKEY frame
* WMA/ASF: WM/InitialKey
* MPEG-4: com.apple.iTunes:initialkey atom
* others: INITALKEY

using the following values

* musical:C, Cm, C#, Db, C#m, Dbm, ...
* open key or "camelot" format: 1, 1A, 2, 2A, ...

### Echonest

Returns 'key' as an integer from the API, mapping 0,1,...,11 to C,C#,...B.