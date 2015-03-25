## Introduction
### DHTs
OpenDHT implements a [Distributed Hash Table (DHT)](https://en.wikipedia.org/wiki/Distributed_hash_table) of the [Kademlia](https://en.wikipedia.org/wiki/Kademlia) kind.
A DHT can be viewed as a distributed dictionary: it provides access to a common shared key->value data-store, distributed over participating nodes.

From a user perspective, a DHT essentially provides a map interface, with two main operations: `put(key, value)` and `get(key)`. Get will retrieve values stored at a certain key while put (often called _announce_) will store a value on the network. Note that many values can be stored under the same key.

The Kademlia DHT algorithm allows to contact only `O(log(n))` nodes for a get or put operation, n being the number of nodes in the network. This property makes DHTs very scalable as demonstrated, for instance, by the mainline BitTorrent DHT running with tens of millions of nodes. Kademlia DHTs define the distance between keys or between keys and node IDs as XOR and use an iterative search algorithm.

### OpenDHT implementation

OpenDHT is a C++11 rewrite of a robust and popular [BitTorrent DHT implementation in C](https://github.com/jech/dht) by Juliusz Chroboczek, used for instance by the Transmission BitTorrent client. However it doesn't aim for BitTorrent compatibility, because of the limited features of the public API (notably the constrain to be only able to store IP addresses).

The API was modified from the mainline BitTorrent DHT to add the following features:
* Ability to store arbitrary values of sizes up to 64kB.
* A _listen_ operation, similar to _get_, that informs the requesting node of changes of values at a provided key for a few minutes. This avoid the need to pool for changes every seconds when looking on the network for changes.
* A value ID to distinguish different values stored under the same key (which was not needed when values where just IP addresses).
* A value type that allows different policies to be applied to different values. For instance, a value type may specify that values are expired after 5 minutes, or that they can only be accepted or edited according to some arbitrary rules. Note that all nodes need to know about a given value type for the policy to be applied consistently, so the set of supported types is somehow part of the protocol. Nodes treat unknown value types with the default policy.

An optional public-key cryptography ("identity") layer was also added on top of the DHT and use the value type system introduced above. When used, this layer allows to put signed data on the DHT. Signed values can then only be edited by their owner.
Signed values retrieved from the DHT are automatically checked and will only be presented to the user if the signature verification succeeds. 

The identity layer also publishes a (usually self-signed) certificate on the DHT that can be used to encrypt data for other nodes. Encrypted values are always signed, and the signature is part of the encrypted data, which means that only the recipient can know who signed a value. For this reason, like standard non-signed values, encrypted values can't be edited.

## The OpenDHT API

OpenDHT uses the `::dht` C++ namespace and is composed by a few major classes :
* `dht::Dht` is the class implementing the actual distributed hash table and providing basic operations. It requires an already-open UDP socket to send packets, and the `Dht::periodic` method must be called regularly.
* `dht::SecureDht` is a superclass of `dht::Dht` that exposes its APIs and will automatically check signed values (for _get_ and _listen_ operations), decrypt encrypted values (that are encrypted for us), and provide an interface to publish signed or encrypted values.
* `dht::DhtRunner` provides a thread-safe interface to SecureDht and manages UDP sockets. DhtRunner is what most applications will want to use: the instance can be safely shared to be used independently by various components or threads. DhtRunner can launch a dedicated thread, or be integrated in the program main loop.

