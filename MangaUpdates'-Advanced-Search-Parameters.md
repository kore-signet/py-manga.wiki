separator is _

## order by
  field 'order_by'
  values:
    - 'title'
    - 'rating'
    - 'year'

## Categories & Tags:
field 'category'
values in category/tag dictionary

## genres to include:
 field 'genre'
 values:
  - 'Action'
  - 'Adult'
  - 'Adventure'
  - 'Comedy'
  - 'Doujinshi'
  - 'Drama'
  - 'Ecchi'
  - 'Fantasy'
  - 'Gender Bender'
  - 'Harem'
  - 'Hentai'
  - 'Historical'
  - 'Horror'
  - 'Josei'
  - 'Lolicon'
  - 'Martial Arts'
  - 'Mature'
  - 'Mecha'
  - 'Mystery'
  - 'Psychological'
  - 'Romance'
  - 'School Life'
  - 'Sci-fi'
  - 'Seinen'
  - 'Shotacon'
  - 'Shoujo'
  - 'Shoujo Ai'
  - 'Shounen'
  - 'Shounen Ai'
  - 'Slice of Life'
  - 'Smut'
  - 'Sports'
  - 'Supernatural'
  - 'Tragedy'
  - 'Yaoi'
  - 'Yuri'

## genres to exclude:
 'exclude_genre'

## License Options
  field 'licensed'
  values:
    - 'yes' -> show only licensed manga
    - 'no' -> show only unlicensed manga

## Extended Options
  field 'filter'
  values (only one allowed):
    - empty -> show all
    - 'scanlated' -> only completely scanlated
    - 'completed' -> only show completed (including oneshots) manga
    - 'oneshots' -> only show oneshots
    - 'no_oneshots' -> exclude oneshots
    - 'some_releases' -> only show manga with at least one release
    - 'no_releases' -> only show manga with no releases

## Type
  field 'type':
  values (only one allowed):
    - 'artbook'
    - 'doujinshi'
    - 'drama_cd'
    - 'filipino'
    - 'indonesian'
    - 'manga'
    - 'manhwa'
    - 'manhua'
    - 'novel'
    - 'oel'
    - 'thai'
    - 'vietnamese'
    - 'malaysian'
