The only way to update storm topology is to kill it and send a new one. From official documentation: Storm won't kill the topology immediately. Instead, it deactivates all the spouts so that they don't emit any more tuples, and then Storm waits Config.TOPOLOGY_MESSAGE_TIMEOUT_SECS(topology.message.timeout.secs) seconds before destroying all the workers. This gives the topology enough time to complete any tuples it was processing when it got killed.

List of topologies: cache, flow, islstats, opentsdb, splitter, stats, wfm

***

Pre-conditions for all topologies:
1. Healthy controller
1. Added topology and check it
1. Added flow and check it

### Cache topology test scenario:
1. Dump cache state
1. Kill cache topology
1. Wait 30 sec timeout
1. Health check - FAILED
1. Create new flow from NB - FAILED
1. Get all flows - FAILED
1. Load topology 
1. Dump cache state and verify
1. Verify create\delete\update flow