# 🔊 Class D Audio Amplifier for Low-Level Signals

A high-efficiency switched-mode audio amplifier designed to boost low-level signals — such as stethoscope output or line-level audio — using PWM switching and an H-bridge power stage. Built and validated entirely on breadboard using discrete analog components.

---

## 📸 Circuit & Waveforms

<img width="973" height="440" alt="Circuit schematic" src="https://github.com/user-attachments/assets/91c2cfab-11fc-4652-aab9-4701193682f1" />
<img width="1116" height="472" alt="PWM and comparator waveforms" src="https://github.com/user-attachments/assets/e3b9a267-4628-4770-88f4-e45faa6ac330" />
<img width="1301" height="353" alt="Output filtered signal" src="https://github.com/user-attachments/assets/01ae8e36-1b8c-4a31-a4ad-cfc7b6ecee86" />

---

## 🧠 How It Works

Class D amplifiers achieve high efficiency by operating transistors as switches (fully ON or fully OFF) rather than in a linear region. The input audio is encoded as a PWM signal, amplified by the switching stage, then reconstructed by a low-pass filter — minimizing power lost as heat.

---

## 🏗️ Architecture

```
Audio Input
    │
    ▼
┌─────────────────────┐
│  1. PWM Generation  │  ← Triangular wave carrier + audio input → comparator
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  2. Comparator      │  ← LM339 generates complementary PWM drive signals
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  3. H-Bridge Stage  │  ← Push-pull switching, bidirectional load current
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  4. Output Filter   │  ← LC low-pass (156–625 Hz), summing stage
└────────┬────────────┘
         │
         ▼
    Speaker / Load
```

### Stage 1 — PWM Generation
The audio input signal is compared against a high-frequency triangular carrier wave. The resulting pulse-width modulated signal encodes amplitude as duty cycle, forming the control signal for the power stage.

### Stage 2 — Comparator Stage (LM339)
The LM339 comparator produces complementary PWM outputs — one non-inverted, one inverted — ensuring that the high-side and low-side switches of the H-bridge are never ON simultaneously, preventing shoot-through.

### Stage 3 — H-Bridge Power Stage (CD4007 + MCP6004)
The H-bridge drives the speaker load with alternating current direction in sync with the PWM duty cycle. Push-pull operation allows the output to swing both above and below ground, and switching losses are far lower than a linear Class AB stage.

### Stage 4 — Output Filter & Summing
A band-limited LC low-pass filter (passband: **156–625 Hz**) strips away the high-frequency switching components, reconstructing the original audio envelope. The final signal is obtained at the summing (adder) stage.

---

## 🔬 Observations

| Observation | Details |
|---|---|
| **Switching noise** | Clearly visible on oscilloscope before the output filter; attenuated post-filter |
| **Filter bandwidth** | Directly controls audio clarity — narrower BW reduces HF artifacts but cuts highs |
| **Comparator delay** | Propagation delay in LM339 introduces slight dead-time distortion at higher frequencies |
| **Power efficiency** | H-bridge switching stage dissipates significantly less heat than linear Class A/AB equivalents |

---

## 🧰 Components & Tools

| Category | Details |
|---|---|
| **Op-Amp** | MCP6004 (quad op-amp, rail-to-rail) |
| **Comparator** | LM339 |
| **Inverter/Switch** | CD4007 (CMOS complementary pair) |
| **Passive components** | Resistors, capacitors, inductor (output filter) |
| **Instruments** | Function Generator, Oscilloscope |
| **Build method** | Breadboard prototype |
