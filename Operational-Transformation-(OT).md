## Challenges
### A Bug!
Issue [#5](https://github.com/Dabblr/Concurrent-Document-Editor/issues/5) presents an issue we've found with our initial use of Operational Transformation. Working ideas for solving this problem include:

* Adapting OT to mitigate the undesirable behaviour
  * Use Operation Composition to merge multiple discrete operations into one
  * Change how the client sends the changes to the server
* Using CRDTs instead

## Operations
Let's look at how we are modelling our operations, which are discrete editions made to a sequence of characters (i.e. a document). We've started with a simple set of operations consisting only of `insert` and `delete` whose use is perhaps best illustrated with an example:

Suppose a client has edited a document from:
```
"hello world"
^    ^    ^
0    5    10
```
to:
```
"Hello World"
^    ^    ^
0    5    10
```
The sequence of changes that are then provided to the server could be:
```
[ { delete "h" @ 0}, {insert "H" @ 0}, {delete "w" @ 6}, {insert "W" @ 6} ]
```
However, it really depends on how the user did it themselves, and that's the *key point*: for the sake of simplicity, in the early stages of the project, we plan on sending **all edits** made by the user **in chronological order**.

### Optimizations
As discussed above, redundant operations would be sent to the server too: for example, a user might make a typo only to delete it right away. This would still generate an insertion followed by a corresponding deletion, which we'd send to the server. Ideally, of course, we'd detect and remove these redundancies.

In addition to removing unnecessary operations, we could **combine** operations. This is obvious in certain simple cases, like when two insertions occur back-to-back: we can merge the two insertions into a single insertion that inserts all the characters starting at the first insertions position. Analogously, we could combine multiple subsequent deletions.


Various articles [1] [2] explore more sophisticated, compounded operations such as `retain(n)` and `subsequence(n)`. However, these operations



### Operation Parentage
According to [1, Operation Parentage], Operation Parentage solves the core problem of divergence between server and client. It seems to me that a CRDT would achieve this by defining an operation (e.g. insertion or deletion) in relation to the ID of some other character. However, I'm not entirely sure.

## Architecture
### Responsibilities of Server and Client
For simplicity, we've decided to have all OT performed on our server; after resolving conflicts, the server would then provide the client with the newest copy of the document. However, it is also possible to implement OT on the client-side, which would allow the server to send a set of operations for the client to transform and then apply to the document [1, *Transformation*]. The latter approach would likely reduce the amount of data transmitted over the network by a factor proportional to the size of the document, but it would require more complexity on the client-side.

### Resources
[1] [Understanding and Applying Operational Transformation](http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation)
[2] [Operational Transformation Operations](http://fitzgeraldnick.com/2011/04/05/operational-transformation-operations.html)