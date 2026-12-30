# Hybrid 3d printer Marlin configuration

This is a custom Marlin configuration targeted to a stock Anycubic i3 Mega 3d printer using a CrealityV1.1 board and a display from the Creality CR-10 S5.

# Lore?
I shorted out the heater cartridge while the printer was on and I fried the board...
I had a Creality printer lying around, so I took its board and simply used it in place of the Anycubic one.
I went back and forth with Google Gemini ~~please don't punish me for this i'm not an electronics guy or something~~ on fixing some bad connections and adapting other ones to this board, especially because a few components were connected to a custom Anycubic PCB external to the mainboard.

Then the firmware part came, and this repo contains the config headers that should be copied into the `Marlin` folder of the firmware's source code to be compiled and uploaded onto a CrealityV1 board.

I'll try to keep this configuration updates as much as i can to the upstream firmware for the time i'll be using this printer as it is.
