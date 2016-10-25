RBIG (Ring Based Integrity Guarantee) is an access control scheme, that adds the properties of [Protection Rings](https://en.wikipedia.org/wiki/Protection_ring) to an access control framework.

* A subject on a given ring may access resources of a higher ring.
* A subject on a given ring may access resources of the same ring.
* A subject on a given ring may not access resources of a lower ring.

There are two possible variants of RBIG:

* Strict RBIG - both subject and resource have exactly one protection ring assigned.
* Flexible RBIG - the subject has exactly one protection ring assigned, while the resource has finer-grained ACLs to assign different rights to different protection rings (for example: `ring-2` can read and `ring-1` can write).
