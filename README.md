# 12AU7 Headphone Amplifier

A hybrid headphone amplifier: a 12AU7 valve preamp driving a MOSFET output stage. It's based on the Bravo Audio V2 and fixes that design's weak spots.

> [!NOTE]
> This is probably the cheapest way to get into vacuum tube amplification.

## Contents

- [Background](#background)
- [Improvements over the original](#improvements-over-the-original)
- [Build photos](#build-photos)
- [Valve choice](#valve-choice)
- [Bill of materials](#bill-of-materials)
- [Design breakdown](#design-breakdown)
- [Status](#status)
- [Changelog](#changelog)
- [Future ideas](#future-ideas)
- [License](#license)

## Background

I used a Bravo Audio V2 on and off for about ten years. The build quality is bad, and it's a miracle it lasted that long given the repairs, modifications and heavy use. When I went to buy a replacement, they had disappeared from the internet. So I built my own and improved it along the way.

From around 2013, the Bravo was the cheapest real vacuum tube headphone amp you could buy, at roughly £60. Plenty of the cheap Chinese valve amps from that era were trash, and some didn't even use the valve in the signal path. This one was a curiosity and a gateway to better tube gear, and it earned some genuine praise.

Many of the more invested audio geeks will say it sounds bad. That's unfair. It sounds good. Better equipment existing doesn't move the threshold of what sounds good; it only moves the threshold people use to justify spending more. With a few small modifications, it could compete with amplifiers four times the price.

So this project carries on the legacy of an absolute entry-level valve headphone amp. Even with high-quality parts, it doesn't cost much more than the original did.

<img width="250" height="250" alt="Original Bravo Audio V2" src="https://github.com/user-attachments/assets/c1d209f5-68a5-414f-99ce-dcc6da6afa05" />

## Improvements over the original

The board is designed to use the power supply from the original unit. The changes are:

- Better quality output MOSFETs
- Better quality current regulators
- Input capacitors changed to a better value (2.2µF) and type (film)
- Useless bridge between the valve heaters removed
- Larger regulator heatsink
- Adjustable anode bias, with test points
- Low-value output resistor for lower output impedance
- The awful blue LED removed

## Build photos

### New prototype

<img width="600" alt="Headphone_Amp_12AU7_Tube2" src="https://github.com/user-attachments/assets/8555529c-3ddb-4ff8-aa05-126a7ec06ce4" />

### Mine

<img width="600" height="337" alt="bravoamp1" src="https://github.com/user-attachments/assets/95cabd18-5718-4c8b-8a1c-f8a8cefc1afa" />

### Cryptoid's

<img width="400" height="533" alt="bravocrypt" src="https://github.com/user-attachments/assets/079acbfe-9893-4eda-9bfa-731c23b936f5" />
<img width="400" height="533" alt="bravocrypt2" src="https://github.com/user-attachments/assets/67d61f1c-0da4-4876-99f8-4d200223f78c" />

## Valve choice

Valve choice is what this amp is all about, and the differences in sound between valves are huge. The stock Chinese valve wasn't great (which has since died), so swapping it is a solid upgrade. Don't write off cheap valves, though. They can give some interesting sounds, and different genres suit different valves.

| Valve | Character |
|---|---|
| **Philips 5963** | Probably the worst I've heard. I've now been able to test it with a solid plate voltage, my opinion has changed, marginally. The stereo sound is there now, the soundstage is minimal. The whole sound is dark and flat, that nice top end sparkle is not there. It's so cheap it's still worth getting one to play with. Sounds fun with electronic music.  |
| **RCA 5963 (grey plate)** | Warm, with a much more open sound and the magic you want from a tube amp. It has the most airy, open soundstage I've heard from headphones, and new details come through naturally. It loses some low end, so it suits slower, detailed music. I've listened to Ethel Cain on it lately for adding a huge airy sparkle to the guitars and keys. Excellent choice for the money. |
| **Brimar 12AU7** | Where it's at, and my long-term choice. It's a little less detailed than the other two but not muffled. It smooths the midrange without pushing it back and gives the low end a butter-smooth clarity and a boost over the RCA. The whole sound has a warm tone. It's great with rock and metal: brittle guitars lose their edge and meld into a thick soup without losing the individual details. General good all around for most genres. |
| **Mullard 12AU7** | This tube works just fine, it does not like the anode voltage being down at 11v. Similar to the Brimar, it's the smoothest here. It's got a nice big bass. General warm character. The highs are tamed and soft. Generally relaxed and pleasing. It's a very coloured sound. I like a little less warmth personally. I'd still rate this 2nd after the Brimar due to the darker top end (my personal taste). It's worth the money but it's easy to over pay. This is one was a gamble as used untested. |
| **Mazda 12AU7** | Intimate vocals, guitar and snare details pop through the mix, tight detailed bass, crisp highs. Mid bass is muddy. Grunge & post punk sound great here, for ambient music it's missing the wider soundstage and airiness. It has its place, I like it and it's way better than the Philips. This one is also worth the money. Generally warm and crunchy. |
| **Mullard 12AT7** | Amazing sound. Pure colour, big, wide and airy. Its an insane compressed syrup sound, dynamics out the window. Highly recommend to have this, but not as your only tube. It trades fine detail and accuracy for a full, thick, non-fatiguing sound. When pushed hard, it clips so softly. The loud sounds stop getting louder and the quieter sound catch up. Technically awful, off the scale for fun. Metal music is great fun here. Suggest high impedance cans to crank up the volume and saturate the tube. |
| **Westinghouse 5814A** | Amazing tube. Almost perfect. Mid bass is thick, punchy and detailed. Bass and snare drums have real impact without being shrill. The sound stage is wide, deep and tall. Instrument separation is excellent, everything is split apart while still being cohesive. Highs are subtle and soft, yet clear and good detail. Male vocals are full bodied & big. Every sound has a certain magic to it, I can only describe it as a fuzzy outline, a silver outline, a sparkle. The level of detail is better than anything I've heard before. The one complaint I have is that it's a little dark sounding, I like a bit more high end. My new favorite. |
| **General Electric 12AT7** | On its way |

Other types that should work, though I haven't tested them: 6189, 12AX7, 12U7 & 5814.

Alternative tubes require different feedback resistors based on their gain (I have yet to test what works best). Various tube gains:

| Tube | Gain |
| ---- | ---- |
| 12U7 | 20 |
| 12AU7 | 17 |
| 12AT7 | 60 |
| 12AX7 | 100 |
| 5963 | 21 |
| 5814 | 17 |
| 6189 | 17 |

## Bill of materials

| Part | Qty |
|---|---|
| DC jack DCJ200-10-A-K1-K | 1 |
| AliExpress heatsink 25×23×16 TO-220 | 4 |
| RCA jack 36-901-ND | 2 |
| AliExpress 9-pin valve socket | 1 |
| Neutrik 1/4" PCB jack NMJ6HFD2 | 1 |
| MOSFET: IRL510 / IRL530 / IRF510 / IRF530 / IRF630 | 2 |
| LM317A | 2 |
| 12AU7 / ECC82 | 1 |
| Red strawhat LED | 1 |
| ALPS RK097 10K pot | 1 |
| 2N3906 PNP transistor | 2 |
| Resistor 47K | 2 |
| Resistor 24K | 2 |
| Resistor 10K | 1 |
| Resistor 3K | 4 |
| Resistor 220R | 2 |
| Resistor 7R5 | 2 |
| Electrolytic capacitor 6800µF 35V | 1 |
| Electrolytic capacitor 2200µF 35V | 2 |
| Film capacitor 2.2µF 50V | 2 |
| Ceramic capacitor 100nF | 2 |

![Footprint notes](https://github.com/sillyhatday/12AU7-Headphone-Amplifier/assets/65309612/7611e690-aa84-47bd-85c4-8689cdeca6ff)

> [!TIP]
> **MOSFET choice:** Use whichever you like, but the IRL series are the best. Avoid the IRF630 unless you like a slow roll-off above 10kHz, because its input capacitance is brutal. It's also the cheapest, so you might like the sound. Feel free to experiment.

## Design breakdown

### Anode bias

A major flaw in the original was a poorly calculated (or never calculated) bias on the 12AU7 anode. I didn't measure the original amp, but I measured a prototype of this board built with the same part values.

**How it works:** The 12AU7 needs a constant current through its anode, so each channel has a 2N3906 PNP transistor set up as a constant current source. The current is only a few hundred µA. Running from 24V, the valve is far outside its optimal operating point anyway, so I haven't looked into the ideal current yet.

The input signal on the grid tries to change the current through the valve. The current source fights back by adjusting the anode voltage to keep the current constant, and that changing anode voltage drives the MOSFET stage.

**Setting it:** The aim is for 17.5-18v. This is a loose suggestion as higher or lower voltages change the sound, it forces the tube to behave differently on these low voltages. On all amps it is not a value to be moved, but here it doesn't damage anything. Higher voltages moves heat losses onto the regulators and removes some from the MOSFETs.

Measuring current directly is awkward, so measure voltage instead. With the amp idling, measure across:

- **TP1 to TP3** (one channel)
- **TP2 to TP3** (the other channel)

The reading varies with the valve, but most are similar.

> [!WARNING]
> The adjustment range is larger than needed. Short periods at the extremes won't cause damage, but I can't guarantee you won't boil your 12AU7 and output MOSFETs.

### Output impedance

I experimented with this blind, and it makes a big difference. The short answer is to make it as low as possible and forget about it. There's plenty written elsewhere on output impedance. In short, higher output impedance changes your headphones' character, usually for the worse.

The original used a 47R output resistor, which makes zero sense. Any 32Ω headphones sound like trash on it, and you need at least 376Ω headphones to reach the sweet spot. The only reason I can see that this was put in is,  with a low-value resistance or none at all, with sensitive headphones the idle hiss is unbearable. I think the 47R was there to hide it. I left this resistor in so you can experiment with it to reduce hiss at the cost of sound quality.

### Input capacitors

**Value:** The original 1µF was decent but caused a roll-off in the sub-bass. Because the upper bass sits in the region where that filter acts, it also caused phasing issues. 2.2µF moves the filter lower and well out of the way. No more sub bass cutoff or phasing problems.

**Type:** The original used electrolytics. The input has no DC bias on either side, so an AC signal reverse-biases them. That's within tolerance but not how they're meant to be used. Film capacitors are the right type here, and the bass should be cleaner for it.

**Do you need them?** Not if your source has no DC offset on its output. Any DC getting through will hurt the sound and can throw the valve into runaway.

## Status

### To do

- [ ] Add a negative feedback resistor to reduce gain
- [ ] Add select-able gain switch for tube swapping or different audio sources
- [ ] Fix the bloody pot rotation direction to be standard
- [ ] Add an RC filter on the current source supply for a cleaner supply
- [ ] Route large ground currents directly to the supply capacitor on their own traces
- [ ] Add a capacitor across the LED to shunt noise to ground

## Changelog

### V1.4

- **Major fix:** The LM317 regulator pinout was mismatched. It was wired backwards and acting as a diode, tying the plate voltage to the heater voltage through an internal diode.
- Changed the bias resistor to bring the heater regulation voltage down from 7.2V to roughly 6.3V.

### V1.2

- Added anode bias adjustment pots, with limiting resistors and test points for easier setup.
- Added 3.5mm input and output jacks for extra flexibility.
- Changed the valve socket footprint to fit the socket better.
- Changed the heatsink footprint to actually fit the heatsink. The supplied diagrams weren't even close to reality.
- Changed the input capacitors to a more suitable type. It may improve sound quality, or it may not.
- Removed one 100nF filter capacitor. The remaining one is a token gesture.
- Changed the output resistor to a low value for better impedance matching.

### V1.1

- Corrected the capacitor silkscreen orientation. The wrong schematic symbols made the footprints totally random.
- Fixed the volume pot wiring, which was wired weird. I could have caught it but didn't, and the schematic symbol isn't very clear, honestly.
- Moved the volume pot slightly.
- Moved the TO-220 packages slightly closer to their heatsinks.
- Fixed the backwards headphone output footprint. That was impossible to know without the part in hand.
- Swapped the input caps so left is on the left and right is on the right. It makes no difference electrically; I just like it that way.
- Added L and R markings to the input jack footprint, for non-colour-coded jacks or to show which colour goes where.

## Future ideas

- **USB-C power:** The amp needs 24V, but USB-C PD tops out at 20V on standard profiles, I think. A cheap USB-C trigger module would be a very nice addition if it can work.
- **Better power filtering:** Add a choke or inductor. I need to learn more about the effects and how to calculate it.
- **Bigger heatsinks everywhere:** The stock ones run very hot and are a burn hazard, though reliability hasn't suffered.
- **Better layout:** Keep each channel separated, and keep the input and output paths apart.
- **Input gain switch:** For example, a selectable resistor on the volume pot. As it is, 45° of rotation from zero blows your ears out.
- **Higher supply voltage:** Probably the hardest change. Going to 48V would likely need four times the MOSFETs and different current regulation, making the board much bigger. It might not even sound better.
- **Balanced output:** Is a true balanced headphone output possible with this design? IDK, I'm just a smol boi.

## License

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/). You may copy, redistribute, remix, transform and build on the material for any purpose, even commercially, as long as you give appropriate credit, link to the license, indicate any changes and share your contributions under the same license.
