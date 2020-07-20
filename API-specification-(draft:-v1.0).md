# About this document
We're currently working on vmss 1.0, which will introduce some changes to the API. While we're working on vmsss 1.0, we'll be documenting API changes here.

# Endpoints
## `/auth`
Usage: `/auth/PUBLICKEY/SECRETKEY[/OPTIONS]`

Generates a nonce for API access.

### `/auth/PUBLICKEY/SECRETKEY`

**Return type: JSON**

JSON response is either a standard error response or a {"nonce": "nonce"}

### Possible response examples
If a nonce was successfully issued:

`{"nonce":"fb86f4e90d496789106bf63da51c2db2181b117f925c98807881b57d9ec874509c5cc2d3eb772a3e84deae903e44f4bc49d6c6884a81b26940a3512897f9a55c"}`

If an auth error occurred:

`{"error":"Access forbidden."}`

### `/auth/PUBLICKEY/SECRETKEY/auto`

Usage: `/auth/PUBLICKEY/SECRETKEY/auto`

Generates a nonce for API access and redirects you to the upload endpoint with that nonce or prints an error if an auth error occurred.

**Return type: Redirect or JSON error response**

### `/auth/PUBLICKEY/SECRETKEY/url`

Usage: `/auth/PUBLICKEY/SECRETKEY/url`

Generates a nonce for API access and echoes the URL to the upload endpoint with that nonce or an error response if an auth error has occurred.

**Return type: String (URL) or JSON error response**

## `/upload`
Usage: `/upload/PUBLICKEY/NONCE`

Accepts uploads of video files to this endpoint as a multipart POST.

**Return type: JSON**

JSON response is either an error response or a JSON object containing vmssID and upload:success

### Possible response examples

If a video upload was successful:

`{"upload":"success","id":"7172da5f43226536f7a9383cef46262ed6e475f9862b507dd2b97565650fc823da23e8b083250071e1f2098f5deed3da8fe0d3379df376f4d8cc6c75fb3331d5"}`

If a video upload failed (in development environments):

`{"error":"internalError","data":"Filetype not allowed"}`

If a video failed (in production environments):

`{"error":"internalError"}`

## `/video`

Usage: `/video/VMSSID`

Accepts a vmssID of a video and returns all available public metadata about it.

**Return type: JSON**

JSON response is either an error response or a JSON object containing URLs of video files in different formats and resolutions.

### Possible response examples
For a valid vmssID and a processed video:

`{"video":{"vmssID":"51c98b0dd7e80af7c4051fd6afa7b6a02a923c0a76eecc209155d32b2017c93af528da3e44b6c079a49efe91170556c20ffaff34ab5a413b3097cd41b51f714d","data":null,"files":"{\"webm\":{\"360p\":\"uploads\\\/51c98b0dd7e80af7c4051fd6afa7b6a02a923c0a76eecc209155d32b2017c93af528da3e44b6c079a49efe91170556c20ffaff34ab5a413b3097cd41b51f714d_webm_360p.webm\"}}"}}`

For a valid vmssID and a video that hasn't been processed:

`{"video":{"vmssID":"92852bc73ab193e4a930d31ede46a7cf4cbec07d0301023ded9eb39314a4614bd55abf554d2ccda9e791bf3219cd60417fa743e878f6ecf1ed4647075cec8734","data":null,"files":null}}`

For an invalid vmssID:
`{"video":{"vmssID":null,"data":null,"files":null}}`

## `/queue`

### v1.0
Removed.

### v0.2
The queue endpoint is no longer functional in API v0.2 - use `./vmssCLI.php queue` instead. It will be removed in v0.3.

### v0.1
Usage: `/queue/QUEUEKEY`

Starts execution of the next task in the queue if the QUEUEKEY is valid.

Cron a request to this endpoint for automatic queue handling.

**Return type: (empty response)**

## `/markAsDone`

### v1.0
Removed

### v0.2

The markAsDone endpoint has been deprecated in v0.2. It will be removed in v0.3, as automatic queue handling is introduced.

### v0.1 

Usage: `/markAsDone/QUEUEID/VMSSID/FILENAME/RESOLUTION/FORMAT/QUEUEKEY`

Marks the queue item with QUEUEID as processed and saves the converted metadata with the VMSSID-marked video if the QUEUEKEY is valid. 

This endpoint isn't meant to be used except by vmss itself using curl on the command line to signal that ffmpeg successfully finished.

**Return type: (empty response)**