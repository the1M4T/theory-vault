---
type: method
status: complete
domain:
  - "[[MOC - Computer Networks]]"
  - "[[MOC - Optical Communications]]"
  - "[[MOC - Digital Communications]]"
created: 2027-01-02
---


> [!abstract] "How do multiple flows share one wire?"
> **Multiplexing** combines multiple independent signals over a single shared transmission medium to maximize link utilization. 
> (When applied to sharing a medium among distributed users/stations, the corresponding techniques are called **multiple access**: FDMA, TDMA, CDMA, WDMA)
> 
> - Continuous analog signals before sampling -> **FDM**
> - Discretized/pulsed signals **(PAM, PWM, PFM, digital)** + fixed cyclic frames **(CBR)** -> synchronous **TDM**
> - Variable-length packets + per-packet addresses + bursty traffic (**VBR**) -> **STDM**
> - Same time, same frequency, separated by spreading code -> **CDM**
> - Optical fiber, multiple wavelengths (${}\lambda{}$) -> **WDM** (CWDM, DWDM)

**Resources**
<!-- - [Title](https://...) -->

---

## 1. Formal Statement

| Method | Shared Resource Divided | Signal Type | Allocation & Frame Structure | Typical Traffic | Classic Examples |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FDM** (*Frequency Division*) | Frequency spectrum (distinct carrier bands + guard bands) | Continuous analog (or modulated carriers) | Fixed sub-bands allocated continuously | CBR / analog | FM/AM radio, legacy analog telephony, xDSL, HFC cable |
| **WDM** (*Wavelength Division*) | Optical wavelength ($\lambda_0$) in fiber (optical counterpart to FDM) | Optical carriers | Fixed wavelength grid (CWDM: $20\ \text{nm}$; DWDM: $50/100\ \text{GHz}$) | High-capacity CBR/packet | Long-haul fiber backbones, metro networks, FTTH/GPON |
| **TDM** (*Time Division*, synchronous) | Time (fixed, repeating time slots) | Time-discretized: digital (PCM) or pulsed analog (**PAM, PWM, PFM**) | **Fixed cyclic frame**; each channel keeps its slot even when idle | **CBR** (*Constant Bit Rate*) | ISDN, E1/T1 (PDH), SDH/SONET |
| **STDM** (*Statistical TDM* / asynchronous) | Time (allocated on demand) | Digital / packetized data | **Dynamic frame/packets**; carries address/label headers; no wasted idle slots | **VBR** (*Variable Bit Rate*), bursty | Ethernet, IP, MPLS, packet switching |
| **CDM** (*Code Division*) | Code space (orthogonal or near-orthogonal spreading codes) | Digital spread-spectrum | All users transmit **simultaneously** across the **same time and frequency** | Varies (interference-limited) | 3G (UMTS/WCDMA), CDMA2000, GPS |

> [!info] Key Mechanics & Trade-offs
> - **FDM & WDM**: guard bands (or channel spacing) prevent adjacent-channel interference. In fiber, **WDM** exploits low-loss ITU-T bands (especially **C-band** with EDFA in DWDM)
> - **Synchronous TDM**:
> > - Because samples are interleaved in time, the input signals must be **time-discretized** (digital bitstreams or pulsed analog modulations like **PAM, PWM, PFM**)
> > - Frame duration and slot positions are rigid, giving deterministic, low latency and jitter, at the cost of **wasted capacity** whenever a source is silent
> - **Statistical TDM (STDM)**:
> >- Eliminates empty slots by pooling bandwidth statistically across bursty users (statistical multiplexing gain)
> >- Requires **buffering, addressing/headers**, and introduces variable queuing delay and jitter (plus potential packet loss under congestion)
> - **CDM**:
> >- Separates signals mathematically using spreading codes (e.g. Walsh-Hadamard or PN sequences) instead of rigid time/frequency boundaries
> >- Graceful degradation under load (noise floor rises with more active users) and strong resistance to narrowband interference, but requires tight power control (to prevent the near-far problem)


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
#flashcards/networks
<!-- Add cards using: Question :: Answer -->
