## Items

| Column               | Type    | Description |
| ---------------------| --------|-|
| id                   | Integer | |
| path                 | Blob    | |
| album_id             | Integer | |
| title                | Text    | |
| artist               | Text    | |
| artist_sort          | Text    | |
| artist_credit        | Text    | |
| album                | Text    | |
| albumartist          | Text    | |
| albumartist_sort     | Text    | |
| albumartist_credit   | Text    | |
| genre                | Text    | |
| composer             | Text    | |
| grouping             | Text    | |
| year                 | Integer | |
| month                | Integer | |
| day                  | Integer | |
| track                | Integer | |
| tracktotal           | Integer | |
| disc                 | Integer | |
| disctotal            | Integer | |
| lyrics               | Text    | |
| comments             | Text    | |
| bpm                  | Integer | |
| comp                 | Integer | |
| mb_trackid           | Text    | |
| mb_albumid           | Text    | |
| mb_artistid          | Text    | |
| mb_albumartistid     | Text    | |
| albumtype            | Text    | |
| label                | Text    | |
| acoustid_fingerprint | Text    | |
| acoustid_id          | Text    | |
| mb_releasegroupid    | Text    | |
| asin                 | Text    | |
| catalognum           | Text    | |
| script               | Text    | |
| language             | Text    | |
| country              | Text    | |
| albumstatus          | Text    | |
| media                | Text    | |
| albumdisambig        | Text    | |
| disctitle            | Text    | |
| encoder              | Text    | |
| rg_track_gain        | Real    | |
| rg_track_peak        | Real    | |
| rg_album_gain        | Real    | |
| rg_album_peak        | Real    | |
| original_year        | Integer | |
| original_month       | Integer | |
| original_day         | Integer | |
| length               | Real    | |
| bitrate              | Integer | |
| format               | Text    | |
| samplerate           | Integer | |
| bitdepth             | Integer | |
| channels             | Integer | |
| mtime                | Integer | |
| added                | Float   | |
| initial_key          | Text    | |
| lyricist             | Text    | |
| composer_sort        | Text    | |
| arranger             | Text    | |
| r128_track_gain      | Integer | |
| r128_album_gain      | Integer | |
| mb_releasetrackid    | Text    | |
| releasegroupdisambig | Text    | |

Primary key: `id`

## Item Attributes

| Column     | Type    | Description |
| -----------| --------|-|
| id         | Integer | |
| entity_id  | Integer | |
| key        | Text    | |
| value      | Text    | |

Primary key: `id`

Unique keys: `entity_id, key`

Keys: `entity_id`

## Albums

| Column               | Type    | Description |
| ---------------------| --------|-|
| id                   | Integer | |
| artpath              | Blob    | |
| added                | Float   | |
| albumartist          | Text    | |
| albumartist_sort     | Text    | |
| albumartist_credit   | Text    | |
| album                | Text    | |
| genre                | Text    | |
| year                 | Integer | |
| month                | Integer | |
| day                  | Integer | |
| tracktotal           | Integer | |
| disctotal            | Integer | |
| comp                 | Integer | |
| mb_albumid           | Text    | |
| mb_albumartistid     | Text    | |
| albumtype            | Text    | |
| label                | Text    | |
| mb_releasegroupid    | Text    | |
| asin                 | Text    | |
| catalognum           | Text    | |
| script               | Text    | |
| language             | Text    | |
| country              | Text    | |
| albumstatus          | Text    | |
| media                | Text    | |
| albumdisambig        | Text    | |
| rg_album_gain        | Real    | |
| rg_album_peak        | Real    | |
| original_year        | Integer | |
| original_month       | Integer | |
| original_day         | Integer | |
| r128_album_gain      | Integer | |
| releasegroupdisambig | Text    | |

Primary key: `id`

## Album Attributes

| Column     | Type    | Description |
| -----------| --------|-|
| id         | Integer | |
| entity_id  | Integer | |
| key        | Text    | |
| value      | Text    | |

Primary key: `id`

Unique keys: `entity_id, key`

Keys: `entity_id`
