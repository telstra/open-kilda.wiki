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
 
- [OpenTsdb](#opentsdb)
- [IslCost](#islcost)
- [IslMovement](#islmovement)
- [Flows](#flows)
- [FlowCrud](#flowcrud)
- [Bandwidth](#bandwidth)
- [AutoReroute](#autoreroute)
- [IntentionalReroute](#intentionalreroute)
- [ThrottlingReroute](#throttlingreroute)
- [FlowPing](#flowping)
- [SwitchRules](#switchrules)
- [Switch](#switch)
- [SwitchFailures](#switchfailures)
- [SwitchPortConfig](#switchportconfig)
- [LinkProperties](#linkproperties)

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
  
  
#### Flows

* Removing flow while it is still in progress of being set up should not cause rule discrepancies
  
  > Given: A potential flow
  
  > When: Init creation of a new flow
  
  > And: Immediately remove the flow
  
  > Then: All related switches have no discrepancies in rules
  
  
#### FlowCrud
Verify CRUD operations and health of most typical types of flows on different types of switches.

* Valid flow without transit switch and with random vlans has traffic and no rule discrepancies             (00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:03)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid flow without transit switch and without vlans has traffic and no rule discrepancies             (00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:03)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid flow without transit switch and vlan only on src has traffic and no rule discrepancies             (00:00:00:00:00:00:00:07 - 00:00:00:00:00:00:00:03)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid flow with transit switch and random vlans has traffic and no rule discrepancies             (00:00:00:00:00:00:00:01 - 00:00:00:00:00:00:00:07)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid flow with transit switch and no vlans has traffic and no rule discrepancies             (00:00:00:00:00:00:00:01 - 00:00:00:00:00:00:00:07)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid flow with transit switch and vlan only on dst has traffic and no rule discrepancies             (00:00:00:00:00:00:00:01 - 00:00:00:00:00:00:00:07)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid single-switch flow with vlans has traffic and no rule discrepancies             (00:00:00:00:00:00:00:08 - 00:00:00:00:00:00:00:08)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid single-switch flow without vlans has traffic and no rule discrepancies             (00:00:00:00:00:00:00:08 - 00:00:00:00:00:00:00:08)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Valid single-switch flow with vlan only on dst has traffic and no rule discrepancies             (00:00:00:00:00:00:00:08 - 00:00:00:00:00:00:00:08)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on every switch of the flow
  
  > And: No discrepancies when doing flow validation
  
  > And: The flow allows traffic (only applicable flows are checked)
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on every switch of the flow
  
  
* Able to create single switch single port flow with different vlan (00:00:00:00:00:00:00:01)
  
  > Given: A flow
  
  > Expect: No rule discrepancies on the switch
  
  > And: No discrepancies when doing flow validation
  
  > When: Remove the flow
  
  > Then: The flow is not present in NB
  
  > And: ISL bandwidth is restored
  
  > And: No rule discrepancies on the switch after delete
  
  
#### Bandwidth
Verify that ISL's bandwidth behaves consistently and does not allow any oversubscribtions etc.

* Available bandwidth on ISLs changes respectively when creating/updating a flow
  
  > Given: Two active not neighboring switches
  
  > When: Create a flow with a valid bandwidth
  
  > Then: The flow is successfully created and has 'Up' status
  
  > And: Available bandwidth on ISLs is changed in accordance with flow maximum bandwidth
  
  > When: Update the flow with a valid bandwidth
  
  > Then: The flow is successfully updated and has 'Up' status
  
  > And: Available bandwidth on ISLs is changed in accordance with new flow maximum bandwidth
  
  > And: Delete the flow
  
  
* Longer path is chosen in case of not enough available bandwidth on a shorter path
  
  > Given: Two active switches and two possible flow paths at least
  
  > When: Create a flow to reduce available bandwidth on links of the expected preferable path
  
  > Then: The flow is successfully created and really built through the expected preferable path
  
  > When: Create another flow. One path is shorter but available bandwidth is not enough, another path is longer
  
  > Then: The flow is successfully created and built through longer path where available bandwidth is enough
  
  > And: Delete created flows
  
  
* Unable to exceed bandwidth limit on ISL when creating a flow
  
  > Given: Two active switches
  
  > When: Create a flow with a bandwidth that exceeds available bandwidth on ISL
  
  > Then: The flow is not created because flow path should not be found
  
  
* Unable to exceed bandwidth limit on ISL when updating a flow
  
  > Given: Two active switches
  
  > When: Create a flow with a valid bandwidth
  
  > Then: The flow is successfully created and has 'Up' status
  
  > When: Update the flow with a bandwidth that exceeds available bandwidth on ISL
  
  > Then: The flow is not updated because flow path should not be found
  
  > And: Delete the flow
  
  
* Able to exceed bandwidth limit on ISL when creating/updating a flow with ignore_bandwidth = true
  
  > Given: Two active switches
  
  > When: Create a flow with a bandwidth that exceeds available bandwidth on ISL (ignore_bandwidth = true)
  
  > Then: The flow is successfully created and has 'Up' status
  
  > When: Update the flow with a bandwidth that exceeds available bandwidth on ISL (ignore_bandwidth = true)
  
  > Then: The flow is successfully updated and has 'Up' status
  
  > And: Delete the flow
  
  
* Able to update bandwidth to maximum link speed without using alternate links
  
  > Given: Two active neighboring switches
  
  > When: Create a flow with a valid small bandwidth
  
  > Then: The flow is successfully created and has 'Up' status
  
  > And: Only one link is involved in flow path
  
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
  
  > When: Set reflow_on_switch_activation=false
  
  > And: Connect the intermediate switch back
  
  > Then: The flow is Down
  
  > And: Restore topology to the original state, remove the flow
  
  
* Flow goes to 'Down' status when an intermediate switch is disconnected and there is no ability to reroute [1]
  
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
  
  
#### ThrottlingReroute
This test verifies that we do not perform a reroute as soon as we receive a reroute request (we talk only about
automatic reroutes here; manual reroutes are still performed instantly). Instead, system waits for 'reroute.delay'
seconds and if no new reroute requests are issued, it performs ONE reroute for each requested flowId. If ANY new reroute
is issued during 'reroute.delay' the timer is refreshed. 
System should stop refreshing the timer if 'reroute.hardtimeout' is reached and perform all the queued reroutes (unique 
for each flowId).

* Reroute is not performed while new reroutes are being issued (alt path available)
  
  > Given: A flow with alternate paths available
  
  > And: Make the current path less preferable than alternatives
  
  > When: One of the ISLs blinks for some time
  
  > Then: The flow remains on the same path
  
  > And: Still on the same path right before the timeout should run out
  
  > And: The flow reroutes (changes path) after window timeout
  
  > And: Do cleanup
  
  
* Reroute is not performed while new reroutes are being issued (no alt path)
  
  > Given: A flow
  
  > And: Ports that lead to alternative paths are brought down to deny alternative paths
  
  > When: One of the flow's ISLs blinks for some time (issuing reroutes)
  
  > And: Ends up in FAILED state
  
  > Then: The flow is not rerouted and remains UP
  
  > And: Still UP and on the same path right before the timeout should run out
  
  > And: The flow tries to reroute and goes DOWN after window timeout
  
  > And: Do cleanup
  
  
* Reroute timer is refreshed even if another flow reroute is issued
  
  > Given: 2 flows with alternate paths available
  
  > And: Make the current path for the flow1 less preferable than alternatives
  
  > When: Unique ISL for the flow1 blinks twice, initiating 2 reroutes of the flow1
  
  > And: Right before timeout ends the flow2 ISL blinks twice
  
  > Then: The flow1 is still on its path right before the updated timeout runs out
  
  > And: The flow1 reroutes (changes path) after window timeout
  
  > And: Do cleanup
  
  
* Reroute is performed after hard timeout even if new reroutes are still being issued
  
  > Given: A flow with alternate paths available
  
  > And: Make the current path less preferable than alternatives
  
  > When: One of the ISLs begins to blink
  
  > Then: The flow is still not rerouted right before hard timeout should end
  
  > And: The flow rerouted after hard timeout despite ISL is still blinking
  
  > And: Do cleanup
  
  > Cleanup: Wait for blinking thread to finish
  
  
* Flow can be safely deleted while it is in the reroute window waiting for reroute
  
  > Given: A flow
  
  > When: Init a flow reroute by blinking a port
  
  > And: Immediately remove the flow before reroute delay runs out and flow is actually rerouted
  
  > And: Refresh the reroute by blinking the port again
  
  > And: Wait until reroute delay runs out
  
  > Then: The flow is not present in NB
  
  > And: The flow is not present in Database
  
  > And: Related switches has no excess rules
  
  
* Auto-reroute on the flow which is already deleted should not revive the flow
  
  > Given: A flow
  
  > When: Remove the flow
  
  > And: Immediately break the path to init all flows on that path to reroute
  
  > Then: The flow is not present in the system after reroute timeout
  
  > And: No rule discrepancies observed
  
  > And: Bring port back up
  
  
#### FlowPing
This spec tests all the functionality related to flow pings. 
Flow ping feature sends a 'ping' packet at the one end of the flow, expecting that this packet will 
be delivered at the other end. 'Pings' the flow in both directions(forward and reverse).

* Able to ping a flow with vlan between switches 00:00:00:00:00:00:00:03 - 00:00:00:00:00:00:00:09
  
  > Given: A flow with random vlan
  
  > When: Ping the flow
  
  > Then: Ping is successfull
  
  > And: No errors
  
  > And: Remove the flow
  
  
* Able to ping a flow with no vlan between switches 00:00:00:00:00:00:00:03 - 00:00:00:00:00:00:00:09
  
  > Given: A flow with no vlan
  
  > When: Ping the flow
  
  > Then: Ping is successful
  
  > And: No errors
  
  > And: Remove the flow
  
  
* Flow ping can detect a broken forward path with 2000ms timeout
  
  > Given: A flow with at least 1 a-switch link
  
  > When: Break the flow by removing rules from a-switch
  
  > And: Ping the flow
  
  > Then: Ping response properly shows that certain direction is unpingable
  
  > And: Restore rules, costs and remove the flow
  
  
* Flow ping can detect a broken reverse path with 2000ms timeout
  
  > Given: A flow with at least 1 a-switch link
  
  > When: Break the flow by removing rules from a-switch
  
  > And: Ping the flow
  
  > Then: Ping response properly shows that certain direction is unpingable
  
  > And: Restore rules, costs and remove the flow
  
  
* Flow ping can detect a broken forward and reverse path with 2000ms timeout
  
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

* Default rules are installed on OF_13 switch(00:00:00:00:00:00:00:01)
  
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
  
  
* Able to delete non-default rules from a switch
  
  > Given: A switch with some flow rules installed
  
  > When: Delete non-default rules from the switch
  
  > Then: Non-default rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
  
* Able to delete all rules from a switch
  
  > Given: A switch with some flow rules installed
  
  > When: Delete all rules from the switch
  
  > Then: All rules are really deleted
  
  > And: Delete the flow
  
  > And: Install default rules if necessary
  
  
* Able to synchronize rules on a switch (install missing rules)
  
  > Given: A switch with missing rules
  
  > When: Synchronize rules on the switch
  
  > Then: The corresponding rules are installed on the switch
  
  > And: No missing rules were found after rules validation
  
  > And: Delete the flow
  
  
#### Switch

* Unable to delete meter with invalid ID
  
  > Given: A switch
  
  > When: Try to delete meter with invalid ID
  
  > Then: Got BadRequest because meter ID is invalid
  
  
#### SwitchFailures
This spec verifies different situations when Kilda switches suddenly disconnect from the controller.
Note: For now it is only runnable on virtual env due to no ability to disconnect hardware switches

* ISL is still able to properly fail even after switches were reconnected
  
  > Given: A flow
  
  > When: Two neighbouring switches of the flow go down simultaneously
  
  > And: ISL between those switches looses connection
  
  > And: Switches go back UP
  
  > Then: ISL still remains up right before discovery timeout should end
  
  > And: ISL fails after discovery timeout
  
  > And: The flow goes down OR changes path to avoid failed ISL after reroute timeout
  
  > And: Cleanup, restore connection, remove the flow
  
  
* System can handle situation when switch reconnects while flow is being created
  
  > Given: Source and destination switches
  
  > When: Start creating a flow between these switches
  
  > And: One of the switches goes down without waiting for flow's UP status
  
  > And: Goes back up in a second
  
  > Then: The flow is UP and valid
  
  > And: Rules are valid on the knocked out switch
  
  > And: Remove the flow
  
  
#### SwitchPortConfig
Verify that Kilda allows to properly control port state on switches (bring ports up or down).

* Able to bring switch port down/up (ISL-busy port)
  
  > Given: An ISL between active switches
  
  > When: Bring port down on switch
  
  > Then: ISL between switches becomes 'FAILED'
  
  > And: Port failure is logged in OTSDB
  
  > When: Bring port up on switch
  
  > Then: ISL between switches becomes 'DISCOVERED'
  
  > And: Port Up event is logged in OTSDB
  
  
* Able to bring switch port down/up (ISL-free port)
  
  > Given: An active switch and ISL-free port
  
  > When: Bring port down on switch
  
  > Then: Port is really 'down'
  
  > When: Bring port up on switch
  
  > Then: Port is really 'up'
  
  
#### LinkProperties

* Empty list is returned if no properties
  
  > Expect: Get link properties is empty for no properties
  
  
* Valid error response is returned when sending invalid char in link props key
  
  > When: Send link property request with invalid character
  
  > Then: Response states that operation failed
  
  
* Unable to create link property with invalid switchId format
  
  > When: Try creating link property with invalid switchId format
  
  > Then: Kilda responds with error
  
  
* Test searching for link props with src switch and src port (single result)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with src switch and src port (multiple results)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with dst switch and dst port
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with dst switch and dst port (no results)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with src and dst switch
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with src and dst switch (same switch)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with src and dst port
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with src and dst port (same port)
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  
* Test searching for link props with full match
  
  > When: Get link properties with search query
  
  > Then: Returned props list match expected
  
  

  

