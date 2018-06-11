We leverage acceptance tests and functional acceptance tests.

## SUMMARY

Here is a simple summary of the acceptance tests in Kilda

| Area | Simulated | Virtual | Staging | Production |
|------|-----------|---------|---------|------------|
| Network Discovery | ✔︎ | ✔︎ | ✔︎ | ❏ |
| Flow CRUD | ✔︎ | ✔︎ | ✔︎ | ? |
| Link props CRUD | *X* | *X* | ✔︎ | *X* |
| Health Checks - Network | ✔︎ | ✔︎ | ❏ | ❏ |
| Health Checks - Flows | ✔︎ | ✔︎ | ❏ | ❏ |
| Flow Auto Healing | ✔︎ | ✔︎ | ❏ | ~ |
| Performance - Storm | *X* | *X* | ? | ❏ |
| Cache - Discovery | *X* | ✔︎ | ❏ | ❏ |

The tests in Production should be non-destructive tests - ie mostly based on gets/reads/analysis, not on creating/updating/deleting.

## IMPLEMENTATION

_Virtual_ setup exercises most of the areas through acceptance scenarios defined [here](https://github.com/telstra/open-kilda/tree/master/services/src/atdd/src/test/resources/features/mvp.1) and implemented [here](https://github.com/telstra/open-kilda/tree/master/services/src/atdd/src/test/java/org/openkilda/atdd). A table below summarizes correspondence between areas and tests which exercise them.

| Area                    | Tests virtual     | Tests Staging
|-------------------------|-----------|-----------
| Network Discovery       | [FlowPath](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowPath.feature), [TopologyDiscoveryBasic](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/TopologyDiscoveryBasic.feature) | [DiscoveryMechanism](https://github.com/telstra/open-kilda/blob/develop/services/src/atdd-staging/src/main/resources/features/discovery_mechanism.feature)
| Flow CRUD               | [FlowCrudBasic](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowCrudBasicRun.feature) | [FlowCrud](https://github.com/telstra/open-kilda/blob/develop/services/src/atdd-staging/src/main/resources/features/flow_crud.feature)
| Link props CRUD               | N/A | TBD
| Health Checks - Network | [TopologyEventsBasic](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/TopologyEventsBasic.feature), [FlowFFR](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowFFR.feature) | 
| Health Checks - Flows   | [FlowFFR](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowFFR.feature) |
| Flow Auto Healing       | [FlowFFR](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowFFR.feature) |
| Performance - Storm     | ---  |
| Cache - Discovery       | [FlowPath](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowPath.feature) |

## KEY USE CASES

1. Flow Create
	1.	Same switch .. happy path √ 
	2.	Between 2 switches .. happy path √ 
	3.	With a transit switch .. happy path √ 
	4.	To an ISL port .. ◊ GAP 
	5.	Between same switch+port+vlan ..  ◊ GAP 
2. Flow Modify
	1.	Add bandwidth .. need to confirm 
	2.	Reduce bandwidth .. need to confirm 
	3.	Delete flow .. happy path √ 
	4.	Change existing ingress VLAN .. need to confirm 
	5.	Change existing egress VLAN .. need to confirm 
	6.	Remove existing ingress VLAN .. need to confirm 
	7.	Remove existing egress VLAN .. need to confirm 
	8.	Add ingress VLAN .. need to confirm 
	9.	Add egress VLAN .. need to confirm 
3. VLANs .. need to matrix against different type of flows (same switch, no transit, transit)
	1.	No VLAN either side .. happy path √ 
	2.	VLAN on one side only .. happy path √ 
	3.	Same VLAN both sides .. need to confirm 
	4.	Different VLAN both sides .. happy path √ 
	5.	Re-Write VLAN .. need to confirm 
4. Switch Lifecycle Events
	1.	Add new transit switch with “shorter” path .. need to confirm 
	2.	Add new transit switch with “longer” path .. need to confirm 
	3.	Remove transit switch with alternate path for existing flows .. need to confirm 
	4.	Remove transit switch without alternate path for existing flows .. need to confirm 
	5.	Reboot transit switch with alternate path ..  ◊ GAP 
	6.	Reboot transit switch without alternate path ..  ◊ GAP 
	7.	Remove ingress/egress switch .. need to confirm 
	8.	Reboot ingress/egress switch ..  ◊ GAP 
5. ISL Lifecycle Events
	1.	Add new ISL no in path of flow .. need to confirm 
	2.	Add new ISL in flow path but higher cost .. need to confirm 
	3.	Add new ISL in flow path and lower cost .. need to confirm 
	4.	Add flow that would oversubscribe ISL .. need to confirm 
	5.	Remove ISL leaving no valid path .. need to confirm 
	6.	Remove ISL with valid path .. need to confirm 
	7.	Removed ISL “comes back” but not in path (seems the same as #1)
	8.	Removed ISL “comes back” and is preferred path (similar to #3)
	9.	Increase cost of ISL ..  ◊ GAP 
	10.	Decrease cost of ISL ..  ◊ GAP 


