A DHT node can be run "standalone" or using the helper class dht::DhtRunner (recommended).

### Running a node with `dht::DhtRunner`
The class `dht::DhtRunner` provides a thread-safe access to the running DHT instance and also manages network sockets.

`DhtRunner` actually runs an instance of `dht::SecureDHT` so that all "crypto" methods are available.

```c++
dht::DhtRunner node;

// Launch a dht node on a new thread, using a
// generated RSA key pair, and listen on port 4222.
node.run(4222, dht::crypto::generateIdentity(), true);

//...

// stop the node
node.join();

// node.run() can be called again
```

The `run` method is defined as:
```c++
void run(in_port_t port, const crypto::Identity identity, bool threaded = false, StatusCallback status_cb = nullptr);
```
* `port` is the UDP port to bind.
* `identity` is the RSA keypair to use for the crypto layer. An new keypair can be generated with `dht::crypto::generateIdentity()`.
* `threaded` defines if a new thread will be launched to run the DHT. If `true`, no further action is required to have a working DHT. If false (default), `DhtRunner::loop()` has to be called regularly.
* `status_cb` is a status callback informing about the connection state of the DHT (connecting, connected..) for both IPv4 and IPv6.
Calling `run` while the instance is already running will have to effect.

### Joining an existing network

A node can join an existing OpenDHT network through any connected node. The recommended method to join a network is to use one of:
```c++
void bootstrap(const char* host, const char* service);
void bootstrap(const std::vector<std::pair<sockaddr_storage, socklen_t>>& nodes);
void bootstrap(const std::vector<Dht::NodeExport>& nodes);
```
The first two will ping specified IPs. First version will resolve a string representation to an actual IP, the second method takes raw `sockaddr` structures.

The third method is the recommended if you join a previously-left network. It will add nodes to routing table and only contact them if necessary. It takes a list of `Dht::NodeExport`, previously obtained with `exportNodes()`. `Dht::NodeExport` is a public structure defined as:
```c++
struct NodeExport {
    InfoHash id;
    sockaddr_storage ss;
    socklen_t sslen;
};
```
