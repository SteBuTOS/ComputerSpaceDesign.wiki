![cs_pcb_docu-motion](https://github.com/user-attachments/assets/57a3ccf0-f2fb-43a8-89c8-a5e1480369c2)

# Concept of Drifting Counters (aka Splipping Counters)

To understand the concept of drifting counters, it is necessary to have a basic understanding of composite video signals and how they are processed by an CRT in the first place:

## CRT/Composite excursion

Imagine you have a special flashlight (the Electron Gun) inside the big glass tube (the CRT). This flashlight doesn't shoot light, but a thin, invisible beam of tiny particles called electrons.

The screen at the front of the tube isn't just glass; its inside surface is coated with special stuff called phosphor. When the electron beam hits this phosphor, it glows, creating a tiny dot of light.

Now, how does the Composite Video Signal fit in? Think of it like a single package of instructions coming down a wire. This package contains three main types of information all mixed together:

- Brightness Information (Luminance): This tells the electron gun how strong the beam should be at any given moment. A stronger beam makes the phosphor dot glow brighter; a weaker beam makes it dimmer. If the beam is turned off completely, the spot is black.
- Color Information (Chrominance - for color TVs): This tells the system what color the dot should be. As CS is only b/w, this can be ignored for now.
- Timing Information (Sync Pulses): This is like the director shouting commands! It tells the electron beam exactly where to point and when.
Horizontal Sync: Tells the beam, "Okay, you've finished drawing one line across the screen from left to right. Quickly zip back to the left side and move down just a tiny bit to start the next line!"
Vertical Sync: Tells the beam, "Alright, you've drawn all the lines and reached the bottom right corner. Quickly jump all the way back to the top left corner to start drawing the whole picture (frame) over again!"
