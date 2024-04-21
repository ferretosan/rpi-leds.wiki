So, how do you change the pins that are connected to the Python script? Well, it's pretty simple - but you will have to edit some code. There are a few questions that you need to ask when changing the pins.

## How many things do you want to control?

How many things *do* you want to control? Well, that's completely up to you. But, I recommend a maximum of 4, because when *I* tried to go above 4, my Raspberry Pi crashed. Keep in mind how many things that you want to control.

## What pins are they connected to?

You need to know the positive pin for your device. The ground pin should be connected to a GND pin, which we do not need. But, that positive pin - we need it! Once you know your positive pin, you can go to [pinout.xyz](http://pinout.xyz), and find your pin's number.

## What code do I need to edit?

Well, there's a lot of code in my version, but to just turn on a device, you only need 4 lines of code:

`import RPi.GPIO as gpio`

`gpio.setmode(board)`

`gpio.setup(12, gpio.OUT)`

`gpio.output(12, 1)`

In that example, it would turn on a LED connected to GPIO pin number 12. Simple. But then, what if you wanted to turn on number 12 and number 29?

Well, it's actually pretty simple. Just add 2 more lines of code, and done! Have a look:

`import RPi.GPIO as gpio`

`gpio.setmode(board)`

`gpio.setup(12, gpio.OUT)`

`gpio.setup(29, gpio.OUT)`

`gpio.output(12, 1)`

`gpio.output(29, 1)`

There you go. How to use it. But, one last thing. Make sure to quickly paste this into your terminal:

'sudo apt install python3-rpi.gpio'