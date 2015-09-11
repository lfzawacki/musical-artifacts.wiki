## Searching artifacts

The application URLS can be request in `json` format for consumption by other applications. Some examples:

    GET /artifacts.json # listing all artifacts

    GET /artifacts.json?q=guitar # artifacts resulting of a search for 'guitar'

## Accessing a single artifact

    GET /artifacts/42.json # get the artifact with id 42

## Getting Software meta-data

TODO

### Limits

60 HTTP settings per minute. 

TODO: `Explain public API limits.`

### Authenticated access

TODO: `Explain how to authenticate api calls and get a bigger access limit.`

### Sending data to the application


#### File uploads

#### Tags

TODO