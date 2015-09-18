## Searching artifacts

The application URLS can be requested in `json` format for consumption by other applications. Some examples:

    GET /artifacts.json # listing all artifacts

    GET /artifacts.json?q=guitar # artifacts resulting of a search for 'guitar'

If you need help creating a search query, just search for the relevant artifacts in the web UI and copy the URL and use it with `artifacts.json` instead of `artifacts`.

##### Example search output:

    # GET /artifacts.json?q=guitar

    [
      {
        name: 'Presets for Stick Quintar / Guitar with low z pickup',
        author: 'Broomy',
        file_hash: '233134ac1d5b9da250ee31ba984153b...',
        file: '/artifacts/116/BroomTreble.gx',
        license: 'gpl',
        url: 'https://musical-artifacts.com/artifacts/116.json'
      },
      {
        name: 'D-Juntu! Preset - Djent Preset',
        author: 'Babis Kouvalis',
        file_hash: 'f91c691e94ada2f3c8b94823f0cd0342...',
        file: '/artifacts/115/D-Juntu_.gx',
        license: 'public',
        url: 'https://musical-artifacts.com/artifacts/115.json'
      }
    ]

## Accessing a single artifact

    GET /artifacts/115.json

    {
      "id": 115,
      "name": "D-Juntu! Preset - Djent Preset",
      "description": "Here is a preset I made for Djent-ChugChug sounds! I hope you like it!",
      "author": "Babis Kouvalis",
      "file_hash": "f91c691e94ada2f3c8b94823f0cd0342fd1b9f0cd48fce49d35a15baa2da971d",
      "related": [ 79, 80, 1, 78, 82 ],
      "license": "public",
      "tags": [ "djent", "guitar", "chug" ],
      "apps": [ "guitarix" ],
      "formats": [ "gx" ],
      "mirrors": [],
      "more_info": ["https://youtu.be/JRRFaSC7WPY"],
      "download_count": 28,
      "file": "/artifacts/115/D-Juntu_.gx"
    }

## Getting metadata for searches

You can query additional data provided by the application to help you filter your searches. Currently the data is available for licenses, tags, apps and file formats.

#### Licenses

    GET /licenses.json

##### Examples

    curl https://musical-artifacts.com/licenses.json

    [
      { id: 1,
        name: 'Public Domain',
        short_name: 'public',
        license_type: 'public'
      },
      { id: 2,
        name: 'Creative Commons Attribution 4.0 Unported License.',
        short_name: 'by',
        license_type: 'cc'
      },
      { id: 3,
        name: 'Creative Commons Attribution-ShareAlike 4.0 Unported License.',
        short_name: 'by-sa',
        license_type: 'cc'
      },
      ...
    ]

#### Tags

    GET /searches/tags.json

You can also filter the searches via the `q=term` parameter

    GET /searches/tags.json?q=term

If you want to you can skip the `.json` on the URL, so this is also a valid call:

    GET /searches/tags?q=search

##### Examples

    curl https://musical-artifacts.com/searches/tags.json

    # ["preset","guitar","distortion","rock","heavy metal","clean","reverb","piano", ... ]

    curl https://musical-artifacts.com/searches/tags.json?q=gui

    # ["guitar", "gui"]

#### Apps

    GET /searches/apps.json

Like tags, you can skip the '.json' in the URL and filter via the 'q' parameter.

##### Examples

    curl https://musical-artifacts.com/searches/apps.json

    # ["guitarix","zynaddsubfx","yoshimi","linuxsampler","qsampler","fantasia","fluidsynth","qsynth","carla","timidity","sf2","ardour", "helm"]

    curl https://musical-artifacts.com/searches/apps.json?q=helm

    # ["helm"]

#### File Formats

    GET /searches/formats.json

Like tags, you can skip the '.json' in the URL and filter via the 'q' parameter.

##### Examples

    curl https://musical-artifacts.com/searches/formats.json

    # ["gx","xmz","xiz","xpf","gig","sf2","sfz","zip","bz2","tar.xz","xz"]

    curl https://musical-artifacts.com/searches/formats.json?q=g

    # ["gx", "gig"]

## Limits

The API is limited to 60 HTTP requests per minute. 
