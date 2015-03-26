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
* A _listen_ operation, similar to _get_, that informs the requesting node of changes of values at a provided key for a few minutes. This avoid the need to pool for changes every seconds when looking for changes.
* A value ID to distinguish different values stored under the same key (which was not needed when values where just IP addresses).
* A value type, attached to every value, that allows different policies to be applied to different values. For instance, a value type may specify that values are expired after 5 minutes, or that they can only be accepted or edited according to some arbitrary rules. Note that all nodes need to know about a given value type for the policy to be applied consistently, so the set of supported types is somehow part of the protocol. Nodes treat unknown value types with the default policy.

An optional public-key cryptography ("identity") layer was also added on top of the DHT and use the value type system introduced above. When used, this layer allows to put signed data on the DHT. Signed values can then only be edited by their owner.
Signed values retrieved from the DHT are automatically checked and will only be presented to the user if the signature verification succeeds. 

The identity layer also publishes a (usually self-signed) certificate on the DHT that can be used to encrypt data for other nodes. Encrypted values are always signed, and the signature is part of the encrypted data, which means that only the recipient can know who signed a value. For this reason, like standard non-signed values, encrypted values can't be edited.

## The OpenDHT API

OpenDHT uses the `dht` C++ namespace and is composed by a few major classes :
* **Infohash** represents a key or a node ID, which are 20 bytes/160 bits bitstrings. Infohash instances can be compared with the comparison operator ==. The user can compute hashes from strings or binary data using static methods `Infohash::get()`.
* **Value** represents a value potentially stored on the DHT. `dht::Value` is the result type of get operations and the argument type of put operations. A `dht::Value` can be easily built from any binary object, for instance using the constructor `dht::Value::Value(const std::vector<uint8_t>&)` or C-style with `dht::Value::Value(const uint8_t* ptr, size_t len)`.
* **Dht** is the class implementing the actual distributed hash table and providing basic operations. It requires an already-open UDP socket to send packets, and the `Dht::periodic` method must be called regularly and when a packet is received.
* **SecureDht** is a superclass of `dht::Dht` that exposes its APIs and will automatically check signed values (for _get_ and _listen_ operations), decrypt encrypted values (that are encrypted for us), and provide additional methods to publish signed or encrypted values.
* **DhtRunner** provides a thread-safe interface to SecureDht and manages UDP sockets. DhtRunner is what most applications will want to use: the instance can be safely shared to be used independently by various components or threads, and networking stuff will be managed for the program. DhtRunner can launch a dedicated thread or be integrated in the program main loop.

Also note that get/listen operations take a callback argument of type **GetCallback**, defined as:

`std::function<bool(const std::vector<std::shared_ptr<Value>>& values)>`

Many operations also use an "operation completed" callback **DoneCallback**, defined as:

`std::function<void(bool success)>`

### dht::Dht
This class provides the core API. Important methods are:
* **Constructor**
 
```c++
Dht::Dht(int s, int s6, const InfoHash& id)
```
 
The constructor takes open IPv4, IPv6 UDP sockets used to send packets, and the node ID. At least one open socket must be provided for the Dht instance to be considered running. If a valid socket is not provided the value `-1` should be passed instead.

* **Get**
 
```c++
void Dht::get(const InfoHash& key, GetCallback cb, DoneCallback donecb={}, Value::Filter={});
```

Get will initiate a search on the network. The get operation takes two mandatory arguments: the key/infohash of the values to retrieve, and a callback function to receive the result. The callback will be called multiple times with various values when they are found on the network or until the callback returns false. An optional "done callback" allows the application to be informed of operation completion (success or failure). An optional filter allows to pre-filter values according to user-defined rules. Callbacks and filters are `std::function`s.

Example using Dht::get:
```c++
//node is a running instance of dht::Dht
node.get(
    dht::InfoHash::get("some_key"),
    [](const std::vector<std::shared_ptr<dht::Value>>& values) {
        for (const auto& v : values)
            std::cout << "Got value: " << *v << std::endl;
        return true; // keep looking for values
    },
    [](bool success) {
        std::cout << "Get finished with " << (success ? "success" : "failure") << std::endl;
    }
);
```

* **Put**

```c++
void Dht::put(const InfoHash& key, const std::shared_ptr<Value>& value, DoneCallback cb=nullptr);
```

Put will publish a value on the network. The put operation takes two mandatory arguments: the key/infohash and the value to store. An optional "done callback" allows the application to be informed when the put operation is complete (the value have been successfully announced, or an error happened).
Example using Dht::put:
```c++
const char* my_data = "42 cats";

//node is a running instance of dht::Dht
node.put(
    dht::InfoHash::get("some_key"),
    dht::Value((const uint8_t*)my_data, std::strlen(my_data))
);
```

* **Listen**

```c++
size_t Dht::listen(const InfoHash& key, GetCallback cb, Value::Filter = ...);
```

Listen behaves similarly to get, however even after the search is complete the callback will be called every-time values are changed on the network for the key, until the callback returns false or the operation is canceled with `bool cancelListen(const InfoHash& key, size_t token)` where token is the return value from listen. Calling cancelListen has the same effect as returning false from the callback.

Example using Dht::listen:
```c++
auto key = dht::InfoHash::get("some_key");
auto token = node.listen(key,
    [](const std::vector<std::shared_ptr<dht::Value>>& values) {
        for (const auto& v : values)
            std::cout << "Found value: " << *v << std::endl;
        return true; // keep listening
    }
);

// later
node.cancelListen(key, token);
```

### dht::SecureDht
This class extends dht::Dht, and provides the same API methods (get, put, listen). It adds a public-key cryptography layer on top of the DHT.

Values provided to the user by `::get` and `::listen` through GetCallback are checked beforehand: if the value is signed, its signature is checked, and the value is dropped if the signature verification fails. Similarly, encrypted values are provided decrypted to user callback functions if the instance can decrypt them. Values that can't be decrypted are dropped and not presented to the user.

The user can know if a value was encrypted by checking the `recipient` field of the value (which should be our public key ID).

Normal (not encrypted nor signed) values are treated as they would normally be by the plain Dht class.

Additionally to this behavior difference with Dht, SecureDht adds a few methods:
* **PutSigned**
```c++
void putSigned(const InfoHash& hash, const std::shared_ptr<Value>& val, DoneCallback callback);
```

* **PutEncrypted**
```c++
void putEncrypted(const InfoHash& hash, const InfoHash& to, std::shared_ptr<Value> val, DoneCallback callback);
```

### dht::DhtRunner
(to be done)
