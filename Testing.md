We leverage acceptance tests and functional acceptance tests.

Here is a simple summary of the acceptance tests in Kilda

| Area | Simulated | Virtual | Staging | Production |
|------|-----------|---------|---------|------------|
| Network Discovery | ❏✔︎ | ✔︎ | ❏ | ❏ |
| Flow CRUD | ❏ | ✔︎ | ❏ | ? |
| Health Checks - Network | ❏ | ✔︎ | ❏ | ❏ |
| Health Checks - Flows | ❏ | ✔︎ | ❏ | ❏ |
| Flow Auto Healing | ❏ | ✔︎ | ❏ | ~ |
| Performance - Storm | ❏ | *X* | ? | ❏ |
| Cache - Discovery | ❏ | ✔︎ | ❏ | ❏ |

The tests in Production should be non-destructive tests - ie mostly based on gets/reads/analysis, not on creating/updating/deleting.


_Virtual_ setup exercises most of the areas through acceptance scenarios defined [here](https://github.com/telstra/open-kilda/tree/master/services/src/atdd/src/test/resources/features/mvp.1) and implemented [here](https://github.com/telstra/open-kilda/tree/master/services/src/atdd/src/test/java/org/openkilda/atdd). A table below summarizes correspondence between areas and tests which exercise them.

| Area                    | Tests     |
|-------------------------|-----------|
| Network Discovery       | [FlowPath]() |
| Flow CRUD               | [FlowCrudBasicRun]() |
| Health Checks - Network | [TopologyEventsBasic](), [FlowFFR]() | 
| Health Checks - Flows   | [FlowFFR]() |
| Flow Auto Healing       | [FlowFFR]() |
| Performance - Storm     | ---  |
| Cache - Discovery       | [FlowPath]() |