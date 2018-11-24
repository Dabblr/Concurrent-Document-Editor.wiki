## Background
Our whole project is based around maintaining consistency optimistically for the sake of offer a highly available service: one in which users can constantly modify a shared document, despite the inherent race condition. From a business perspective, locking (and user intervention) are unacceptable. And so, we tolerate (and mitigate) **divergence** between different copies (revisions) of the document: enter Operational Transformation.

Conceptually, a client and the server will have different document "states"; in a nutshell, mitigating divergence is about getting both client and server to the same state. Notice that we do this incessantly, while users edit the document, since one of the most common goals of shared document editing for consumers is live updates. This contrasts with version control systems like Git, which prioritize correct conflict resolution, as is appropriate for its use cases. Shared document editors resolve conflict more liberally ("optimistically"), relieving users from the responsibility of resolving trivial "merge conflicts" yet still allowing them to tweak them as necessary.

## Synchronizing Document State Spaces
Here's a useful snippet from [Understand and Applying Operational Transformation](http://www.codecommit.com/blog/java/understanding-and-applying-operational-transformation) on the topic of synchronizing "state spaces" between a client and the server:
> After applying a’, the server **broadcasts the operation to all clients**, including the one which originated the operation. This is a very important design feature: whenever the server applies a transformed operation, it sends that operation off to all of its clients without delay. As long as we can guarantee strong ordering in the communication channels between the client and the server (and often we can), the clients will be able to count on the fact that they will receive operations from the server in exactly the order in which the server applied them. Thus, [the clients] will be able to maintain a **locally-inferred copy of the server’s history**.

The client sends a single operation at a time, buffering all other ops until the server's acknowledgement (ACK), which implicitly means that the server has applied the operation to its own document state. Intuitively, the server may either say:
* "Ok cool, you have all the info that I have... you can send me your next operation."
* "Ok cool, I transformed and applied your operation, but now you gotta transform and apply one of mine".

This is implicit in the server's ACK, which includes one of two functionally distinct types of operations:
* The client's operation `a`, transformed.
  * I.e. client is up-to-date with all operations that occurred on the server before `a`
* One of the server's operations `c`, transformed: the client still behind!
  * (Of course, the server is potentially also "behind" in that it might not yet know about additional changes that have taken place on the client, but the server is the source of truth and so the client plays by its rules)

If the ACK contains the former, then the client knows that it is in sync with the server: it can send another update; if the ACK contains the latter, then the client knows that it must apply it to take another step towards synchronizing its document state space with that of the server.

From these two scenarios, there are two behaviours we must support in the client:
* Prepare the next operation in the queue to be sent to the server
  * Specifically, as mentioned earlier, the client must transform any change that it sends to the server so that it is rooted at a state that the server has.
* Apply the operation provided by the server, transforming it so that it can be applied at the client's current (document space) state
  * This is accomplished by maintaining the **bridge** discussed in [1]

### Client
```golang
func RunClient() {
  doc := getDocFromServer()

  // at this moment, we are a document state that the server also has, so
  // we could send it the next operation resulting from our user's activity
  // (we're maybe in sync, barring new updates being written to the server)
  ackd := true

  // These are the ops we wanna send to the server
  bufferedOps := []OpQueue
  go regularlyUpdate(bufferedOps)

  for {
    if ackd && len(bufferedOps) > 0 {
      serverResp := sendNewOp(bufferedOps.Poll())

      if serverResp.isSyncAck {
        // Cool! We're in sync!
        // We can continue to send the next one of our local ops

      } else {
        newOp, stateSpaceBridge := transform(allLocalOpsSinceAck, serverResp.Op)
        newState := applyOp(newOp)

      }
    }
  }
}
```


### Responsibilities of Server and Client
For simplicity, we've decided to have all OT performed on our server; after resolving conflicts, the server would then provide the client with the newest copy of the document. However, it is also possible to implement OT on the client-side, which would allow the server to send a set of operations for the client to transform and then apply to the document [1, *Transformation*]. The latter approach would likely reduce the amount of data transmitted over the network by a factor proportional to the size of the document, but it would require more complexity on the client-side.