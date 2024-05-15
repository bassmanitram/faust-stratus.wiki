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