Over the past couple weeks I have been dealing with a reckoning regarding the way I tend to build software. There exists a gap between my vision and ambition on one side, and technical capabilities as well as concepts and language on the other side. It is in this writing that I want to clarify some of my intentions and figure out if there is a way through.

## Ambitions
To paint a clearer picture as to what I mean lets lay out some of my ambitions first. As a lazy developer my goal is to do the least amount of work to get something working. Ideally I'd only have to implement a given feature in a single location and have everything else emerge as a consequence of this work.

"Everything else":
- Default (admin) user interfaces
- Logging/observability
- Persistence
- Documentation
- Security
- Consistency

As I learned throughout the years it is notoriously difficult to roll everything up into one. Abstractions tend to constrain what you can and cannot do - and it is rather difficult to find one which provides great freedom while also providing all of this virtually for free.

## Aspects
There are various concerns which I will try to lay out here.

### Architecture
There are many sorts of high-level architectures to consider these days, each with their own benefits and trade-offs. 

### Distributed runtime & scalability
As an application is expanded and starts requiring more resources it might be beneficial to scale an application out. While it is always an option to buy a bigger machine, elegant elastic scalability is a quality of an application which is rather convenient when dealing with varying loads and will minimize runtime costs. Initially this also allows easier zero-downtime deployments merely by running two instances side-by-side then shutting one down.

### Transactions and consistency
Transactions and consistency are a rather complex topic. Transaction management is easy if/when deferred to the underlying storage mechanism. The more distributed a system is the more difficult transaction management becomes. It is for this reason that (distributed) transactions are discouraged in distributed systems. There are consistency boundaries but those do not span whole systems.

The underlying reasons distributed transactions are discouraged:
- Assumes availability of the whole system
- Has different failure & deadlock modes depending on the commit protocol
- Difficulty coordinating among freestanding services

