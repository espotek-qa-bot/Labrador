The Network Analyser measures the frequency response of a circuit: how much it amplifies or attenuates a sine wave at each frequency, and how far it shifts the phase. The older Qt app called this feature _Frequency Response_.

You can use it to find out:

- what type of filter a circuit is (low-pass, high-pass, band-pass and so on)
- the range over which its gain is flat
- its cut-off frequency, and from that the time constant of an RC circuit

> **Use a build that has the 62.5 kHz range.** If your Frequency Range slider ends at 5 kHz, update the app first. The Network Analyser in those builds plots wrong values.

# Wiring

The signal generator drives the circuit. One oscilloscope channel reads the circuit's input and the other reads its output. With the default settings:

| Labrador pin | Connect to |
| --- | --- |
| `SG1-DC` | The circuit's input |
| `OSC1-DC` | The circuit's input as well |
| `OSC2-DC` | The circuit's output |
| `GND` | The circuit's ground |

The [Pinout](Pinout) page shows where these pins are. For a first try, use an RC low-pass filter: a resistor from the input to the output, and a capacitor from the output to ground.

# Measuring

1. Open the Network Analyser. On the desktop layout, use **Tools → Network Analyser**. On the compact touch layout, open **MENU**, then the **Analysis** page, then the **Network Analyser** tab.
2. Check that **Stimulus Generator**, **Reference (Input) Channel** and **Response (Output) Channel** match your wiring.
3. Set the **Frequency Range**, anywhere from 1 Hz to 62.5 kHz.
4. Press **Acquire**. The button shows how long the sweep should take: about 54 seconds for the whole range with 100 points. Low frequencies take the longest.
5. Press **Auto Fit** to scale the plot to the result.
6. Turn on **Phase** to see the phase as well.

![The Network Analyser panel, with the frequency range set to 1 Hz to 62.5 kHz](images/network-analyser-panel.png)

**Export Magnitude** and **Export Phase** copy the results to the clipboard or save them as a CSV file. **Advanced Options** has the vertical units (dB or linear), the number of points, and logarithmic or linear spacing between them.

# How it works

1. The generator is silent for half a second, then plays a 1 kHz tone for half a second. The app uses this to time how long samples take to arrive from the board.
2. For each frequency, the generator plays a sine wave from 0 V up to 3 V (up to 2 V below 30 Hz, and up to 1 V below 10 Hz).
3. The app waits for the circuit to settle, then measures the size and the phase of that sine wave on both channels.
4. It compares the output with the input, plots the result, and moves on to the next frequency.

For example, if the input swings by 3 V and the output by 2.5 V, and the output lags by 0.628 radians:

- Gain: 20 × log10(2.5 / 3) = −1.58 dB
- Phase: −0.628 rad, which is −0.628 × 180 / π = −36°

**The app shows phase in radians.** Multiply by 180 / π (about 57.3) to get degrees. A negative phase means that the output lags the input.

# Accuracy at high frequencies

- **Gain:** the two oscilloscope channels pick up a little of each other's signal, and more of it as the frequency rises. On one board at 44.5 kHz, OSC2 read about 18 % of the signal on SG1, and OSC1 about 5 % of the signal on SG2. An output much weaker than the input therefore reads too high. To keep this small, use SG2 as the stimulus, OSC2 as the reference and OSC1 as the response.
- **Phase:** the two channels are not sampled at exactly the same moment. At the default sample rate this can shift the phase by up to about 2.4° at 5 kHz and 30° at 62.5 kHz, in either direction.

# If something looks wrong

- **The plot stays empty after a sweep:** the reference channel did not see the generator. Check that the stimulus generator is connected to the reference channel, and that the board is connected.
- **The plot has gaps:** the app leaves out a point when it can't measure it reliably.
