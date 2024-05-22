There are a few prerequisites to getting the most out of this WiKi:

In general:
* You need to be using Linux, because the toolkit doesn't yet support other platforms.
* You need to install Faust on your Linux system, as well as standard C++ build tools.
* You need to install this toolkit on your Linux system (`install-local`)
* And `sox`: you'll need - and will grow to LOVE `sox`! It's almost certainly in your Linux distro packages.

You _could_ stop there - this will be an interesting exercise in Faust-building anyway - but the
real point is to get you familiar with how to get your Faust stuff onto the Chaos Stratus pedal.

To do THAT you will need:

* A Chaos Stratus pedal - they aren't cheap, but they are SO worth it!
* Access to the Chaos Stratus Development portal, which will get you the password you need to get into the Stratus (spoiler - the pedal is running Linux!)
* Now take your life and guarantee into your hands and install the toolkit on the Stratus (`install-stratus`). 
  
  _Don't wanna?_ That's OK! If you _really_ read the README you'll see that there is a manual way to get stuff onto the Stratus - I'll cover that here too - so you don't actually _need_ to install the toolkit.

So get all that ready, and we'll get onto the next bit - using Faust to design the effect algorithm!