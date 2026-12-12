# TI-ADC Spectrum Analyzer

**[Open the analyzer](https://synalog.github.io/ti-adc-spectrum-analyzer/)** · [Offline HTML](./ti-adc-spectrum-analyzer.html) · [Releases](https://github.com/Synalog/ti-adc-spectrum-analyzer/releases) · [简体中文](./README.zh-CN.md)

A browser-based simulator for **time-interleaved, pipelined, and pipeline-SAR ADCs**. Trace a sampled sine wave through each conversion stage and examine the FFT of the reconstructed output codes. Change one channel’s timing or one stage’s bandwidth, then compare the output spectrum with the residue curves and settling waveforms inside the pipeline.

[![Two simulated examples. A 1 ps channel skew creates an image at 749.817 MHz. A 200 ps shift in the acquisition window changes the sampled gain of MDAC 1 from 3.8271 to 3.9925.](./ti-adc-preview.png)](https://synalog.github.io/ti-adc-spectrum-analyzer/)

The entire analyzer runs locally in **one HTML file**. For offline use, open [ti-adc-spectrum-analyzer.html](./ti-adc-spectrum-analyzer.html) on GitHub, click **Download raw file**, and open the saved file in your browser. Use **Language** to switch between English and Simplified Chinese.

## What you can explore

| Design question | Controls and measurements |
| --- | --- |
| Where does a spur come from? | Simulate 1–16 channels. Vary clock jitter, channel skew, gain, offset, and bandwidth mismatch. Compare the predicted image frequency with the largest spur in the FFT. |
| How should the pipeline be partitioned? | Configure up to 10 MDAC stages. Mix Flash and SAR sub-ADCs, set resolution and redundancy per stage, and inspect the digital weights and pipeline timing. |
| What changes a SAR decision? | Adjust CDAC weights, unit-capacitor mismatch, comparator input capacitance, and decision time. Probe the top-plate voltages as each bit switches. |
| Does the residue settle in time? | Compare flip-around, charge-redistribution, and open-loop amplifiers. Inspect how gain error, finite bandwidth, slew rate, parasitics, and cubic nonlinearity affect the sample captured by the next stage. |
| What limits resolution? | Compare stage-by-stage input-referred kT/C noise, the output spectrum, ideal DAC reconstruction, and static INL/DNL. Export a 0–1000 fs front-end jitter sweep to CSV. |

## Two experiments to try

Use **Reset** in **Parameter overview** before each experiment. The two channels sample at **1.25 GS/s each** for a total of **2.5 GS/s**. Each of the five multiplying DAC (MDAC) stages uses a 3-bit Flash sub-ADC with one bit of redundancy. A 4-bit Flash quantizer completes the conversion, giving `5 × (3 − 1) + 4 = 14 bits`.

### 1. Find the image of a 500 MHz tone

Expand **Front-end timing** and set **Channel skew** to **1000 fs**. Leave random jitter at zero. A spur appears at **749.817 MHz**. Reduce the skew to **500 fs** and watch the spur drop by about 6 dB without moving.

| Channel skew | SNDR | SFDR | ENOB |
| ---: | ---: | ---: | ---: |
| 0 fs | 86.02 dB | 110.09 dBc | 14.00 bits |
| 500 fs | 62.08 dB | 62.10 dBc | 10.02 bits |
| 1000 fs | 56.07 dB | 56.07 dBc | 9.02 bits |

Why 749.817 MHz? The 8192-point FFT uses a coherent tone of **500.183 MHz**. With two channels, the timing image falls at half the total sample rate minus the actual tone frequency, so `1250 − 500.183 = 749.817 MHz`.

### 2. Move the sampling window without changing its width

1. In **Sub-ADC resolution and timing**, change only **MDAC 2** to **SAR**.
2. Open **Interstage amplifier errors and nonlinearity** and set **GBW** to **10 GHz** in the **MDAC 1** row. Leave the global setting unchanged.
3. Return to the timing table. Switch **Previous amp alignment** for MDAC 2 between **Start** and **End**. Compare the waveforms under **CDAC and amplifier settling by stage**.

| Alignment | MDAC 2 acquisition window¹ | Sampled gain of MDAC 1 | SNDR |
| --- | ---: | ---: | ---: |
| Start | 0–200 ps | 3.8271 V/V | 47.20 dB |
| End | 200–400 ps | 3.9925 V/V | 74.21 dB |

¹ Time is measured from the start of amplification in MDAC 1.

Both windows last 200 ps. Moving the hold edge gives the amplifier another 200 ps to approach its target gain of 4 V/V. The downstream quantizer uses the residue at that edge.

## Reading the results

- The **SNR, SNDR, SFDR, and ENOB** readouts at the top use the FFT of the output codes. The smaller readouts beside the front-end controls isolate one error at a time.
- The **INL/DNL** sweep excludes jitter, skew, and random noise. Above 14 bits, the full-range view groups adjacent codes. Select **Individual codes** to inspect DNL one code at a time.
- The simulator uses a synthesized sine wave and behavioral circuit models. Open **Model guide** for equations, FFT bin selection, and model limitations.

## Feedback and license

[Open an issue](https://github.com/Synalog/ti-adc-spectrum-analyzer/issues) to report a discrepancy or suggest a model improvement. Include the sample rate, coherent input frequency, FFT length, stage settings, and enabled errors so others can reproduce the result.

[MIT License](./LICENSE) · [Synalog](https://github.com/Synalog)
