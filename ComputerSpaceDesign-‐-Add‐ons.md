# Backplane

The backplane board uses a 12 pin IDC connector for connection of the control panel.
The pin-layout is as follows (birds-eye view in direction to the top-side of the backplane PCB):

![Screenshot 2025-05-08 105209](https://github.com/user-attachments/assets/c8edc915-32c9-4881-a7f4-83b1580c9fbd)

(work in progress)

# Relay Replacement

The relay replacement uses an 4N25 optocoupler IC. It consists of an internal IR LED and an IR phototransistor.
The internal IR LED requires an 360 Ohm resistor to adapt the 5VDC of the CS sync-board to an approbriate level.
Therefore the orientation of the relay replacement board, relative to the sync-board is importand and must be as follows:

![Screenshot 2025-05-08 110834](https://github.com/user-attachments/assets/c0534767-2175-4a24-a800-1a37dc0f4948)

(work in progress)