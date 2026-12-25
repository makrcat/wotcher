

## wotcher
wotcher is a digital raise-to-wake LED watch, with 72 LEDs. It uses something called charlieplexing to make all the lights glow at once. 

## circuit design
Charlieplexing is a method to limit current & control many LED's with only a couple of microcontroller pins, by switching between LEDs really fast so it looks like they're always on, due to the phenomenon of persistence of vision.

- My project uses a charlieplexing chip (IS31FL3731-QF) to drive the LEDs.

- The clock chip (DS3231MZ+) is necessary here because the ATtiny's internal RC oscillator clock is terrible at time keeping. The clock chip only drifts like 2 seconds a year! So that's cool.

- I'm also including an accelerometer (LIS2DW12) so that it's raise-to-wake, like those Apple watches. 


The datasheets are in the references folder.

## features

I'm going to use embedded c++ to code this later, when I get my breadboard components. 