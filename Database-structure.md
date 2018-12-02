## Items

| Column               | Type    | Description                               |
| ---------------------| --------|-------------------------------------------|
| id                   | Integer | Unique Item ID (beets internal)           |
| path                 | Blob    | Absolute path to the file                 |
| album_id             | Integer | ID of the Album the Item belongs to       |
| title                | Text    | Track title                               |
| artist               | Text    | Track artist                              |
| artist_sort          | Text    | Track artist sort name                    |
| artist_credit        | Text    | Track artist credit                       |
| album                | Text    | Release name                              |
| albumartist          | Text    | Release artist                            |
| albumartist_sort     | Text    | Release artist sort name                  |
| albumartist_credit   | Text    | Release artist credit                     |
| genre                | Text    | Genre                                     |
| composer             | Text    | Track composer                            |
| grouping             | Text    | Genre group                               |
| year                 | Integer | Year of track publication                 |
| month                | Integer | Month of track publication                |
| day                  | Integer | Day of track publication                  |
| track                | Integer | Track number on the album/medium          |
| tracktotal           | Integer | Total amount of tracks on the release     |
| disc                 | Integer | Medium number of the release              |
| disctotal            | Integer | Total amount of mediums of the release    |
| lyrics               | Text    | Lyrics                                    |
| comments             | Text    | Comments                                  |
| bpm                  | Integer | Beats per minute                          |
| comp                 | Integer | Whether the release is a compilation or not |
| mb_trackid           | Text    | MusicBrainz Recording ID                  |
| mb_albumid           | Text    | MusicBrainz Release ID                    |
| mb_artistid          | Text    | MusicBrainz Artist ID                     |
| mb_albumartistid     | Text    | MusicBrainz Release Artist ID             |
| albumtype            | Text    | Release type                              |
| label                | Text    | Label name                                |
| acoustid_fingerprint | Text    | AcoustID fingerprint                      |
| acoustid_id          | Text    | AcoustID ID                               |
| mb_releasegroupid    | Text    | MusicBrainz Release Group ID              |
| asin                 | Text    | Amazon Standard Identification Number     |
| catalognum           | Text    | Catalog number of the Release             |
| script               | Text    | Script used for tracklist                 |
| language             | Text    | Language used for tracklist               |
| country              | Text    | Publication country                       |
| albumstatus          | Text    | Release status                            |
| media                | Text    | Media used for release                    |
| albumdisambig        | Text    | Release disambiguation                    |
| disctitle            | Text    | Medium title                              |
| encoder              | Text    | Name of the encoder                       |
| rg_track_gain        | Real    | ReplayGain track gain                     |
| rg_track_peak        | Real    | ReplayGain track peak loudness            |
| rg_album_gain        | Real    | ReplayGain album gain                     |
| rg_album_peak        | Real    | ReplayGain album peak loudness            |
| original_year        | Integer | First year of publication                 |
| original_month       | Integer | First month of publication                |
| original_day         | Integer | First day of publication                  |
| length               | Real    | Track length                              |
| bitrate              | Integer | Bitrate                                   |
| format               | Text    | Audio format                              |
| samplerate           | Integer | Samplerate                                |
| bitdepth             | Integer | Bit depth                                 |
| channels             | Integer | Number of audio channels                  |
| mtime                | Integer | File modification time                    |
| added                | Float   | Added to collection timestamp             |
| initial_key          | Text    | Initial key                               |
| lyricist             | Text    | Track lyricist                            |
| composer_sort        | Text    | Track composer sort name                  |
| arranger             | Text    | Track arranger                            |
| r128_track_gain      | Integer | EBU R128 track gain                       |
| r128_album_gain      | Integer | EBU R128 album gain                       |
| mb_releasetrackid    | Text    | MusicBrainz Track ID                      |
| releasegroupdisambig | Text    | Release group disambiguation              |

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
