## Challenges
### A Bug!
Issue #5 presents an issue we've found with our initial use of Operational Transformation. Working ideas for solving this problem include:

* Adapting OT to mitigate the undesirable behaviour
  * Use Operation Composition to merge multiple discrete operations into one
  * Change how the client sends the changes to the server
* Using CRDTs instead

### Operation Parentage
According to [1, Operation Parentage], Operation Parentage solves the core problem of divergence between server and client. It seems to me that a CRDT would achieve this by defining an operation (e.g. insertion or deletion) in relation to the ID of some other character. However, I'm not entirely sure.

## Architecture
### Responsibilities of Server and Client
For simplicity, we've decided to have all OT performed on our server; after resolving conflicts, the server would then provide the client with the newest copy of the document. However, it is also possible to implement OT on the client-side, which would allow the server to send a set of operations for the client to transform and then apply to the document [1, *Transformation*]. The latter approach would likely reduce the amount of data transmitted over the network by a factor proportional to the size of the document, but it would require more complexity on the client-side.

### Resources
[1] [Understanding and Applying Operational Transformation](http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation)