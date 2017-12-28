We leverage acceptance tests and functional acceptance tests.

Here is a simple summary of the acceptance tests in Kilda

| Area | Simulated | Virtual | Staging | Production |
|------|-----------|---------|---------|------------|
| Network Discovery | ✔︎ | ✔︎ | ❏ | ❏ |
| Flow CRUD | ✔︎ | ✔︎ | ❏ | ? |
| Health Checks - Network | ✔︎ | ✔︎ | ❏ | ❏ |
| Health Checks - Flows | ✔︎ | ✔︎ | ❏ | ❏ |
| Flow Auto Healing | ✔︎ | ✔︎ | ❏ | ~ |
| Performance - Storm | *X* | *X* | ? | ❏ |
| Cache - Discovery | *X*/✔︎ | ✔︎ | ❏ | ❏ |

The tests in Production should be non-destructive tests - ie mostly based on gets/reads/analysis, not on creating/updating/deleting.


_Virtual_ setup exercises most of the areas through acceptance scenarios defined [here](https://github.com/telstra/open-kilda/tree/master/services/src/atdd/src/test/resources/features/mvp.1) and implemented [here](https://github.com/telstra/open-kilda/tree/master/services/src/atdd/src/test/java/org/openkilda/atdd). A table below summarizes correspondence between areas and tests which exercise them.

| Area                    | Tests     |
|-------------------------|-----------|
| Network Discovery       | [FlowPath](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowPath.feature), [TopologyDiscoveryBasic](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/TopologyDiscoveryBasic.feature) |
| Flow CRUD               | [FlowCrudBasic](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowCrudBasicRun.feature) |
| Health Checks - Network | [TopologyEventsBasic](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/TopologyEventsBasic.feature), [FlowFFR](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowFFR.feature) | 
| Health Checks - Flows   | [FlowFFR](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowFFR.feature) |
| Flow Auto Healing       | [FlowFFR](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowFFR.feature) |
| Performance - Storm     | ---  |
| Cache - Discovery       | [FlowPath](https://github.com/telstra/open-kilda/blob/master/services/src/atdd/src/test/resources/features/mvp.1/FlowPath.feature) |