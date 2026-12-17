As a rule of thumb distributed transactions are discouraged in distributed systems. A more preferrable method to deal with changes is an eventually consistent pub-sub based system able to converge towards a consistent state at its own pace. This allows partial failures of the system without taking the remainder down as well. Upon recovery the failed subsystem can then catch up at its own pace.

There is some sensibility in this approach. It makes no assumptions about specific technology choices, persistence mechanism and so on. It's merely the reality capturing that systems are composed of many moving parts, and that moving parts sometimes fail. These distributed systems are complex for a reason. Imagine a microservice architecture with many teams working on many different projects. Eventual consistency and a pub-sub architecture is perhaps one of the most sensible options. This also gives each team the independent leverage to properly interop with other projects. Relationships between projects are modelled largely as custommer and suppliers, and while there might be expectations, the reality is that things can and will fail. Eventually.

Personal experience however is opposite to this reality. Having worked nearly exclusively in small organizations there is a structural lack of manpower to maintain systems, let alone infrastructure to properly couple a plethora of microservices. It is in this context that a small number of services are preferred due to reduced maintenance overhead.

To properly position the contents of this post about distributed transactions one should therefore imagine a single monolithic service, perhaps one existing within a wider, eventually-consistent, service mesh. Perhaps merely one part of the distributed system which stays internally consistent, though it itself is distributed as well.


---


