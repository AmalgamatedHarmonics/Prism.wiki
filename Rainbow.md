Rainbow is a port of the 4ms' Spectral Multiband Resonator module to the VCV system.

Rainbow follows the function of original module as closely as possible, so the original and very detailed manual from 4ms is a excellent starting point ([find it here](http://4mscompany.com/SMR/manual/SMR-manual-1.1.1.pdf)).

4ms distribute the firmware and schematics under an open source license; this is a port of the v5 firmware. Since the firmware is working outside the natural environment there will be some behavioural differences. In brief, any bugs or sonic nastiness are the fault of the port not the original module.

# Some notes

## From hardware to software

SMR is a very tactile module, with combinations of button-pressed used to access features or entering different modes. Where possible all features are accessible through dedicated controls.

## Inputs

If no input is provided, the odd and even inputs are normalled to noise, the type of which is selectable from a switch (pink/brown/white).

The EVEN input is normalled to the ODD input, so all channels in the filter bank can driven by just the ODD input.

A pair of input attenuators are provided to help manage levels within the module. Each input has a LED to indicate clipping.

## Outputs

If the RIGHT output is not connected, the output of all channels is sent through the LEFT output.

If both LEFT and RIGHT are connected, the ODD channels are sent through the LEFT output and the EVEN channels through the RIGHT(yes, the faceplate will probably be changed back to the SMR standard name for the outputs)

## The Level controls

There are four level controls which are applied to an channel

* The global level control
* The per-channel slider
* Polyphonic channel 1 on the Level CV. This is applied to all channels.
* Polyphonic channel N+1 on the Level CV. This is applied to channel N.

All these are multiplicative (not offsets), so 0V or 0 will mute that channel, or all channels if applied globally.

## The Q controls

There are two ways to control the Q value for each channel:

* The global Q value
* The per-channel Q value

The global Q value is determined by the sum of the global Q control plus the value on polyphonic channel 1 on the Q CV
The per-channel Q value is the sum of the per-channel Q control plus the value on polyphonic channel N on the Q CV

Note: The **Channel Q Override** toggles between the global and per-channel Q value for a channel. When it is off, the global Q value is used for than channel. 

Note 1: This is different from how the level are calculated!

Note 2: This is somewhat similar to the Q-Lock feature of the original hardware, but with dedicated controls and an additional CV control per channel.

## The LED Ring

The outer LED ring is the filter tuning, the inner ring represents the scale which a filter is currently using.

Clicking on a LED in the outer ring activates frequency blocking for that note within the scale, turning the LED border red.

## The Channel LED clusters

Above the sliders, there is a single LED. When it is green, that channel is (probably) not clipping. When it is red that channel is (probably) clipping.

Below the sliders there are thee LEDs.

* The top LED represents the V/OCT value compared to 0V/C4. Red is below C4, blue is above C4 and gets brighter the further away from middle-C. 
* The bottom-left LED represents the current level of the channel as determined by the level controls described above. 
* The bottom-right LED represents the output of the channel. As the colour gets whiter (desaturated) the closer the channel gets to clipping.

The colour of the bottom LEDs matches the colour of the channel in the outer ring (filter tuning)

## The Compressor

There is a compressor in the original SMR codebase which is not hooked up to anything. It is hooked up in Rainbow in order to tackle the clipping beast; to be honest it currently does not have much of an effect. It will either be remove entirely or replaced with something which works. It might be some use to someone, YMMV.

## Filter types

As in the v5 firmware, there are several selectable filter types available

* MaxQ/One-Pass (1-P)
* MaxQ/Two-Pass (2-P)
* BpRe 

## Bank switching

There are 20 user selectable tunings available. When changing the bank, the new bank is not active until the 'go' button to the right is pressed. The name of the bank will have an asterisk to the right to indicate that it is not yet active.




