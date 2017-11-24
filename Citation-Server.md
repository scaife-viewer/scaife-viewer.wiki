* receives notifications of resources (reviews, commentaries, etc) that cite resources (ancient texts) that have a CTS URN
* provides an API to query these citations
* can likely be based on existing annotation standards
  * https://www.w3.org/TR/annotation-model/
  * https://www.w3.org/TR/annotation-protocol/
  * https://www.w3.org/TR/annotation-vocab/

I think core functionality will be very simple to build (good weekend hack project) but the complexity will come in adding security, management, etc.

More application specific stuff could be:
* offer reference parsing (using libraries like Matteo's) as part of the service
* understand things like CTS passage ranges
* be able to map alternative referencing schemes to each other
