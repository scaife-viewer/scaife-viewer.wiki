Infrastructure for scaife.perseus.org (Perseus 5) has been evolved over the years.

### 2018
- Kubernetes deployment on Eldarion Cloud
  - Web
  - HTTP Cache
  - CTS API
  - Database
  - ElasticSearch Cluster
- Reindexing via Google Cloud Pub Sub
  - Chosen for high throughput; allowed use of high-memory / high-cpu instances on Google Cloud Compute
  - Even with increased resources, reindexing could take 5 to 6 hours.
- Deploying would involve updating [scaife-cts-api](https://github.com/scaife-viewer/scaife-cts-api); no versioning.

### 2020
- Retired Eldarion Cloud
- Moved application to Heroku
  - Web
  - HTTP Cache via Fastly
  - CTS API
  - Database
  - ElasticSearch Cluster
- Reindexing shortened, but still multiple hours (~3.5)
- Deploying involved updating CTS API (to corpus releases, beginning with [v0.2.0_20201113_001](https://github.com/scaife-viewer/scaife-cts-api/releases/tag/v0.2.0_20201113_001)) 

### 2021
- Added ATLAS (first steps towards Beyond Translation / Perseus 5.5)
- Local scripts to create an ATLAS database before deployment; download in Heroku dyno when the application booted

### 2022
- Refactor services in preparation for move to Tufts-managed infrastructure cluster
  - Web
  - Database
  - ElasticSearch
  - Google Cloud Run for reindexing
- Content now "baked in" before deploy
  - CTS data
  - ATLAS data
- Re-indexing uses lemmas from [ogl-pdl-annotations](https://github.com/scaife-viewer/ogl-pdl-annotations)  (down to 45 minutes)
- Dropped CTS API because [Nautilus](https://capitains-nautilus.readthedocs.io/en/latest/) due to incompatibility with v3 of [MyCapytain](https://github.com/Capitains/MyCapytain)
- Dropping the CTS API allowed us to drop the HTTP Cache service, simplifying infrastructure
- Created deployment scripts to enable manual content updates
  - Update [content-manifest](https://github.com/scaife-viewer/scaife-viewer/commits/feature/content-update-pipeline?before=bd3c5fc4c74b7e73dea9f21f2a2901eed7809c46+35&branch=feature%2Fcontent-update-pipeline&path%5B%5D=data&path%5B%5D=content-manifests&path%5B%5D=production.yaml&qualified_name=refs%2Fheads%2Ffeature%2Fcontent-update-pipeline)
  - Build [artifacts](https://github.com/scaife-viewer/scaife-viewer/blob/feature/content-update-pipeline/deploy/artifacts/copy-artifacts.dockerfile)
  - Build [base image](https://github.com/scaife-viewer/scaife-viewer/blob/feature/content-update-pipeline/deploy/webapp/webapp-base.dockerfile)
  - Build [deployment image](https://github.com/scaife-viewer/scaife-viewer/blob/feature/content-update-pipeline/deploy/webapp/webapp-deploy.dockerfile) (baked in content)
  - Build [search indexer image](https://github.com/scaife-viewer/scaife-viewer/blob/bd3c5fc4c74b7e73dea9f21f2a2901eed7809c46/deploy/search-index/search-index.dockerfile) (content + lemmas)
  - Reindex content on Google Cloud Run
  - Deploy to Heroku

### Future
- WIP: Convert manual deployment scripts over to GitHub actions
  - Will allow someone other than @jacobwegner to do deployments
  - Helps to prepare for move to Tufts; jobs can be run on GitHub runners
- Scheduled updates
- Incremental updates
- Webhook from corpus repos to trigger an update