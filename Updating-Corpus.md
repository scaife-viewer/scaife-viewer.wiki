This page is a work-in-progress while we sort out the details for this process. Currently, this process is very specific to how Eldarion deploys the Scaife Viewer.

High-level overview:

* ensure the `corpus.json` (in scaife-cts-api) is pointing to the desired data
* build / deploy a new scaife-cts-api container image
* provision an `n1-standard-96` VM running Docker and the production build of scaife-viewer
  * set `GONDOR_INSTANCE` to `primary` or `dev`
  * ensure PubSub topics are created
  * ensure logstash-indexer is running
  * run `bin/cloud-indexer`