This page is a work-in-progress while we sort out the details for this process. Currently, this process is very specific to how Eldarion deploys the Scaife Viewer.

High-level overview:

* ensure the `corpus.json` (in scaife-cts-api) is pointing to the desired data (forthcoming `update_corpus_shas` should be helpful for this)
* build / deploy a new scaife-cts-api container image
* set up a new elastic search index
* provision an `n1-standard-96` VM running Docker and the production build of scaife-viewer
  * set `GONDOR_INSTANCE` to `primary` or `dev`
  * ensure PubSub topics are created
  * ensure logstash-indexer is running **TODO: run this on a standalone VM next time**
  * update logstash-indexer to the new index
  * run `bin/cloud-indexer`
* update the ElasticSearch alias to point to the new index
* TODO: Varnish cache reset