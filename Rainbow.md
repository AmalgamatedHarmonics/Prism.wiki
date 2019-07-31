Rainbow is a port of the 4ms' Spectral Multiband Resonator module to the VCV system.

Rainbow follows the function of original module as closely as possible, so the original and very detailed manual from 4ms is a excellent starting point ([find it here](http://4mscompany.com/SMR/manual/SMR-manual-1.1.1.pdf)).

4ms distribute the firmware and schematics under an open source license; this is a port of the v5 firmware. Since the firmware is working outside the natural environment there will be some behavioural differences. In brief, any bugs or sonic nastiness are the fault of the port not the original module.

# Some notes

## From hardware to software

SMR is a very tactile module, with combinations of button-pressed used to access features or entering different modes. Where possible all features are accessible through dedicated controls.

# Getting started: Make some noise

* Connect the ODD output to left channel in the Audio module.
* Noise will be sent to all 6 channels. Each channel has a filter that is independently tuned. 
* Use the Q control move between noise and a sine wave. 
* The bottom left LED in the central LED cluster indicates the Q level, it increases in brightness  the Q level increase. The LED colour matches the colour in the outer LED ring on the right.
* Use the WHITE/PINK/BROWN switch to select different noise types.

# Getting started: Notes, spreading and morphing

* The scale is displayed by the outer LED Ring where each channel is assign to a unique note from that scale. Use the ROT CW/CCW or TRIG CW/CCW to step the channels around the ring (through the scale), or the ROT CV.
* Use the SPREAD control to spread the channels around the ring
* Use the MORPH control to apply a slew to the movement of the channels around the ring. This can be useful to reduce popping when moving

# Getting started: Filter types

* There are different filters available, the filter control in the centre bottom selects which filter to use.
* MaxQ/One-Pass (1-P)
* MaxQ/Two-Pass (2-P)
* BpRe 

# Getting started: Triggers as inputs

* Connect the EVEN output to the right channel in the Audio module. The 'odd-numbered' channels will be sent to the left audio channel, and the 'even-numbered' channels to the right output. Use the channel sliders to check this.
* Connect a trigger source to the ODD input. This will excite the filter
* Connect a differently clocked trigger source to the EVEN input. Each side is independent
* If the input is a gate, the filter will be excited at the start and end of the gate
* Attenuators are provided for the inputs.

# Getting started: Levels

* The LEVEL controls attenuates the input into the filter, There is are global and per-channel controls. 
* An indicator is provided to show the current channel level.
* CV inputs are provided which apply an offset to the global or per channel controls. The per-channel CV input is a polyphonic input
* Sharp changes to the Level CV can be smoothed out the CV Slew control at the top right. In the MOR position, the amount of slew is taken from the MORPH control when this position is selected (as the original hardware). In the CON positions, the slew amount is controlled by the related control and can be changed continuously.
* The LED above the sliders will flicker or change to red if the channel outputting a signal outside normal eurorack (10V) standards. 

Summary: The level applied to a channel = (Global Control + Global CV) * (Channel Control + Channel CV)

# Getting started: Scales

* There are 11 scales available. Use the SCL CW/CCW control to select a different scale, or the SCALE CV input. The inner LED ring shows which note set each channel is using.
* With the SCALE ROT switch selected, a channel moves into the 'next' scale when it passes last note in the scale (at the top), rather than wrapping around to the first note in the scale.

# Getting started: Channel Q

* Each channel can have an independently control Q setting.
* Activate the Global/Channel button for the channel to control.
* Set the corresponding Q level in the Channel Q control bank

This is somewhat similar to the Q-Lock feature of the original hardware, but with dedicated controls and an additional CV control per channel.

Reminder: The **Global/Channel Q SELECT** toggles between the global and per-channel Q value for a channel. When it is off, the global Q value is used for than channel. 

# Getting started: Banks

* There are 20 different Banks available, which are set of tunings. 
* Use the control under the LED ring to select the tuning and the button to activate the tuning
* The name of the bank will have an asterisk to the right to indicate that it is not yet active.

# Getting started: V/OCT output

* The V/OCT polyphonic output sends out the 1V/Octave tuning for that channel.
* The top LED in the LED cluster represents the V/OCT value compared to 0V/C4. Red is below C4, blue is above C4 and gets brighter the further away from middle-C. 
* The GLISS/STEP switch controls if a slew is applied to V/OCT output

# Getting started: Envelope output

* The ENVELOPE polyphonic output gives the overall frequency content/output level for that channel. 
* The FAST/SLO/TRIGGER setting control the atttack/decay of envelop
* The PRE/POST control adjusts whether the envelope is output before the LEVEL control is applied, or afterwards
* The bottom right LED in the LED cluster shows the overall channel output level.

# Getting started: Channel selection and locking

* A channel can be locked by the LOCK button above the slider, or through the LOCK CV input
* If a channel is locked, the NUDGE and FREQ controls are ignored for that channel.
* The 1/135 and 6/246 switches control if the NUDGE and FREQ controls and the LOCK CV input are applied to just channel 1 (or 6) or to all odd (or even) channels.

# Getting started: Frequency controls

* The NUDGE control and FREQ input applies an frequency offset to a channel. The maximum NUDGE is a little more than one semi-tone. 
* This is applied dedending according to the LOCK state and the 1/135 and 6/246 switches.

# Getting started: Frequency blocking

* Clicking on a LED in the outer ring activates frequency blocking for that note within the scale and will no longer be available for tuning
* Blocked notes have a red LED border.
* Up to 14 notes can be blocked



