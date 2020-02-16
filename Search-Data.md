You can access mangaupdate's search function using the appropriately named search function:
```py
import pymanga
pymanga.search('still sick')
```

**Search data formatting**
Search data is returned in the form of a dictionary, containing the results for new releases, series, scanlators and authors.

(query: 'still sick'. results truncated for brevity)
```json
{ 'authors': [ { 'genres': [ 'Action',
                             'Comedy',
                             'Josei',
                             'Martial Arts',
                             'Romance',
                             'School Life'],
                 'id': '33387',
                 'name': 'Sick Frog',
                 'series': '1'},
               { 'genres': [],
                 'id': '38911',
                 'name': "Smokin' Sick Style (ROKUMONSEN Kako)",
                 'series': '0'}
  'releases': [ { 'chp': '12',
                  'date': '02/15/20',
                  'group': 'Jupiter Scanlations',
                  'id': '157143',
                  'name': 'She Is Still Cute Today',
                  'vol': 'None'},
                { 'chp': '27',
                  'date': '02/13/20',
                  'group': 'Poniente Scans',
                  'id': '150014',
                  'name': 'For Himeno-chan, Love Is (Still) Too Early',
                  'vol': '3'},
  'scanlators': [ { 'active': 'No',
                    'contact': 'http://bato.to/group/_/s/still-no-gf-r5611',
                    'id': '6923',
                    'name': 'still no gf'}],
  'series': [ { 'genres': ['Comedy', 'Drama', 'ShoujoAi', 'SliceofLife'],
                'id': '148031',
                'name': 'Still Sick',
                'rating': '7.52',
                'year': '2018'},
              { 'genres': ['Comedy', 'Romance', 'Yaoi', 'SliceofLife'],
                'id': '116590',
                'name': 'Sick',
                'rating': '7.75',
                'year': '2014'},
              { 'genres': ['Romance', 'Drama', 'Yaoi', 'Tragedy'],
                'id': '1130',
                'name': 'Lovely Sick',
                'rating': '7.70',
                'year': '2003'}]}

```