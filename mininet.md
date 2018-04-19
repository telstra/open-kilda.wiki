### port up\down
`docker exec -ti mininet ovs-ofctl -O OpenFlow13 mod-port <SW> <PORT> up\down`
### port status
`docker exec -ti mininet ovs-ofctl -O OpenFlow13 dump-ports-desc <SW>`