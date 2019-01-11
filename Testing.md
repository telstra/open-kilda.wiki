Kilda consists of next testing layers:
- unit tests
- [ATDD](/telstra/open-kilda/tree/develop/services/src/atdd) tests (deprecated)
- [Functional tests](/telstra/open-kilda/tree/develop/services/src/functional-tests)
- [ATDD-staging](/telstra/open-kilda/tree/develop/services/src/atdd-staging)

Each module has a comprehensive README file, describing the purpose, how to run, etc.  
Currently we actively develop 'unit tests' and 'functional tests' modules. ATDD is being deprecated and replaced with functional tests. ATDD-staging contains high-level cucumber scenarios which we run as smoke set and rarely update.
***

## Coverage
It's really difficult to assess the coverage rate. We compiled a [list](https://docs.google.com/spreadsheets/d/1lKe2t-Dc27htKuYx6LiikdKSomRYNyUKyK4mk1lmaEA/edit?usp=sharing) of high-level test-cases, marked which ones are covered by automation and compiled a percentage 'rate' of how much is covered. But one should understand that provided numbers is a rough estimate.

## Defects
Defects are logged to the backlog and assigned to the 'Open Kilda Board' project. Each defect should also have label 'Bug' and one of the 'priority' labels. As usual, defect should have steps to reproduce, expected and actual result.  
If possible, it is preferable to provide a branch with functional-test that reproduces the issue.

## Test Cases
This section contains description of all test cases that are currently covered by automation.
 
- [CheckLogging](#checklogging)
- [OpenTsdb](#opentsdb)
- [IslCost](#islcost)
- [IslMovement](#islmovement)
- [FloodlightKafkaConnection](#floodlightkafkaconnection)
- [FlowCrud](#flowcrud)
- [Bandwidth](#bandwidth)
- [AutoReroute](#autoreroute)
- [FlowSync](#flowsync)
- [IntentionalReroute](#intentionalreroute)
- [FlowValidationNegative](#flowvalidationnegative)
- [ThrottlingReroute](#throttlingreroute)
- [FlowPing](#flowping)
- [SwitchRules](#switchrules)
- [Meters](#meters)
- [SwitchFailures](#switchfailures)
- [SwitchPortConfig](#switchportconfig)
- [PortAntiflap](#portantiflap)
- [LinkProperties](#linkproperties)
- [Link](#link)
#### CheckLogging
This specification ensures that all logging facilities are up and running after Kilda deployment

* Check Floodlight logging
  
  > When: Retrieve floodlight logs for last 5 minutes
  
  > Then: There should be discovery messages
  
* Check Northbound, Storm and Topology Engine logging
  
  > When: A non-existent flow is requested
  
  > And: Rules on a switch are validated
  
  > Then: Northbound, Storm and Topology Engine should log these actions within 1 minute
  
#### OpenTsdb
Verify that basic stats logging happens.

* Stats are being logged for metric:pen.switch.rx-bytes, tags:[switchid:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.switch.rx-bits, tags:[switchid:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.switch.rx-packets, tags:[switchid:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.switch.tx-bytes, tags:[switchid:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.switch.tx-bits, tags:[switchid:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.switch.tx-packets, tags:[switchid:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.isl.latency, tags:[src_switch:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
* Stats are being logged for metric:pen.isl.latency, tags:[dst_switch:SW0000000000000001]
  
  > Expect: At least 1 result in the past 2 minutes
  
#### IslCost

* ISL cost is NOT increased due to connection loss between switches (not port down)
  
  > Given: ISL going through a-switch
  
  > When: Remove a-switch rules to break link between switches
  
  > Then: Link status becomes 'FAILED'
  
  > And: ISL cost after connection loss is not increased
  
  > And: Add a-switch rules to restore connection
  
#### IslMovement
Verify scenarios around replugging ISLs between different switches/ports.

* ISL status changes to MOVED when replugging
  
  > Given: A connected a-switch link
  
  > And: A non-connected a-switch link
  
  > When: Replug one end of connected link to the not connected one
  
  > Then: Replugged ISL status changes to MOVED
  
  > And: New ISL becomes Discovered
  
  > When: Replug the link back where it was
  
  > Then: Original ISL becomes Discovered again
  
  > And: Replugged ISL status changes to MOVED
  
  > And: MOVED ISL can be deleted
  
* New ISL is not getting discovered when replugging into a self-loop (same port)
  
  > Given: A connected a-switch link
  
  > When: Replug one end of link into 'itself'
  
  > Then: Replugged ISL status changes to FAILED
  
  > And: The potential self-loop ISL is not present in list of isls
  
  > When: Replug the link back where it was
  
  > Then: Original ISL becomes Discovered again
  
* New ISL is not getting discovered when adding new self-loop ISL (different port)
  
  > Given: 2 a-switch links on a single switch
  
  > When: Plug an ISL between two ports on the same switch
  
  > Then: The potential self-loop ISL is not present in list of isls (wait for discovery interval)
  
  > And: Unplug the link how it was before
  
#### FloodlightKafkaConnection

* System survives temporary connection outage between Floodlight and Kafka
  
  > When: Controller loses connection to kafka
  
  > And: Remains in this state for 10 seconds
  
  > And: Controller restores connection to kafka
  
  > Then: Topology state is unchanged
  
  > And: System is able to successfully create a flow
  
  > And: Remove flow
  
* Floodlight emits heartbeat messages to notify about its availability [0]
  
  > Given: Create kafka consumer and seek to the end
  
  > Expect: At least 1 heartbeat in 10 seconds
  
  > Cleanup: ----
  
#### FlowCrud
Verify CRUD operations and health of most typical types of flows on different types of switches.

* Valid flow without transit switch and with random vlans has traffic and no rule discrepancies (00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:03)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid flow without transit switch and without vlans has traffic and no rule discrepancies (00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:03)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid flow without transit switch and vlan only on src has traffic and no rule discrepancies (00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:03)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid flow with transit switch and random vlans has traffic and no rule discrepancies (00:00:00:00:00:00:00:01 - 00:00:00:00:00:00:00:07)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid flow with transit switch and no vlans has traffic and no rule discrepancies (00:00:00:00:00:00:00:01 - 00:00:00:00:00:00:00:07)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid flow with transit switch and vlan only on dst has traffic and no rule discrepancies (00:00:00:00:00:00:00:01 - 00:00:00:00:00:00:00:07)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid single-switch flow with vlans has traffic and no rule discrepancies (00:00:00:00:00:00:00:08 - 00:00:00:00:00:00:00:08)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid single-switch flow without vlans has traffic and no rule discrepancies (00:00:00:00:00:00:00:08 - 00:00:00:00:00:00:00:08)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Valid single-switch flow with vlan only on dst has traffic and no rule discrepancies (00:00:00:00:00:00:00:08 - 00:00:00:00:00:00:00:08)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
* Able to create a second flow if same switch-port but vlans on src and dst are swapped
  
  > When: Create a flow
  
  > And: Try creating a second flow with same switch-port but vlans on src and dst are swapped
  
  > Then: Both flows are successfully created
  
  > And: cleanup: delete flows
  
* Able to create a second flow if same switch-port but vlans on src and dst are different
  
  > When: Create a flow
  
  > And: Try creating a second flow with same switch-port but vlans on src and dst are different
  
  > Then: Both flows are successfully created
  
  > And: cleanup: delete flows
  
* Able to create a second flow if vlan-port of new src = vlan-port of existing dst (but different switches)
  
  > When: Create a flow
  
  > And: Try creating a second flow with vlan-port of new src = vlan-port of existing dst (but different switches)
  
  > Then: Both flows are successfully created
  
  > And: cleanup: delete flows
  
* Able to create a second flow if vlan-port of new dst = vlan-port of existing src (but different switches)
  
  > When: Create a flow
  
  > And: Try creating a second flow with vlan-port of new dst = vlan-port of existing src (but different switches)
  
  > Then: Both flows are successfully created
  
  > And: cleanup: delete flows
  
* Able to create a second flow if vlan of new dst = vlan of existing src and port of new dst = port of existing dst
  
  > When: Create a flow
  
  > And: Try creating a second flow with vlan of new dst = vlan of existing src and port of new dst = port of existing dst
  
  > Then: Both flows are successfully created
  
  > And: cleanup: delete flows
  
* Able to create single switch single port flow with different vlan (00:00:00:00:00:00:00:01)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on the switch
  
  > And: No discrepancies when doing flow validation
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on the switch after delete
  
* Unable to create single-switch flow with the same ports and vlans on both sides
  
  > Given: Potential single-switch flow with the same ports and vlans on both sides
  
  > When: Try creating such flow
  
  > Then: Error is returned, stating a readable reason
  
* Unable to create flow with the same vlans on the same port on src switch
  
  > Given: A potential flow
  
  > And: Another potential flow with the same vlans on the same port on src switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with the same vlans on the same port on dst switch
  
  > Given: A potential flow
  
  > And: Another potential flow with the same vlans on the same port on dst switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with no vlan vs vlan on the same port on src switch
  
  > Given: A potential flow
  
  > And: Another potential flow with no vlan vs vlan on the same port on src switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with no vlan vs vlan on the same port on dst switch
  
  > Given: A potential flow
  
  > And: Another potential flow with no vlan vs vlan on the same port on dst switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with vlan vs no vlan on the same port on src switch
  
  > Given: A potential flow
  
  > And: Another potential flow with vlan vs no vlan on the same port on src switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with vlan vs no vlan on the same port on dst switch
  
  > Given: A potential flow
  
  > And: Another potential flow with vlan vs no vlan on the same port on dst switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with no vlan, both flows are on the same port on src switch
  
  > Given: A potential flow
  
  > And: Another potential flow with no vlan, both flows are on the same port on src switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with no vlan, both flows are on the same port on dst switch
  
  > Given: A potential flow
  
  > And: Another potential flow with no vlan, both flows are on the same port on dst switch
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to create flow with the same flow ID
  
  > Given: A potential flow
  
  > And: Another potential flow with the same flow ID
  
  > When: Create the first flow
  
  > And: Try creating the second flow which conflicts
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete the dominant flow
  
* Unable to update flow (the same vlans on the same port on src switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (the same vlans on the same port on dst switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (no vlan vs vlan on the same port on src switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (no vlan vs vlan on the same port on dst switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (vlan vs no vlan on the same port on src switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (vlan vs no vlan on the same port on dst switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (no vlan, both flows are on the same port on src switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* Unable to update flow (no vlan, both flows are on the same port on dst switch)
  
  > Given: Two potential flows
  
  > When: Create two flows
  
  > And: Try updating the second flow which should conflict with the first one
  
  > Then: Error is returned, stating a readable reason of conflict
  
  > And: Cleanup: delete flows
  
* A flow cannot be created with asymmetric forward and reverse paths
  
  > Given: Two active neighboring switches with two possible flow paths at least and different number of hops
  
  > And: Make all shorter forward paths not preferable. Shorter reverse paths are still preferable
  
  > When: Create a flow
  
  > Then: The flow is built through one of the long paths
  
  > And: The flow has symmetric forward and reverse paths even though there is a more preferable reverse path
  
  > And: Delete the flow and reset costs
  
#### Bandwidth
Verify that ISL's bandwidth behaves consistently and does not allow any oversubscribtions etc.

* Available bandwidth on ISLs changes respectively when creating/updating/deleting a flow
  
  > Given: Two active not neighboring switches
  
  > When: Create a flow with a valid bandwidth
  
  > Then: Available bandwidth on ISLs is changed in accordance with flow maximum bandwidth
  
  > When: Update the flow with a valid bandwidth
  
  > Then: The flow is successfully updated and has 'Up' status
  
  > And: Available bandwidth on ISLs is changed in accordance with new flow maximum bandwidth
  
  > When: Delete the flow
  
  > Then: Available bandwidth on ISLs is changed to the initial value before flow creation
  
* Longer path is chosen in case of not enough available bandwidth on a shorter path
  
  > Given: Two active switches and two possible flow paths at least
  
  > When: Create a flow to reduce available bandwidth on links of the expected preferable path
  
  > Then: The flow is really built through the expected preferable path
  
  > When: Create another flow. One path is shorter but available bandwidth is not enough, another path is longer
  
  > Then: The flow is built through longer path where available bandwidth is enough
  
  > And: Delete created flows
  
* Unable to exceed bandwidth limit on ISL when creating a flow
  
  > Given: Two active switches
  
  > When: Create a flow with a bandwidth that exceeds available bandwidth on ISL
  
  > Then: The flow is not created because flow path should not be found
  
* Unable to exceed bandwidth limit on ISL when updating a flow
  
  > Given: Two active switches
  
  > When: Create a flow with a valid bandwidth
  
  > And: Update the flow with a bandwidth that exceeds available bandwidth on ISL
  
  > Then: The flow is not updated because flow path should not be found
  
  > And: Delete the flow
  
* Able to exceed bandwidth limit on ISL when creating/updating a flow with ignore_bandwidth = true
  
  > Given: Two active switches
  
  > When: Create a flow with a bandwidth that exceeds available bandwidth on ISL (ignore_bandwidth = true)
  
  > Then: Available bandwidth on ISLs is not changed in accordance with flow maximum bandwidth
  
  > When: Update the flow with a bandwidth that exceeds available bandwidth on ISL (ignore_bandwidth = true)
  
  > Then: The flow is successfully updated and has 'Up' status
  
  > And: Available bandwidth on ISLs is not changed in accordance with new flow maximum bandwidth
  
  > And: Delete the flow
  
* Able to update bandwidth to maximum link speed without using alternate links
  
  > Given: Two active neighboring switches
  
  > When: Create a flow with a valid small bandwidth
  
  > Then: Only one link is involved in flow path
  
  > When: Update flow bandwidth to maximum link speed
  
  > Then: The flow is successfully updated and has 'Up' status
  
  > And: The same path is used by updated flow
  
  > And: Delete the flow
  
#### AutoReroute
Verify different cases when Kilda is supposed to automatically reroute certain flow(s).

* Flow is rerouted when one of the flow ISLs fails
  
  > Given: A flow with one alternative path at least
  
  > When: Fail a flow ISL (bring switch port down)
  
  > Then: The flow was rerouted after reroute timeout
  
  > And: Revive the ISL back (bring switch port up) and delete the flow
  
* Flow goes to 'Down' status when one of the flow ISLs fails and there is no ability to reroute
  
  > Given: A flow without alternative paths
  
  > When: One of the flow ISLs goes down
  
  > Then: The flow becomes 'Down'
  
  > When: ISL goes back up
  
  > Then: The flow becomes 'Up'
  
  > And: Restore topology to the original state, remove the flow
  
* Flow is rerouted when an intermediate switch is disconnected
  
  > Given: An intermediate-switch flow with one alternative path at least
  
  > When: An intermediate switch is disconnected
  
  > Then: All ISLs going through the intermediate switch are 'FAILED'
  
  > And: The flow was rerouted after reroute timeout
  
  > And: Connect the intermediate switch back and delete the flow
  
* Flow goes to 'Down' status when single switch is disconnected (single-switch flow)
  
  > Given: Single-switch flow
  
  > When: The single switch is disconnected
  
  > Then: The flow becomes 'Down'
  
  > When: The single switch is connected back
  
  > Then: The flow becomes 'Up'
  
  > And: Remove the flow
  
* Flow goes to 'Down' status when source switch is disconnected (no-intermediate-switch flow)
  
  > Given: No-intermediate-switch flow
  
  > When: The source switch is disconnected
  
  > Then: The flow becomes 'Down'
  
  > When: The source switch is connected back
  
  > Then: The flow becomes 'Up'
  
  > And: Remove the flow
  
* Flow goes to 'Down' status when destination switch is disconnected (no-intermediate-switch flow)
  
  > Given: No-intermediate-switch flow
  
  > When: The destination switch is disconnected
  
  > Then: The flow becomes 'Down'
  
  > When: The destination switch is connected back
  
  > Then: The flow becomes 'Up'
  
  > And: Remove the flow
  
* Flow goes to 'Down' status when source switch is disconnected (intermediate-switch flow)
  
  > Given: Intermediate-switch flow
  
  > When: The source switch is disconnected
  
  > Then: The flow becomes 'Down'
  
  > When: The source switch is connected back
  
  > Then: The flow becomes 'Up'
  
  > And: Remove the flow
  
* Flow goes to 'Down' status when destination switch is disconnected (intermediate-switch flow)
  
  > Given: Intermediate-switch flow
  
  > When: The destination switch is disconnected
  
  > Then: The flow becomes 'Down'
  
  > When: The destination switch is connected back
  
  > Then: The flow becomes 'Up'
  
  > And: Remove the flow
  
* Flow goes to 'Down' status when an intermediate switch is disconnected and there is no ability to reroute [0]
  
  > Given: An intermediate-switch flow without alternative paths
  
  > When: The intermediate switch is disconnected
  
  > Then: The flow becomes 'Down'
  
  > When: Set reflow_on_switch_activation=true
  
  > And: Connect the intermediate switch back
  
  > Then: The flow is Up
  
  > And: Restore topology to the original state, remove the flow
  
* Flow in 'Down' status is rerouted when discovering a new ISL
  
  > Given: An intermediate-switch flow with one alternative path at least
  
  > When: Bring all ports down on the source switch that are involved in the current and alternative paths
  
  > Then: The flow goes to 'Down' status
  
  > When: Bring all ports up on the source switch that are involved in the alternative paths
  
  > Then: The flow goes to 'Up' status
  
  > And: The flow was rerouted
  
  > And: Bring port involved in the original path up and delete the flow
  
* Flow in 'Down' status is rerouted when connecting a new switch
  
  > Given: An intermediate-switch flow with one alternative path at least
  
  > When: Disconnect all intermediate switches that are involved in the current and alternative paths
  
  > Then: The flow goes to 'Down' status
  
  > When: Connect switches that are involved in the alternative paths
  
  > Then: The flow goes to 'Up' status
  
  > And: The flow was rerouted
  
  > And: Connect switches back involved in the original path and delete the flow
  
* Flow in 'Up' status is not rerouted when discovering a new ISL and more preferable path is available
  
  > Given: A flow with one alternative path at least
  
  > And: Make the current flow path less preferable than others
  
  > When: One of the links not used by flow goes down
  
  > Then: Link status becomes 'FAILED'
  
  > When: Failed link goes up
  
  > Then: Link status becomes 'DISCOVERED'
  
  > And: The flow is not rerouted and doesn't use more preferable path
  
  > And: Delete the flow
  
* Flow in 'Up' status is not rerouted when connecting a new switch and more preferable path is available
  
  > Given: A flow with one alternative path at least
  
  > And: Make the current flow path less preferable than others
  
  > When: Disconnect one of the switches not used by flow
  
  > Then: The switch is really disconnected from the controller
  
  > When: Connect the switch back to the controller
  
  > Then: The switch is really connected to the controller
  
  > And: The flow is not rerouted and doesn't use more preferable path
  
  > And: Delete the flow
  
#### FlowSync

* Able to synchronize a flow (install missing flow rules, reinstall existing) without rerouting
  
  > Given: An intermediate-switch flow with one deleted rule on each switch
  
  > When: Synchronize the flow
  
  > Then: The flow is not rerouted
  
  > And: Missing flow rules are installed (existing ones are reinstalled) on all switches
  
  > And: Delete the flow
  
* Able to synchronize a flow (install missing flow rules, reinstall existing) with rerouting
  
  > Given: An intermediate-switch flow with two possible paths at least and one deleted rule on each switch
  
  > And: Make one of the alternative flow paths more preferable than the current one
  
  > When: Synchronize the flow
  
  > Then: The flow is rerouted
  
  > And: Flow rules are installed/reinstalled on switches remained from the original flow path
  
  > And: Flow rules are installed on new switches involved in the current flow path
  
  > And: Flow rules are deleted from switches that are NOT involved in the current flow path
  
  > And: Delete the flow and link props, reset link costs
  
#### IntentionalReroute
Verify that on-demand reroute operations are performed accurately.

* Should not be able to reroute to a path with not enough bandwidth available
  
  > Given: A flow with alternate paths available
  
  > When: Make the current path less preferable than alternatives
  
  > And: Make all alternative paths to have not enough bandwidth to handle the flow
  
  > And: Init a reroute to a more preferable path
  
  > Then: The flow is NOT rerouted because of not enough bandwidth on alternative paths
  
  > And: Remove the flow, restore the bandwidth on ISLs, reset costs
  
* Should be able to reroute to a better path if it has enough bandwidth
  
  > Given: A flow with alternate paths available
  
  > When: Make one of the alternative paths to be the most preferable among all others
  
  > And: Make the future path to have exact bandwidth to handle the flow
  
  > And: Init a reroute of the flow
  
  > Then: The flow is successfully rerouted and goes through the preferable path
  
  > And: 'Thin' ISL has 0 available bandwidth left
  
  > And: Remove the flow, restore bandwidths on ISLs, reset costs
  
#### FlowValidationNegative
The specification covers the following scenarios:
              -- Deleting flow rule from a switch and check if switch and flow validation fails.
              -- Failed switch validation should not cause validation errors for flows with all rules in place.
              Test case permutations (full-factored):
                 - forward and reverse flows
                 - ingress, transit and egress switches
                 - Single switch, two switch and three+ switch flow spans.

* Flow and switch validation should fail in case of missing rules with single switch configuration
  
  > Given: Two flows with single switch configuration
  
  > And: Both flows have the same switches in path
  
  > When: forward flow rule from first flow on single switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged forward flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with single switch configuration
  
  > Given: Two flows with single switch configuration
  
  > And: Both flows have the same switches in path
  
  > When: reverse flow rule from first flow on single switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged reverse flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with neighbouring configuration
  
  > Given: Two flows with neighbouring configuration
  
  > And: Both flows have the same switches in path
  
  > When: forward flow rule from first flow on first switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged forward flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with neighbouring configuration
  
  > Given: Two flows with neighbouring configuration
  
  > And: Both flows have the same switches in path
  
  > When: reverse flow rule from first flow on first switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged reverse flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with neighbouring configuration
  
  > Given: Two flows with neighbouring configuration
  
  > And: Both flows have the same switches in path
  
  > When: forward flow rule from first flow on last switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged forward flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with neighbouring configuration
  
  > Given: Two flows with neighbouring configuration
  
  > And: Both flows have the same switches in path
  
  > When: reverse flow rule from first flow on last switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged reverse flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with transit configuration
  
  > Given: Two flows with transit configuration
  
  > And: Both flows have the same switches in path
  
  > When: forward flow rule from first flow on first switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged forward flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with transit configuration
  
  > Given: Two flows with transit configuration
  
  > And: Both flows have the same switches in path
  
  > When: reverse flow rule from first flow on first switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged reverse flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with transit configuration
  
  > Given: Two flows with transit configuration
  
  > And: Both flows have the same switches in path
  
  > When: forward flow rule from first flow on middle switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged forward flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with transit configuration
  
  > Given: Two flows with transit configuration
  
  > And: Both flows have the same switches in path
  
  > When: reverse flow rule from first flow on middle switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged reverse flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with transit configuration
  
  > Given: Two flows with transit configuration
  
  > And: Both flows have the same switches in path
  
  > When: forward flow rule from first flow on last switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged forward flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
* Flow and switch validation should fail in case of missing rules with transit configuration
  
  > Given: Two flows with transit configuration
  
  > And: Both flows have the same switches in path
  
  > When: reverse flow rule from first flow on last switch gets deleted
  
  > Then: Intact flow should be validated successfully
  
  > And: Damaged reverse flow validation should fail, while other direction should be validated successfully
  
  > And: Flow rule discrepancy should contain dpID of the affected switch and cookie of the damaged flow
  
  > And: Validation of non-affected flow should succeed
  
  > And: Affected switch should have one missing rule with the same cookie as the damaged flow
  
  > And: There should be no excess rules on the affected switch
  
  > And: Validation of non-affected switches (if any) should succeed
  
  > And: Delete the flows
  
#### ThrottlingReroute
This test verifies that we do not perform a reroute as soon as we receive a reroute request (we talk only about
automatic reroutes here; manual reroutes are still performed instantly). Instead, system waits for 'reroute.delay'
seconds and if no new reroute requests are issued, it performs ONE reroute for each requested flowId. If ANY new reroute
is issued during 'reroute.delay' the timer is refreshed. 
System should stop refreshing the timer if 'reroute.hardtimeout' is reached and perform all the queued reroutes (unique 
for each flowId).

* Reroute is not performed while new reroutes are being issued
  
  > Given: Multiple flows that can be rerouted independently (use short unique paths)
  
  > When: All flows break one by one
  
  > Then: The oldest broken flow is still not rerouted before rerouteDelay run out
  
  > And: The oldest broken flow is rerouted when the rerouteDelay runs out
  
  > And: The rest of the flows are rerouted too
  
  > And: cleanup: restore broken paths and delete flows
  
* Reroute is performed after hard timeout eventhough new reroutes are still being issued
  
  > Given: Multiple flows that can be rerouted independently (use short unique paths)
  
  > When: All flows begin to continuously reroute in a loop
  
  > Then: Right until hard timeout should run out no flow reroutes happen
  
  > And: Flows should start to reroute after hard timeout, eventhough reroutes are still being triggered
  
  > And: cleanup: delete flows
  
  > Cleanup: revive all paths
  
* Flow can be safely deleted while it is in the reroute window waiting for reroute
  
  > Given: A flow
  
  > When: Init a flow reroute by breaking current path
  
  > And: Immediately remove the flow before reroute delay runs out and flow is actually rerouted
  
  > Then: The flow is not present in NB
  
  > And: Related switches have no excess rules
  
  > And: cleanup: restore broken path
  
#### FlowPing
This spec tests all the functionality related to flow pings. 
Flow ping feature sends a 'ping' packet at the one end of the flow, expecting that this packet will 
be delivered at the other end. 'Pings' the flow in both directions(forward and reverse).

* Able to ping a flow with vlan between switches 00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:08
  
  > Given: A flow with random vlan
  
  > When: Ping the flow
  
  > Then: Ping is successfull
  
  > And: No errors
  
  > And: Remove the flow
  
* Able to ping a flow with no vlan between switches 00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:08
  
  > Given: A flow with no vlan
  
  > When: Ping the flow
  
  > Then: Ping is successful
  
  > And: No errors
  
  > And: Remove the flow
  
* Flow ping can detect a broken path
  
  > Given: A flow with at least 1 a-switch link
  
  > When: Break the flow by removing rules from a-switch
  
  > And: Ping the flow
  
  > Then: Ping response properly shows that certain direction is unpingable
  
  > And: Restore rules, costs and remove the flow
  
* Able to ping a single-switch flow
  
  > Given: A single-switch flow
  
  > When: Ping the flow
  
  > Then: The flow is pingable
  
  > And: No errors are present
  
  > And: Remove the flow
  
* Verify error if try to ping with wrong flowId
  
  > When: Send ping request with non-existing flowId
  
  > Then: Receive error response
  
#### SwitchRules
Verify how Kilda behaves with switch rules (either flow rules or default rules) under different 
circumstances: e.g. persisting rules on newly connected switch, installing default rules on new switch etc.

* Default rules are installed on an OF_13 switch(00:00:00:00:00:00:00:01)
  
  > Expect: Default rules are installed on the OF_13 switch
  
* Default rules are installed on a new OF_13 switch(00:00:00:00:00:00:00:01) when connecting it to the controller
  
  > Given: A switch with no rules installed and not connected to the controller
  
  > When: Connect the switch to the controller
  
  > Then: Default rules are installed on the switch
  
* Pre-installed rules are not deleted from a new switch connected to the controller
  
  > Given: A switch with some rules installed (including default) and not connected to the controller
  
  > When: Connect the switch to the controller
  
  > Then: Previously installed rules are not deleted from the switch
  
  > And: Delete previously installed rules
  
* Able to delete rules from a switch (delete-action=DROP_ALL)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
* Able to delete rules from a switch (delete-action=DROP_ALL_ADD_DEFAULTS)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
* Able to delete rules from a switch (delete-action=IGNORE_DEFAULTS)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
* Able to delete rules from a switch (delete-action=OVERWRITE_DEFAULTS)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
* Able to delete rules from a switch (delete-action=REMOVE_DEFAULTS)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
* Able to delete rules from a switch (delete-action=REMOVE_ADD_DEFAULTS)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
* Able to delete default rule from a switch (delete-action=REMOVE_DROP)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules back
  
* Able to delete default rule from a switch (delete-action=REMOVE_BROADCAST)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules back
  
* Able to delete default rule from a switch (delete-action=REMOVE_UNICAST)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules back
  
* Able to delete default rule from a switch (delete-action=REMOVE_VERIFICATION_LOOP)
  
  > Given: A switch with some flow rules installed
  
  > When: Delete rules from the switch
  
  > Then: The corresponding rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules back
  
* Able to delete switch rules by cookie
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by cookie
  
  > Then: The requested rules are really deleted
  
  > And: Delete the flow
  
* Able to delete switch rules by priority
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by priority
  
  > Then: The requested rules are really deleted
  
  > And: Delete the flow
  
* Attempt to delete switch rules by supplying non-existing cookie leaves all rules intact
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by non-existing cookie
  
  > Then: All rules are kept intact
  
  > And: Delete the flow
  
* Attempt to delete switch rules by supplying non-existing priority leaves all rules intact
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by non-existing priority
  
  > Then: All rules are kept intact
  
  > And: Delete the flow
  
* Able to delete switch rules by inPort
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by inPort
  
  > Then: The requested rules are really deleted
  
  > And: Delete the flow
  
* Able to delete switch rules by inVlan
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by inVlan
  
  > Then: The requested rules are really deleted
  
  > And: Delete the flow
  
* Able to delete switch rules by inPort and inVlan
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by inPort and inVlan
  
  > Then: The requested rules are really deleted
  
  > And: Delete the flow
  
* Able to delete switch rules by outPort
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by outPort
  
  > Then: The requested rules are really deleted
  
  > And: Delete the flow
  
* Attempt to delete switch rules by supplying non-existing inPort leaves all rules intact
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by non-existing inPort
  
  > Then: All rules are kept intact
  
  > And: Delete the flow
  
* Attempt to delete switch rules by supplying non-existing inVlan leaves all rules intact
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by non-existing inVlan
  
  > Then: All rules are kept intact
  
  > And: Delete the flow
  
* Attempt to delete switch rules by supplying non-existing inPort and inVlan leaves all rules intact
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by non-existing inPort and inVlan
  
  > Then: All rules are kept intact
  
  > And: Delete the flow
  
* Attempt to delete switch rules by supplying non-existing outPort leaves all rules intact
  
  > Given: A switch with some flow rules installed
  
  > When: Delete switch rules by non-existing outPort
  
  > Then: All rules are kept intact
  
  > And: Delete the flow
  
* Able to synchronize rules on a switch (install missing rules)
  
  > Given: A switch with missing rules
  
  > When: Synchronize rules on the switch
  
  > Then: The corresponding rules are installed on the switch
  
  > And: No missing rules were found after rules validation
  
  > And: Delete the flow
  
#### Meters
The test suite checks if traffic meters, including default, are set and deleted in a correct way.

* Unable to delete meter with invalid ID -1 on a non-Centec switch
  
  > When: Try to delete meter with invalid ID
  
  > Then: Got BadRequest because meter ID is invalid
  
* Unable to delete meter with invalid ID 0 on a Centec switch
  
  > When: Try to delete meter with invalid ID
  
  > Then: Got BadRequest because meter ID is invalid
  
* Unable to delete meter with invalid ID -1 on a non-Centec switch
  
  > When: Try to delete meter with invalid ID
  
  > Then: Got BadRequest because meter ID is invalid
  
* Unable to delete meter with invalid ID 0 on a Centec switch
  
  > When: Try to delete meter with invalid ID
  
  > Then: Got BadRequest because meter ID is invalid
  
* Default meters should be re-calculated to kbps on Centec switches
  
  > Given: Ensure the hardware topology is used and collect all Centec switches
  
  > When: Try to get all meters from the switches
  
  > Then: Only the default meters should be present on each switch
  
* Default meters should express bandwidth in packet/s rather than kbps on the non-Centec switches
  
  > Given: All Openflow 1.3 compatible switches
  
  > When: Try to get meters from all the switches
  
  > Then: Only the default meters should be present on each switch
  
* Creating a flow should create new meters on a switch
  
  > Given: A switch with OpenFlow 1.3 support
  
  > When: Get default meters from the switch
  
  > And: Create a flow
  
  > Then: New meters should appear after flow setup
  
  > And: All new meters should have KBPS, BURST and STATS flags installed
  
  > And: All new meters rate should be equal to flow's rate
  
  > When: Delete a flow
  
  > Then: New meters should disappear from the switch
  
* Meter burst size should not exceed 105% of 150 kbps on non-Centec switches
  
  > Given: A flow with 150 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 150 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Meter burst size should not exceed 105% of 1000 kbps on non-Centec switches
  
  > Given: A flow with 1000 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 1000 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Meter burst size should not exceed 105% of 1024 kbps on non-Centec switches
  
  > Given: A flow with 1024 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 1024 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Meter burst size should not exceed 105% of 5120 kbps on non-Centec switches
  
  > Given: A flow with 5120 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 5120 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Meter burst size should not exceed 105% of 10240 kbps on non-Centec switches
  
  > Given: A flow with 10240 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 10240 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Meter burst size should not exceed 105% of 2480 kbps on non-Centec switches
  
  > Given: A flow with 2480 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 2480 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Meter burst size should not exceed 105% of 960000 kbps on non-Centec switches
  
  > Given: A flow with 960000 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 960000 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be between 100.5% and 105% of the flow's rate
  
  > Cleanup: Delete the flow
  
* Flow burst should be set to 1024 kbps on Centec switches in case of 975 kbps flow bandwidth
  
  > Given: A flow with 975 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 975 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be 1024 kbit/s regardless the flow speed
  
  > Cleanup: Delete the flow
  
* Flow burst should be set to 1050 kbps on Centec switches in case of 1000 kbps flow bandwidth
  
  > Given: A flow with 1000 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 1000 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be 1024 kbit/s regardless the flow speed
  
  > Cleanup: Delete the flow
  
* Flow burst should be set to 32000 kbps on Centec switches in case of 30478 kbps flow bandwidth
  
  > Given: A flow with 30478 kbps bandwidth is created on OpenFlow 1.3 compatible switch
  
  > When: Update flow bandwidth to 30478 kbps
  
  > Then: New meters should be installed on the switch
  
  > And: New meters rate should be equal to flow bandwidth
  
  > And: New meters burst size should be 1024 kbit/s regardless the flow speed
  
  > Cleanup: Delete the flow
  
* Kilda should be able to delete a meter
  
  > Given: Select a switch and retrieve default meters
  
  > When: A flow is created and its meter is deleted
  
  > Then: Delete operation should be successful
  
  > And: Delete the flow
  
  > And: Check if no excessive meters are installed on the switch
  
#### SwitchFailures
This spec verifies different situations when Kilda switches suddenly disconnect from the controller.
Note: For now it is only runnable on virtual env due to no ability to disconnect hardware switches

* ISL is still able to properly fail even after switches were reconnected
  
  > Given: A flow
  
  > When: Two neighbouring switches of the flow go down simultaneously
  
  > And: ISL between those switches looses connection
  
  > And: Switches go back up
  
  > Then: ISL still remains up right before discovery timeout should end
  
  > And: ISL fails after discovery timeout
  
  > And: The flow goes down OR changes path to avoid failed ISL after reroute timeout
  
  > And: Cleanup: restore connection, remove the flow
  
* System can handle situation when switch reconnects while flow is being created
  
  > Given: Source and destination switches
  
  > When: Start creating a flow between these switches
  
  > And: One of the switches goes down without waiting for flow's UP status
  
  > And: Goes back up in 2 seconds
  
  > Then: The flow is UP and valid
  
  > And: Rules are valid on the knocked out switch
  
  > And: Remove the flow
  
* System can handle situation when switch reconnects while flow is being rerouted
  
  > Given: A flow with alternative paths available
  
  > And: There is a more preferable alternative path
  
  > When: Init reroute of the flow to a better path
  
  > And: Immediately disconnect a switch on the new path
  
  > And: Reconnect it back in a couple of seconds
  
  > Then: The flow is UP and valid
  
  > And: Rules are valid on the knocked out switch
  
  > And: Remove the flow and reset costs
  
#### SwitchPortConfig
Verify that Kilda allows to properly control port state on switches (bring ports up or down).

* Able to bring ISL-busy port down/up on switch(00:00:00:00:00:00:00:01)
  
  > When: Bring port down on the switch
  
  > Then: ISL between switches becomes 'FAILED'
  
  > And: Port failure is logged in OpenTSDB
  
  > When: Bring port up on the switch
  
  > Then: ISL between switches becomes 'DISCOVERED'
  
  > And: Port UP event is logged in OpenTSDB
  
* Able to bring ISL-free port down/up on switch(00:00:00:00:00:00:00:01)
  
  > When: Bring port down on the switch
  
  > Then: Port is really DOWN
  
  > When: Bring port up on the switch
  
  > Then: Port is really UP
  
#### PortAntiflap
Anti-flap feature is aimed to address the problem of blinking ports. Sometimes it happens that certain port on a switch
begins to blink for a very short period of time. If it is a short-time behavior, then we don't want to init a
port down event and reroute the flow. Otherwise we wait for 'antiflapWarmup' time and assign that blinking port a DOWN 
status. Then, when it comes back up it should remain in a stable 'up' state for at least 'antiflapCooldown' seconds to
actually become UP for the rest of the system.
Initially, port is considered 'flapping' if it changes status quicker than once in 'antiflap.min' seconds (port will
change status from UP to DOWN only after 'antiflap.min' in case of a single-time change of status)

* Flapping port is brought down only after antiflap warmup and stable port is brought up only after cooldown timeout
  
  > Given: Switch, port and ISL related to that port
  
  > When: ISL port begins to blink
  
  > Then: Right before warmup timeout runs out the related ISL remains up
  
  > And: After warmup timeout the related ISL goes down
  
  > And: ISL remains down even after cooldown timeout
  
  > When: Port stops flapping, ending in UP state
  
  > Then: Right before cooldown timeout runs out the ISL remains down
  
  > And: After cooldown timeout the ISL goes up
  
  > Cleanup: ----
  
* Port goes down in 'antiflap.min' seconds if no flapping occurs
  
  > Given: Switch, port and ISL related to that port
  
  > When: Port goes down
  
  > Then: Related ISL goes down in about 'antiflapMin' seconds
  
  > And: cleanup: Bring port up
  
* System properly registers events order when port flaps incredibly fast (end with Up)[2]
  
  > When: Port blinks rapidly for longer than 'antiflapWarmup' seconds, ending in UP state
  
  > Then: Related ISL is FAILED
  
  > And: After the port cools down the ISL is discovered again
  
  > Cleanup: ----
  
* System properly registers events order when port flaps incredibly fast (end with Down)[2]
  
  > When: Port blinks rapidly for longer than 'antiflapWarmup' seconds, ending in DOWN state
  
  > Then: Related ISL is FAILED
  
  > And: ISL remains failed even after the port cools down
  
  > And: cleanup: restore broken ISL
  
  > Cleanup: ----
  
#### LinkProperties

* Empty list is returned if there are no properties
  
  > Expect: Get link properties is empty for no properties
  
* Valid error response is returned when sending invalid char in link props key
  
  > When: Send link property request with invalid character
  
  > Then: Response states that operation failed
  
* Unable to create link property with invalid switchId format
  
  > When: Try creating link property with invalid switchId format
  
  > Then: Response with error is received
  
* Unable to create link property with non-numeric values
  
  > When: Try creating link property with non-numeric values
  
  > Then: Response with error is received
  
* Searching for link props with src switch and src port (single result)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with src switch and src port (multiple results)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with dst switch and dst port
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with dst switch and dst port (no results)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with src and dst switch
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with src and dst switch (same switch)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with src and dst port
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with src and dst port (same port)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Searching for link props with full match
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
* Updating costs via link props actually updates costs on ISLs
  
  > Given: An ISL
  
  > When: Update cost on ISL via link props
  
  > Then: Cost on ISL is really updated
  
  > And: Cost on reverse ISL is not changed
  
  > When: Delete link props
  
  > Then: Cost on ISL is changed to the default value
  
* Newly discovered ISL gets cost from link property existed before ISL was discovered
  
  > Given: An ISL
  
  > And: Bring port down on the source switch
  
  > And: Delete ISL from the database
  
  > And: Update cost on ISL via link props
  
  > When: Bring port up on the source switch to discover a new ISL
  
  > Then: Newly discovered ISL gets cost from link property existed before ISL was discovered
  
  > And: Delete link props
  
#### Link

* Get all flows (UP/DOWN) going through a particular existing link
  
  > Given: Two active not neighboring switches
  
  > And: Forward flow from source switch to destination switch
  
  > And: Reverse flow from destination switch to source switch
  
  > And: Forward flow from source switch to some 'internal' switch
  
  > And: Reverse flow from 'internal' switch to source switch
  
  > When: Get all flows going through the link from source switch to 'internal' switch
  
  > Then: All created flows are in the response list
  
  > When: Get all flows going through the link from some 'internal' switch to destination switch
  
  > Then: Only the first and second flows are in the response list
  
  > When: Bring all ports down on source switch that are involved in current and alternative paths
  
  > Then: All flows go to 'Down' status
  
  > When: Get all flows going through the link from source switch to 'internal' switch
  
  > Then: All created flows are in the response list
  
  > When: Get all flows going through the link from 'internal' switch to destination switch
  
  > Then: Only the first and second flows are in the response list
  
  > When: Bring ports up
  
  > Then: All flows go to 'Up' status
  
  > And: Delete all created flows
  
* Unable to get flows for NOT existing link (src_switch doesn't exist) 
  
  > When: Get flows for NOT existing link
  
  > Then: An error is received (404 code)
  
* Unable to get flows for NOT existing link (src_port doesn't exist) 
  
  > When: Get flows for NOT existing link
  
  > Then: An error is received (404 code)
  
* Unable to get flows for NOT existing link (dst_switch doesn't exist) 
  
  > When: Get flows for NOT existing link
  
  > Then: An error is received (404 code)
  
* Unable to get flows for NOT existing link (dst_port doesn't exist) 
  
  > When: Get flows for NOT existing link
  
  > Then: An error is received (404 code)
  
* Unable to get flows with invalid query parameters (src_port is invalid) 
  
  > When: Get flows with invalid src_port
  
  > Then: An error is received (400 code)
  
* Unable to get flows with invalid query parameters (dst_port is invalid) 
  
  > When: Get flows with invalid dst_port
  
  > Then: An error is received (400 code)
  
* Unable to get flows with invalid query parameters (src_port & dst_port is invalid) 
  
  > When: Get flows with invalid src_port & dst_port
  
  > Then: An error is received (400 code)
  
* Unable to get flows without full specifying a particular link (src_switch is missing)
  
  > When: Get flows without specifying src_switch
  
  > Then: An error is received (400 code)
  
* Unable to get flows without full specifying a particular link (src_port is missing)
  
  > When: Get flows without specifying src_port
  
  > Then: An error is received (400 code)
  
* Unable to get flows without full specifying a particular link (dst_switch is missing)
  
  > When: Get flows without specifying dst_switch
  
  > Then: An error is received (400 code)
  
* Unable to get flows without full specifying a particular link (dst_port is missing)
  
  > When: Get flows without specifying dst_port
  
  > Then: An error is received (400 code)
  
* Cannot delete nonexistent link
  
  > Given: Parameters of nonexistent link
  
  > When: Try to delete nonexistent link
  
  > Then: Got 404 NotFound
  
* Cannot delete active link
  
  > Given: Parameters for active link
  
  > When: Try to delete active link
  
  > Then: Got 400 BadRequest because link is active
  
* Can delete inactive link
  
  > Given: Parameters for inactive link
  
  > When: Try to delete inactive link
  
  > Then: Check that link is actually deleted
  
  > And: Cleanup: restore link
  


  

