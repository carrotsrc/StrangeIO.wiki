The MIDI selection in StrangeIO is very primitive at the moment. To get the device ID for a MIDI controller to be used in the configuration, you can use the command:

    amidi -l
    Dir Device    Name
    IO  hw:2,0,0  Launch Control XL MIDI 1

Here we use the device ID `hw:2,0,0` in the configuration. We can then select it in the `midi` section, under the device's `port` property:

	"midi" : {
		"LaunchControl" : {
			"port" : "hw:2,0,0"
		}
	}

If the controller is successfully detected, StrangeIO will display:

    Midi [LaunchControl]: Started
