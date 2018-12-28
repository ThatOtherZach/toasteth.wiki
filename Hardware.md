## Hardware Requirements
* Raspberry Pi Model 2 B+
* Relay Module
* Extension Cord
* GPIO Connection Wires

## Raspberry Pi
The Model 2 B+ is admirably overpowered, however the board does supply a lot of the required functionality out of the box compared to any other boards in the Pi family. that being said, if you would like to choose another board keep in mind you'll need a wifi or Ethernet connection as well as the GPIO output pins. The board should also be able to run Node.js and have at least 1GB RAM and storage space. Other than that, the rest is window dressing as the script itself is very basic and since we're using [Infura](https://infura.io/) as our connection to the Ethereum network, there is no need to run an Ethereum node locally.

## Choosing a Relay Module & Toaster
Depending on the toaster you have or intend on purchasing you will need a relay module that is able to handle the load being passed through it. North American household current is around 15 amps at 120 volts, which at full draw gives us something like 1800 Watts. That means that your toaster of choice cannot exceed 1800 Watts or you'll trip your circuit breaker. Thankfully most toasters come in at around 800 Watts, which means you can expect at most 6.6 amps with 120 volts. You can [use this handy calculator](https://www.supercircuits.com/resources/tools/volts-watts-amps-converter) for figuring these numbers out.

Knowing that our toaster will draw 6.6 amps at 120 volts, we'll need a relay module that is rated above that to make sure that when the toaster is in operation the relay module doesn't seize up or fail to activate. Therefore, A relay module rated for 10 amps at 120 volts will suit our requirements just fine. Relay modules come in all shapes and sizes, its recommended that you use a mechanical rather than a semiconductor module as the mechanical ones tend to be more reliable.

Using the right relay module is key since you will be using live current in this project. Please do the math and if yo can't do the math, find someone who can. No amount of blockchain toast is worth endangering yourself or damaging your equipment.

## Wiring
The Raspberry Pi will require a power source via USB, do not connect the power until the following connections are made:

* Signal pin on relay module to GPIO pin (specified in script).
* Ground pin on relay module to GND GPIO pin.
* VCC pin on relay module to +5VDC GPIO pin.

The relay module will likely have two screw or four screw terminals. Determine which one is the NC (Normally Closed) and NO (Normally Open). Using wire cutters, split open the extension core and cut one of the three wires (White or Black normally). Do not use the exposed copper wire, this is the ground wire. Screw the cut wires into the relay module, make sure the connection is tight and the wires are sitting comfortably without any external stress.

## Turning Everything On
You may now power on the Raspberry Pi. Once powered on, plug in the extension cord and toaster. If there aren't any sparks or small fires, your job is done. Do not touch any of the GPIO pins or wires connected to the relay module or the Pi while the circuits have power. To turn off, unplug the toaster first then shutdown or unplug the Pi.

  