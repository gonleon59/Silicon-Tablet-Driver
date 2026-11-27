# Recovery Contract

This is an observable UI/input contract. No new RPC endpoint or native API is added.
Timing, repeat counts and preservation criteria come from [spec.md](../spec.md).

| ID | Story | Initial state and action | Required evidence |
| --- | --- | --- | --- |
| H01 | US1 | Running, tablet absent for 60 s, then connect | Normal absent status; first pen/touch response; profile comparison |
| H02 | US1 | Connected, unplug tablet only, reconnect; 3 cycles | No error dialog; recovery times; pen/touch and saved settings |
| H03 | US2 | Connected, system sleep >=30 s, wake/unlock; 3 cycles | Actual sleep confirmed; input recovery times; state preservation |
| H04 | US2 | Disconnect tablet while asleep, wake absent, reconnect | Normal absence after wake and later input recovery |
| H05 | US3 | Display-only sleep/wake; 3 cycles | System remained awake; input/settings response; no inferred USB event |
| H06 | US4 | Unplug during drag in scratch window, reconnect | Button released, no stale drag; ordinary click works |
| H07 | US4 | Unplug during scroll in scratch window, reconnect | No stale scroll; a fresh gesture works |
| H08 | US1 | Dock detach/reattach on the actual route; 3 cycles | Route recorded separately; input, settings and running-instance checks |

H08 stays pending if no dock route is available. H01 must be coordinated so starting
without a tablet does not silently change an already running installation. A transport
loss result must identify whether the tablet, daemon or GUI connection actually ended.
If the desktop never becomes usable or a permission is missing, mark the case failed
or obstructed with the cause; do not count it as a successful 10-second recovery.
