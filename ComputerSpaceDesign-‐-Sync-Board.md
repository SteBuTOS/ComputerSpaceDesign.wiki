# Overview
![cs-pcb-docu-sync](https://github.com/user-attachments/assets/11513f8a-a324-4640-bc0a-ea30eb600ddc)

# Credit Management
* The presence of a credit is indicated as long as the relay switch is closed. It will become closed initially, as soon as the coin switch gets triggered, and held closed as long as Q13 receives a high signal on it's base. As soon as the base signal goes to low, the power supply for the relay coil collapses, allowing the relay-switch to open up again.

* As long as the relay switch is closed, the signal line that is directed to UE3:B (NOT-gate) gets pulled to ground, so that the signal coming out of the NOT-gate is high. And of course the other way around.

* That means, that the signal that comes out of UE3:B pin 4 is high, if a credit is present, and low, if no credit is present. That signal on low (no credit) is getting into UG3:B and UG3:A to their (active low) reset pin, holding both states to low, while no credit is present.

* UG3:B is used as a 1-bit memory cell, that momorizes if the machine draws a normal image (1s-level) or an inverted image (extended play/ "Hyperspace")

* UG3:A is used as a 1-bit memory cell, that memorizes if the machine is either in game mode (Q on pin 5 on high) or in attract mode (Qbar on pin 6 on high). 

* The signal that comes out of UG3:A pin 6 is used to trigger a credit consumption (whenever the machine state falls back from play mode to attract mode). This signal is going up to the trigger of UH3 (a 74121 monostable multivibrator). 

* UH3 is used as a 1-bit memory cell to memorize/indicate if the first credit is already consumed (consumed if Q is going to high)

* UD2:A (7474 flip-flop) is used as a 1-bit memory cell to memorize/indicate if the second credit is already consumed (consumed if its Q is going to high)

* The consumption of UD2:A's credit is either permanently present, depending on, if the 2PlayPerCoinSW is closed or not. The second trigger is Qbar of UH3, which works similar like a counter chain.

* Both Q's (UH3 and UD2:A) are going in the NAND-gate UG2:D, so that if both credits are consumed, the output of UG2:D on pin 11 is pulled low, which will end up on the base of Q13 and interrupt the current flow for the relais coil, allowing its switch to open up again and set the credit-indicator line on low again).

![cs_pcb_docu-sync-credit](https://github.com/user-attachments/assets/1dfbdd5c-f821-4795-a3d0-35d4537a269a)

The endurance of the Q signal of UH3 depends on the configuration of the 74121. In this particular case, it is C9 with a default capacitance of 200nF. This configuration results in a Q-signal of approx. 250µs. The relay must have a release-time within this timespan to work properly.

Options for relays:
* SPST Relay, Compac 2187 P/N 150-5, 5V DC Coil (or replacement with similar properties)
* Alternative Relay, SPST, 5V DC Coil, **release-time >250µs with increased capacitance on C9** (e.g. 3.5µF for release-time of 3ms)
* Optocoupler replacement
* Bypassing Credit Management by pulling UE3:B pin 3 to ground (bodge wire on UE3:B from pin 3 to pin 7 (gnd), results on an all time present credit)

# Start Condition

The start conditios are handled by UG2:C and UF2:A

The start is triggered by the StartSwitch and additional conditions are retrieved from UE3:B pin 4 (HI if credit is present) and UG3:A pin 6 (HI if in attract mode).

This means, a new game is initiated when...
* StartSwitch is pressed and released,
* A credit is present and
* Machine is in attract mode

# 12.6 VAC to 12 VDC Bridge rectifier

The sync-board is just hosting the 12 V rectifier, but has no need for 12 V for its remaining circuitry.
12 VDC are necessary for
* Sound creation on the memory/sound board and
* powering the coin counter

In case a modern switching power supply or a standard PC PSU is used that already provided 12VDC, the whole section is unnecessary and could remain unpopulated.

In that case the external 12 VDC has to be provided to
* Motion/sound board edge connector J3-21
* The coin counter has to be connected to 12 VDC and the sync board edge connector J5-19 (CoinCounter2)

Note: On the sync board, edge connector J5-16 (CoinCounter1) would normaly provide 12VDC (comming from the rectifier) and would not be used in this specific case.
