# programmable-guitar-pedal

A programmable acoustic guitar pedal that doubles as a wireless instrument recording device.

### What does it do?

This project allows you to test infinite different effects on your acoustic or electric without having to pay huge prices for expensive guitar pedals. Simply plug your guitar in as you would with any other guitar pedal, and access different effects and plugins via the built-in Raspberry Pi Pico's web interface. (Note firmware is currently incomplete, to be finished in build-week once I have parts to test code on).

### What's in this repo?

All the KiCad project files used to build this project!

You can access the KiCad project files [here](https://kicanvas.org/?repo=https://github.com/he1ias/programmable-guitar-pedal/blob/main/KiCad%20Files/).

Firmware that runs the audio processing will also be hosted in this repo, however is not yet complete (I will finish it in build week). For now, basic guitar effects are in the `FX` folder and a debugging voltmeter web application can be found in 'Voltmeter'.

### What firmware will be in the completed device?

The firmware isn't complete yet, however, once it is finished, it will:

- provide real time digital signal processing (DSP) to alter the input audio to a line-level output audio signal, which should work both with guitar amplifiers
- allow the user to access a locally hosted webpage, where a GUI lets them experiment with different sounds and tones.
- allow the user to change guitar effects and volume with built in knobs
- allow high-fidelity recording of guitar audio, which will be sent over BLE

### How was it built?

I started by making a prototype amplifier using breadboards & transistors:

![A breadboard prototype](https://raw.githubusercontent.com/he1ias/programmable-guitar-pedal/refs/heads/main/Prototype.jpeg)

I then developed the schematic using KiCad:

![schematic](https://raw.githubusercontent.com/he1ias/programmable-guitar-pedal/refs/heads/main/Schematic.jpeg)

...and the PCB!

![PCB](https://raw.githubusercontent.com/he1ias/programmable-guitar-pedal/refs/heads/main/PCB.jpeg)

Disclosure: footprints for the DAC, charger IC, and Pico 2 were created using Claude as the footprints couldn't be found readily online. In future, I should only use components with footprints readily available online.

![3D](https://raw.githubusercontent.com/he1ias/programmable-guitar-pedal/refs/heads/main/3D.jpeg)

### How do I build it?

You can find the bill of materials in `bom.md` and `bom.csv`, I've also attached it below. KiCad project & gerber output files can also be found in this repository, as well as `.step` and `.stl` files ready to print the 3D guitar pedal case model.

| Item                     | Qty | Supplier         | Cost/item | Total Cost | Link |
|--------------------------|----:|------------------|----------:|-----------:|------|
| Potentiometers (w. Knobs) | 2  | LCSC             | $0.57     | $1.14      | https://www.lcsc.com/product-detail/C470717.html |
| Precision potentiometers  | 5  | LCSC             | $0.16     | $0.80      | https://www.lcsc.com/product-detail/C118945.html |
| Op-amp                    | 1  | LCSC             | $1.11     | $1.11      | https://www.lcsc.com/product-detail/C640394.html |
| 1/4" guitar jacks         | 2  | LCSC             | $0.50     | $1.00      | https://www.lcsc.com/product-detail/C41409495.html |
| JLCPCB                   | 1  | JLC              | $4.00     | $4.00      | https://jlcpcb.com/ |
| Raspberry Pi Pico 2WH    | 1  | Core electronics | $10.01    | $10.01     | https://core-electronics.com.au/raspberry-pi-pico-2-wh-with-headers.html |
| DAC                      | 1  | Core electronics | $5.64     | $5.64      | https://core-electronics.com.au/adafruit-pcm5100-i2s-dac-line-level-output-100db-snr.html |
| 20pin Female headers     | 2  | Core electronics | $0.25     | $0.50      | https://core-electronics.com.au/0-100-2-54-mm-female-header-1x20-pin-straight.html |
| 1uF Capacitor            | 5  | LCSC             | $0.13     | $0.65      | https://www.lcsc.com/product-detail/C22391164.html |
| 1k Resistor (100 pack)   | 1  | LCSC             | $0.39     | $0.39      | https://www.lcsc.com/product-detail/C2894660.html |
| 10k Resistor (100 pack)  | 1  | LCSC             | $0.39     | $0.39      | https://www.lcsc.com/product-detail/C2894649.html |
| 1M Resistor (100 pack)   | 1  | LCSC             | $0.87     | $0.87      | https://www.lcsc.com/product-detail/C2903250.html |

Total cost w/o shipping ~$26.50 USD.
