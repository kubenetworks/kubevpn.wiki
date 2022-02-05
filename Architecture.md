Welcome to the kubevpn wiki!

## Architecture
### Connect mode
create a tunnel with port-forward, add route to virtual interface, like tun0, forward taffic thougth tunnel to remote traffic manager.  

### Reverse mode
base on connect mode, inject a container to controller, use iptables to block all inbound traffic and forward to local thougth tunnel.