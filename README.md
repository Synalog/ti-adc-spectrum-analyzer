# TI-ADC Spectrum Analyzer

[Open the analyzer](https://synalog.github.io/ti-adc-spectrum-analyzer/) · [简体中文](README.zh-CN.md)

Simulate a time-interleaved analog-to-digital converter in your browser. Change the sampling time, gain, offset, or bandwidth of one channel and see where the resulting spur lands in the output spectrum. Follow the same samples through a configurable pipeline to inspect stage residue, reconstructed waveforms, and converter performance.

The simulator is a single HTML file. For offline use, download [index.html](https://raw.githubusercontent.com/Synalog/ti-adc-spectrum-analyzer/main/index.html) and open the saved file in a modern browser. All calculations run locally. English is the initial interface language, and the language menu also offers Simplified Chinese.

## First experiment · find the timing-skew image

![Simulated spectrum with a 499.88 MHz carrier and a 1000.12 MHz timing-skew image](skew-spectrum.png)

1. Start with two channels, a total sampling rate of **3 GS/s**, and a requested input of **500 MHz**. Choose **8192** FFT points.
2. Turn off **Enable MDAC model** to use the uniform quantizer. Set the resolution to **14 bits**, full scale to **1 Vpp**, and input level to **0 dBFS**. Leave random jitter and other mismatches at zero, with additional white noise off.
3. Enable front-end skew. Read **Output spectrum** at **0 fs**, then change **Channel skew** to **1000 fs** (1 ps). Compare the largest spur and SFDR.

| Channel skew | SNDR | SFDR | What to look for |
| --- | ---: | ---: | --- |
| 0 fs | 86.02 dB | 110.09 dBc | Quantization sets the baseline. |
| 1000 fs | 56.07 dB | 56.08 dBc | The largest spur falls at 1000.12 MHz. |

The simulator selects a coherent tone at 499.87793 MHz. With two channels, the timing error repeats every two samples, producing an image at half the total sample rate minus the input frequency. Here that gives 1500 − 499.87793 = **1000.12207 MHz**.

## What you can explore

| Question | Controls and readouts |
| --- | --- |
| Which front-end error limits performance? | Set up 1–16 channels. Adjust random aperture jitter, fixed skew, channel gains, offsets, and single-pole bandwidths. Compare isolated-error estimates with the FFT of the quantized output. |
| Where does a pipeline lose accuracy? | Configure multiplying DAC (MDAC) stages with Flash or SAR sub-ADCs, redundancy, interstage gain error, capacitor mismatch, and sampling thermal noise (kT/C). Probe residue curves and SAR capacitor switching. |
| How do the output codes behave? | Compare the input waveform with a code-center DAC reconstruction. Run a static DC sweep for differential and integral nonlinearity (DNL and INL), per channel or averaged across channels. |
| How sensitive is the design to clock jitter? | Open **Front-end jitter sweep** or use **Export sweep CSV**. The full export includes SNDR, ENOB, SFDR, and configuration fields for 0–1000 fs in 1 fs steps. |

## Reading the results

The one-sided FFT uses a rectangular window and excludes DC from the performance metrics. SFDR compares the carrier with the strongest other bin. SNDR includes noise and distortion. SNR excludes the folded second through sixth harmonics. ENOB is derived from the measured SNDR at the selected input level. Use **Simulation model** in the app for the equations, stage assumptions, and references.

This is a behavioral simulator for generated tones. Its dynamic metrics describe one simulated record. The static linearity sweep omits random timing and voltage noise. For a reproducible comparison, keep the FFT length, coherent input, and noise realization fixed while changing one parameter.

## Source and contributions

The interface, numerical models, plots, translations, and sweep worker are in [index.html](index.html). There is no build step. To report a discrepancy, [open an issue](https://github.com/Synalog/ti-adc-spectrum-analyzer/issues) with the configuration, observed result, and expected result. A sweep CSV helps reproduce timing-related cases.

Created by Synalog. Released under the [MIT License](LICENSE).
