<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The BCD-to-7-segment decoder is a combinational logic circuit whose primary function is to convert a 4-bit input encoded in BCD (Binary-Coded Decimal) format into seven output signals, each of which individually controls the segments of a 7-segment display.

Each input combination represents a decimal digit from 0 to 9, and the decoder turns the corresponding segments on or off to visually display the desired number. In this way, it allows binary digital information to be transformed into a numerical representation that is easily interpretable by the user.

## How to test

Connect a 4 channels dipswitch with the 4 inputs to voltage (5V) and the other 4 outputs to the inputs of the chip, so you can select which inputs are ON. Connect the chip's outputs to a common cathode 7 segment display following a->O1, b->O2, c->O3, ..., g->O7. 

The operation of the BCD-to-7-segment decoder can be tested by applying the 16 possible input combinations (0000–1111) using the 4 channels dipswitch. For each combination, verify that the display shows the corresponding decimal digit (0–9), in accordance with the circuit’s truth table. The remaining combinations (10–15) are used to verify the behavior of the outputs when presented with invalid BCD inputs.

## External hardware

One 4 channels dipswitch. One Common cathode 7 segment display. 

