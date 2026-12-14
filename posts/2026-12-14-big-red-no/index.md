---
title: "Big Red No: A Button That Says No (and Sometimes Yes)"
---

A friend of my son Austin's at school got a big red button for his birthday that says "no" in a bunch of funny ways.  Austin thought it was hilarious, and then immediately decided he needed to make a better one with funnier "no" sounds so he could one-up his friend.  They're good buddies but also pretty competitive with each other.  So that became our weekend project: [Big Red No](https://github.com/bradymholt/big-red-no).

<img src="button.jpg" alt="The finished button, glowing red in its black 3D-printed case" width="320">

Every press plays a random sound.  It starts out saying "no" in a dozen different ways (Darth Vader, Mario, Ace Ventura, and a lot more).  Austin picked every sound, helped with the soldering, and came up with a secret "yes" mode.

Here it is in action:

<iframe width="315" height="560" src="https://www.youtube.com/embed/KX3SjuxZwEo" frameborder="0" allowfullscreen></iframe>

## The hardware

The parts are pretty simple:

- An ESP8266 D1 mini microcontroller (one I'd had in a drawer for years)
- A MAX98357A I2S amplifier and a small 3 W speaker
- A massive 100 mm arcade button with a built-in LED
- A 3 × AA battery holder and a small toggle switch to turn it on and off
- A 3D-printed case from [Thingiverse](https://www.thingiverse.com/thing:2831058)

I wanted to put everything in a plain black rectangular box, but Austin wanted to keep it circular and already had a design in mind.  He won that one, and it looks a lot better for it.

![Wiring diagram](wiring.svg)

The button's light is wired straight to the battery so it glows whenever the power is on.  The D1 mini only has one GND pin, so the code holds pin 5 LOW and uses it as a ground for the button.  WiFi isn't needed at all, so the code turns the radio off, which makes the batteries last a lot longer.

## Modes

Quick taps on the button switch between modes:

| Quick taps | What happens |
|---|---|
| 1 | Plays a random sound from the current mode |
| 2 | Switches between no mode and fun mode |
| 3 | Nothing |
| 4 | Switches to yes mode |

No mode has 12 different "no" sounds, fun mode has 9 meme sounds (the FBI, the "huh" cat, a sad trombone, Roblox "oof"), and yes mode has just a couple "yes" sounds.  The secret four-tap yes mode was Austin's idea.  A short chime of rising or falling beeps tells you which mode you just switched to, and it never plays the same sound twice in a row.

Three taps intentionally do nothing.  When you're excitedly mashing a big red button, it's easy to tap one too many times when you meant two, or one too few when you meant four, and it's better to do nothing than to land in the wrong mode.

## Fitting the sounds

There's no SD card, so all of the sounds are baked right into the program.  The D1 mini only has room for about 47 seconds of audio, so a small Python script takes care of squeezing them in.  It uses ffmpeg to trim the silence from the start of each clip, even out the loudness so nothing is way louder than anything else, and store each one as 8-bit [mu-law](https://en.wikipedia.org/wiki/%CE%9C-law_algorithm) at 16 kHz.  Mu-law packs each sample into a single byte, the way old telephone systems did, which works out to about 16 KB per second of sound.  The script writes everything out to a header file the Arduino sketch includes, and it stops with an error if the sounds won't fit.

## Build your own

The code, the full parts list with links, the wiring details, and the instructions for adding your own sounds are all on [GitHub](https://github.com/bradymholt/big-red-no).
