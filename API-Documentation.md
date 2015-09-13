## Searching artifacts

The application URLS can be requested in `json` format for consumption by other applications. Some examples:

    GET /artifacts.json # listing all artifacts

    GET /artifacts.json?q=guitar # artifacts resulting of a search for 'guitar'

Example output:

    # GET /artifacts.json?q=guitar

    [
      { name: 'Presets for Stick Quintar / Guitar with low z pickup',
        author: 'Broomy',
        file_hash: '233134ac1d5b9da250ee31ba984153bc42ec43158f51216e5f59212e94559519',
        file: '/artifacts/116/BroomTreble.gx',
        license: 'gpl',
        url: 'https://musical-artifacts.com/artifacts/116.json'
      },
      { name: 'D-Juntu! Preset - Djent Preset',
        author: 'Babis Kouvalis',
        file_hash: 'f91c691e94ada2f3c8b94823f0cd0342fd1b9f0cd48fce49d35a15baa2da971d',
        file: '/artifacts/115/D-Juntu_.gx',
        license: 'public',
        url: 'https://musical-artifacts.com/artifacts/115.json'
      }
    ]

## Accessing a single artifact

    GET /artifacts/115.json

    {
      name: 'D-Juntu! Preset - Djent Preset',
      description: 'Here is a preset I made for Djent-ChugChug sounds! I hope you like it!',
      author: 'Babis Kouvalis',
      file_hash: 'f91c691e94ada2f3c8b94823f0cd0342fd1b9f0cd48fce49d35a15baa2da971d',
      related: [ 79, 80, 1, 78, 82 ],
      license: 'public',
      file: '/artifacts/115/D-Juntu_.gx'
    }

## Getting Software meta-data

TODO

### Limits

The API is limited to 60 HTTP requests per minute. 

### Authenticated access

TODO: `Explain how to authenticate api calls and get a bigger access limit. The plan is to register an api token for each client which wants to do POST or PATCH.`

### Sending data to the application

TODO

#### File uploads

TODO

#### Tags

TODO