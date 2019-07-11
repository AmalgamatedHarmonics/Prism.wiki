Rainbow is a port of the 4ms' Spectral Multiband Resonator module to the VCV system.

Rainbow follows the function of original module as closely as possible, so the original and very detailed manual from 4ms is a excellent starting point ([find it here](http://4mscompany.com/SMR/manual/SMR-manual-1.1.1.pdf)).

4ms distribute the firmware and schematics under an open source license; this is a port of the v5 firmware. Since the firmware is working outside the natural environment there will be some behavioural differences. In brief, any bugs or sonic nastiness are the fault of the port not the original module.

Some notes:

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

An active **Channel Q Override** switch selects the per-channel Q value. When it is off, the global Q value is used for than channel.

Note that this is different from how the level are calculated!






