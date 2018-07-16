### port up\down
`docker exec -ti mininet ovs-ofctl -O OpenFlow13 mod-port <SW> <PORT> up\down`
### port status
`docker exec -ti mininet ovs-ofctl -O OpenFlow13 dump-ports-desc <SW>`

### port number to port name
`ovs-vsctl -- --columns=name,ofport list Interface`

### ports on sw + dpid
`ovs-ofctl -OOpenFlow13 show <SW>`