For our first version, we need to implement:

* video uploads API 
  * preferrably, with signed requests
* video storage (in webroot)
  * we need to store paths and filenames in a database
* video transcoding
  * this should be done using ffmpeg or something similar
  * we need to _at least_ transcode to 16:9 1080p, 720p, 480p, 360p depending on the uploaded video
  * mp4 with h.264 and aac seems the best supported format for the html5 video tag, but webm with vp8 and vorbis also seems decently supported by browsers and gets us some additional performance benefits - so we could probably support both? (see: https://developer.mozilla.org/en-US/docs/Web/HTML/Supported_media_formats
* queueing for video transcoding
* byte-ranging on the server
* video fetch API
  * should reply to a request (video id) with all available video resolutions, formats and their respective URLs

As discussed, I'm suggesting to use PHP + PostgreSQL + nginx + ffmpeg on Linux.

The use case is as follows:

_For uploads_
* the web app for competition applications sends a request (with a secret key) to fetch a nonce
* vmss returns the nonce and stores it in the database
* the web app serves the upload form to the client with the respective nonce
* the client sends an upload request to vmss
  * i'd suggest using uppy with xhr uploads (either html multipart or put): https://uppy.io/docs/xhr-upload/
* vmss gets the video, puts it in the queue and stores it on the server
* vmss returns the video id to the client

_For streaming_
* the client (or web app serving client code) requests video URLs by the video id
* vmss replies with video formats and resolutions available
* the client uses that data to generate the player
  * i'd suggest using plyr.io for that