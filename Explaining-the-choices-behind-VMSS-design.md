## Why this document?

Understanding why software works the way it works is difficult from just reading code and explaining **why** we made some choices along the way could help future contributors.

## Why are transcoding jobs done all-at-once, instead of on-demand or on-upload?

VMSS was originally made to run on a single server that's also used for streaming. As we don't have to be able to serve videos instantly (i.e. we have at least a few days until we have to be able to stream videos) and we don't want to negatively impact web performance, we can run a cronjob at non-peak-times to transcode videos from the queue.

This will hopefully change in the future as VMSS starts supporting transcoding at scale.

## Why such a relaxed CORS policy?

VMSS is a service that must be accessible from all client apps. This will change in the future, but currently, it's fair to allow any origin.

## Why does VMSS use SQL for queueing?

Because we didn't need a separate queue: VMSS was originally made to run on a single server, and for that, just a SQL queue was more than enough.

However, this will change in the future as VMSS starts supporting transcoding at scale.

## Why doesn't VMSS have admin tools?

VMSS does have some admin tools in vmssCLI, but video management isn't one of them. This is an area we will certainly improve in the future, but for the time being, we're not focused on that as jumping into SQL isn't a big issue for us.