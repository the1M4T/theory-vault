---
type: model
status: complete
domain:
  - "[[MOC - Digital Communications]]"
created: 2027-01-02
---


> [!abstract] Feynman Intuition (ELIF)
> **A digital transmission system** transforms information from a source into a physical signal suitable for a channel, then reverses each operation symmetrically at the receiver to recover the original data
> 
> - **Symmetry rule**: every signal-conditioning block at the transmitter has an inverse counterpart at the receiver in reverse order
> - **Baseband vs. passband**: baseband systems transmit line-coded pulses directly over the medium without carrier modulation; passband systems (radio, optical, DSL) add the modulation/demodulation stage


**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

```text
Source → A/D → Channel/Line Coding → Modulation → [ Medium ]
	→ Filtering → Clock Recovery → Equalization → Detection/Decoding → D/A → Destination
```

> [!info] Transmitter (Information -> Physical Signal)
> - **Source**: produces an analog waveform (e.g. speech) or raw digital data
> - **A/D Conversion (Source Coding)**: for analog inputs, performs **sampling, quantization** and **encoding** (e.g. PCM) to produce a bitstream. (For digital sources, this stage may instead perform data compression.)
> - **Channel Coding & Line Coding**:
> > - **Channel coding** adds structured redundancy (FEC / error-detection codes) to protect against channel noise
> > - **Line coding** shapes the digital bitstream into electrical/optical pulses (e.g., HDB-3, Manchester, 4B/5B) to eliminate DC components and aid clock recovery
> - **Modulation**: maps bitstreams/symbols onto a carrier waveform (amplitude, frequency, or phase) matched to the physical medium

> [!info] Transmission Medium (Channel)
> - The physical path (copper twisted pair, coaxial cable, optical fiber, or radio spectrum)
> - Introduces **attenuation, additive noise, dispersion/ISI** (intersymbol interference), and linear/nonlinear distortions

> [!info] Receiver (Physical Signal -> Information)
> - **Filtering**: removes out-of-band noise and interference prior to processing
> - **Clock Recovery (Synchronization)**: extracts symbol timing from the received waveform to determine exact sampling instants
> - **Equalization (Correction)**: compensates for linear channel distortion and mitigates ISI
> - **Detection & Channel Decoding**: applies **threshold decision** (hard or soft decoding) to map noisy samples back into discrete bits, then corrects/detects transmission errors
> - **D/A Conversion**: reconstructs the continuous analog signal for the **Destination** (when required)

---

## 2. Graph Dependencies
* **Prerequisites:**
* **Consequences:**
* **Generalizes / Special case of:**

---

## 3. Traps & Edge Cases

> [!warning] Watch the assumptions!
> What breaks when a key assumption is dropped? Give the simplest counterexample.

---

## 4. Active Recall
#flashcards/comms
<!-- Add cards using: Question :: Answer -->
