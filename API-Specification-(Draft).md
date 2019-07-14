# Endpoints
## `/auth`
Usage: `/auth/PUBLICKEY/SECRETKEY`

Generates a nonce for API access.

Return type: JSON

JSON response is either a standard error response or a {"nonce": "nonce"}

## `/upload`
Usage: `/upload/NONCE`

Accepts uploads of video files to this endpoint as a multipart POST.

Return type: JSON

JSON response is either an error response or a JSON object containing videoID and possibly other info.
## `/video`

Usage: `/video/VIDEOID`

Accepts a video ID and returns all available public metadata about it.

Return type: JSON

JSON response is either an error response or a JSON object containing URLs of video files in different formats and resolutions.

