In the first version, Files API is considered to be local. That is to say, they can only be accessed from client device accessing host (NAS), either by direct connection in the same LAN, or by tunneling through cloud server.

In the latter case, the cloud server has no understanding about the api semantics, neither can it peek into the request or response. It just act as a forwarder.