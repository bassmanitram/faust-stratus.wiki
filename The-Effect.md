The effect ... is a 5-band semi-parametric EQ for bass, inspired by the Eden World Traveller Plus WT-400 - i.e. the amp sitting next to me on my desk!

Eden were very helpful in the their doc, describing the parameters of the EQ controls in enough detail to eliminate most guesswork:

* A bass shelf control (low shelf) with its knee at about 30hz, and a boost/cut range between -15db and +15db
* Three pairs of knobs for three bands of parametric EQ: a frequency control between a minimum and maximum level, and a boost/cut range between -15db and +15db. The "Q" factor is a constant 1 octave 
  * Lows - 30hz to 300 hz, centered at 165hz
  * Mids - 200hz to 2Khz, centered at 1.1Khz
  * His  - 1.2Khz to 12Khz, centered at 6.6Khz
* A treble shelf control (hi shelf) with its knee at about 2Khz, and a boost/cut range between -15db and +15db

There is also an "Enhance" control - we aren't gonna try and model that here!

## The DSP Code
Without further ado, here is the code

```
// Stratus declares
declare stratusId "55631e3a-94f7-42f8-8204-f5c6c11c4a21";
declare version "0.1.0";
declare filename "semiparambasseq.dsp";
declare name "semiparambasseq";

// The ubiquitous import
import("stdfaust.lib");

// Slider (Knob) functions when this has its own UI
live_eq_slider(O,L,C,H)  = hslider("[%O]Freq[style:knob][stratus:%O]",C,L,H,0.1) : si.smooth(0.997);
live_level(O) = hslider("[%O]Gain[style:knob][stratus:%O]", 0, -15, 15, 1) : si.smooth(0.997);
live_blend(O) = hslider("[%O]Blend[style:knob][stratus:%O]", 0.5, 0, 1, 0.01) : si.smooth(0.997);

// Slider (Knob) functions while we use the 9KNOB test effect UI
knob9_eq_slider(O,L,C,H) = hslider("[%O]Freq[style:knob][stratus:%O]",5,0,10,0.1) : *((C-L)/5) : +(L) : si.smooth(0.997);
knob9_level(O) = hslider("[%O]Gain[style:knob][stratus:%O]", 5,0,10,0.1) : -(5) : *(3): si.smooth(0.997);
knob9_blend(O) = hslider("[%O]Blend[style:knob][stratus:%O]", 5,0,10,0.1)  : *(0.1) : si.smooth(0.997);

// Which of the above we actually want to use at the moment
eq_slider(O,L,C,H) = knob9_eq_slider(O,L,C,H);
level(O) = knob9_level(O);
blend = knob9_blend(8);

// The individual filters with correct Stratus ordering:
//
//   0: LOW Freq     1: MID Freq        2: HI Freq
//   3: LOW Level    4: MID Level       5: HI Level
//   6: Bass Shelf   7: Treble Shelf    8: Blend
//
// (and some Faust UI orgaization)
//
lows =   hgroup("[11]Low",    fi.peak_eq_cq(level(3),eq_slider(0,30,165,300),1));
mids =   hgroup("[12]Mid",    fi.peak_eq_cq(level(4),eq_slider(1,200,1100,2000),1));
high =   hgroup("[13]High",   fi.peak_eq_cq(level(5),eq_slider(2,1200,6600,12000),1));
bass =   hgroup("[10]Bass",   fi.lowshelf( 1, level(6), 30));
treble = hgroup("[14]Treble", fi.highshelf(1, level(7), 2000));

// A bit of consolidation (and more Faust UI organization)
EQ = hgroup("Eden WT-400", bass : lows : mids : high : treble);

// Finally, the process
process = _ <: (EQ : *(blend)), *(1 - blend) :> _;
```

Firstly just paste that into [the online IDE](https://faustide.grame.fr/) and play away!

## Explanation
So first off a disclaimer - this is likely NOT the ideal implementation of the Eden EQ. That would take a lot of proper modelling and is frankly WAY outside of my current skill set.

Instead this is a "how would I get a basic emulation of the Eden EQ ergonomics using Faust and Stratus" - which turned out to be pretty straightforward!

We'll get the guts out of the way first:

* The three semi-parametric EQs have a direct [simple library function delivered with Faust](https://faustlibraries.grame.fr/libs/filters/#fipeak_eq_cq)
* As do the two shelf filters: [low](https://faustlibraries.grame.fr/libs/filters/#filow_shelf) and [high](https://faustlibraries.grame.fr/libs/filters/#fihigh_shelf)

So, frankly, that's all I'm saying about those!

The REST of the code is structured as-is for the following features:

* Sliders in order to provide user controls for shelf filter levels and PEQ center frequencies and levels
* Functions to create those rather than having to repeat large blocks of code (DRY!)
* Two _sets_ of those functions - one for when we go live, the other catering for the 9Knob constraints
* A way to easily choose which set to use
* Metadata to make sure that we link the Faust code with the Stratus UI correctly
* Some pretty-fying of the Faust IDE UI to make it look nice, and be easy to interact with while testing in the IDE
* And, finally, wiring together the various parts to produce the DSP pipeline that implements the EQ

We'll cover each of those in the following sections.