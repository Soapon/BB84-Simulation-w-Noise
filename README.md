# Simulating BB84 Protocol with Noise in Quantum Key Distribution Systems using IBM Qiskit

An end-to-end simulation of the BB84 quantum key distribution (QKD) protocol that models photon generation, fiber-optic transmission, and detection under realistic noise, built with IBM Qiskit and PyPho.

This repository holds the code behind our research paper of the same name, carried out through the Aspiring Scholars Directed Research Program (ASDRP).

## Abstract

> As quantum computing continues to demonstrate its potential to break through existing cryptographic systems, Quantum Key Distribution (QKD) provides a novel approach to protect communications in the post-quantum era, but presents complex challenges in terms of research and widespread adoption. Although the resource-intensive nature of QKD setups limits experimental studies to specialized laboratories, we present an end-to-end simulation that models photon generation, transmission, and detection, thereby lowering the barrier to testing hypotheses regarding experimental setups under realistic conditions. In this study, a fiber optic-based simulation was utilized along with a quantum circuit and a detailed noise model within the BB84 protocol to recreate an experimental setup. Our BB84 simulation retained ≈50% of transmitted bits after sifting, matching the experimental expectations, and produced Quantum Bit Error Rate (QBER) values that rose with increasing channel length. Our model incorporates customizable noise, such as multi-photon emissions and channel disturbances, directly into the key exchange process, yielding QBER values of ≈4.5% at 20 km and ≈11% at 120 km, consistent with physical systems under the same conditions. Our findings support the development of QKD as a scalable solution for securing quantum Internet and future communication networks.

## Why this project

Shor's algorithm can factor large numbers in polynomial time on a quantum computer, which threatens the encryption that modern cybersecurity relies on. BB84, introduced in 1984 by Charles H. Bennett and Gilles Brassard, answers that threat by letting two parties, Alice and Bob, share a secret key over an insecure channel, with any eavesdropper showing up as a disturbance in the transmission.

Many earlier BB84 simulations assume the fiber is lossless, ignore modal dispersion, or oversimplify noise propagation. That leaves researchers who want to study performance over long distances with costly physical experiments as their only option. This project closes that gap with a configurable Qiskit Aer–based BB84 model that matches experimental trends.

## Key results

| Result | Value |
|---|---|
| Bits retained after sifting | ≈50%, matching the theoretical expectation for BB84 |
| QBER at 20 km | ≈4.5%, in agreement with the experimental value |
| QBER at 120 km | ≈11%, the security threshold for BB84 |
| Secure key rate | Falls nearly exponentially with distance and channel loss |

Under realistic conditions the QBER rose with channel length, and the secure key rate decayed with distance and channel loss, consistent with theoretical expectations and experimental observations. Because no eavesdropper was introduced, these results establish a baseline for detecting the deviations that would indicate one.

## How the simulation works

1. **Encoding and optical signal generation.** Alice creates a random bit sequence and a random basis sequence (standard or Hadamard). Each bit and basis pair maps to one of four polarization states (-45°, 0°, 45°, 90°), which a laser modulator turns into a Gaussian pulse-shaped optical signal.
2. **Fiber transmission.** The signal propagates through a standard single-mode fiber modeled with PyPho, which numerically solves the nonlinear Schrödinger equation using the split-step Fourier method. The output is the attenuated and temporally dispersed field.
3. **Photon detection.** Detection includes realistic imperfections: 12% detector efficiency, a maximum count rate of 10⁵ counts per second, a dark count rate of 10⁻⁴, and Gaussian time jitter that grows with fiber length.
4. **Quantum noise model.** A distance-aware noise model combines fiber attenuation (amplitude damping), distance-scaled Pauli-X and Pauli-Z errors, and depolarizing noise.
5. **Quantum circuit.** Each bit runs through a one-qubit circuit on Qiskit's `AerSimulator` with the noise model applied. Alice encodes with X and H gates, and Bob measures in his own randomly chosen basis.
6. **Sifting.** Alice and Bob compare bases and discard every bit where they differ, leaving a sifted key made only of measurements in matching bases.
7. **Analysis.** The simulation reports the Quantum Bit Error Rate (QBER), the sifting factor, and the Secure Key Rate (SKR), averaged across repeated runs.

## Simulation parameters

| Parameter | Value |
|---|---|
| Qubit length | 256 |
| Wavelength | 1550 nm |
| Fiber attenuation | 0.21 dB/km |
| Detector efficiency | 12% |

Core parameters are customizable, including the number of transmitted bits, the noise level, and the specific error model applied to the channel, so the same framework runs under both ideal and noisy conditions.

## Repository contents

| Path | Description |
|---|---|
| `Simulating_BB84_Protocol_with_Noise_in_Quantum_Key_Distribution_Systems_using_IBM_Qiskit.ipynb` | The simulation notebook with outputs cleared. Small and quick to open; run it to regenerate the results. |
| `Research_Outputs/` | The same notebook with every output from our research runs preserved (about 253 MB, stored with Git LFS). |

To download the full version with outputs, install [Git LFS](https://git-lfs.com/) before cloning, or use the download button on the file's GitHub page.

## Built with

- [Qiskit](https://www.ibm.com/quantum/qiskit) and Qiskit Aer for quantum circuits, the simulator backend, and the noise model
- PyPho for lasers, optical fibers, and signal generators
- NumPy for signal processing

The notebook was originally developed in Google Colab.

## Authors

Aditya Das†, Sophia Ren†, Samiha Das, Elaine Huang, Sai Sanjay Devi, Ashvik Ghosh, and Larry McMahan (research advisor)

† These authors contributed equally.

All authors are affiliated with the Aspiring Scholars Directed Research Program, Fremont, United States of America.

## Acknowledgements

We would like to thank the Aspiring Scholars Directed Research Program and the Olive Children Foundation for funding this study.

## Future work

Future work will extend this approach to incorporate additional noise models and active eavesdropping strategies, providing a comprehensive platform for evaluating QKD security under realistic operating conditions.
