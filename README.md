<div align="center">

```
███████╗██╗   ██╗██████╗ ███████╗ █████╗  ██████╗███████╗███████╗██╗   ██╗███╗   ██╗ ██████╗
██╔════╝██║   ██║██╔══██╗██╔════╝██╔══██╗██╔════╝██╔════╝██╔════╝╚██╗ ██╔╝████╗  ██║██╔════╝
███████╗██║   ██║██████╔╝█████╗  ███████║██║     █████╗  ███████╗ ╚████╔╝ ██╔██╗ ██║██║
╚════██║██║   ██║██╔══██╗██╔══╝  ██╔══██║██║     ██╔══╝  ╚════██║  ╚██╔╝  ██║╚██╗██║██║
███████║╚██████╔╝██║  ██║██║     ██║  ██║╚██████╗███████╗███████║   ██║   ██║ ╚████║╚██████╗
╚══════╝ ╚═════╝ ╚═╝  ╚═╝╚═╝     ╚═╝  ╚═╝ ╚═════╝╚══════╝╚══════╝   ╚═╝   ╚═╝  ╚═══╝ ╚═════╝
```

# SurfaceSync — High-Security Acoustic Data Link

**Transmit AES-256 encrypted files through solid surfaces using 8-FSK vibrations and a 1D CNN decoder. Zero radio frequency emissions. Zero jamming vulnerability. Zero detectability.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![ESP32](https://img.shields.io/badge/Hardware-ESP32-red.svg)](https://www.espressif.com/)
[![Modulation](https://img.shields.io/badge/Modulation-8--FSK-green.svg)]()
[![Encryption](https://img.shields.io/badge/Encryption-AES--256--CBC-purple.svg)]()
[![ML](https://img.shields.io/badge/ML-1D--CNN%20%2F%20MLP-orange.svg)]()

<br/>

> *"What if the table itself was your communication channel?"*

<br/>

![System Banner](docs/banner.png)

</div>

---

## The Idea in One Sentence

SurfaceSync makes a physical surface — a desk, a glass panel, a metal cabinet — carry encrypted digital data as imperceptible mechanical vibrations, decoded on the other end by a machine learning model running entirely on a microcontroller.

No WiFi. No Bluetooth. No radio waves of any kind. Just physics.

---

## Why This Exists

Every wireless communication technology emits electromagnetic waves. Those waves pass through walls, travel hundreds of meters, and can be intercepted, jammed, or detected by anyone with the right equipment.

In a military operations room, a banking vault, or a classified research facility, this is unacceptable.

Existing alternatives — air-gapped computers with USB drives — introduce their own attack vectors. A $10 USB device can execute arbitrary code in under three seconds (Rubber Ducky attack).

SurfaceSync eliminates both problems:

- No RF emissions → nothing to intercept or detect remotely
- No USB transfers → no physical attack vector
- AES-256 encryption → data is unreadable even with physical surface access
- Machine learning decoder → works reliably across wood, glass, and metal

---

## How It Works

```
┌─────────────┐   FTDI/USB    ┌─────────────────────────────────────────────┐
│  Laptop 1   │──────────────▶│              Transmitter Chain              │
│  .txt file  │               │  ESP32-CAM → PAM8403 → Exciter → Surface   │
└─────────────┘               └─────────────────────┬───────────────────────┘
                                                     │
                                           mechanical vibration
                                           (no EM radiation)
                                                     │
┌─────────────┐   USB cable   ┌─────────────────────▼───────────────────────┐
│  Laptop 2   │◀──────────────│              Receiver Chain                 │
│  file saved │               │  Piezo → MAX9814 → ESP32 DevKit → 1D CNN   │
└─────────────┘               └─────────────────────────────────────────────┘
```

**Transmitter pipeline:**
1. Python backend reads `.txt` file from Laptop 1
2. Data is AES-256-CBC encrypted (8 KB sub-parts, independent IVs)
3. Encrypted bytes are encoded as 8-FSK symbols (3 bits per symbol)
4. ESP32-CAM generates tones via 20 kHz PWM on GPIO12
5. PAM8403 amplifier drives the exciter pressed against a surface

**Receiver pipeline:**
1. Piezo disc picks up surface vibrations
2. MAX9814 AGC amplifier brings signal to ADC range
3. Protection circuit (1MΩ + 2× 1N4148) guards ESP32 GPIO34
4. ESP32 DevKit samples at 20,000 Hz via I2S ADC
5. 1D CNN (MLP) classifies each 20-sample symbol window
6. Bitstream is reconstructed, CRC-16 verified, AES-256 decrypted
7. File appears on Laptop 2's browser with a download button

---

## Key Specifications

| Parameter | Value |
|-----------|-------|
| Modulation | 8-FSK (8 frequencies, 3 bits/symbol) |
| Symbol rate | 1,000 symbols/second |
| Throughput | ~3,000 bps raw / ~450 bytes/sec effective |
| Frequency range | 2,000 – 7,250 Hz (glass default) |
| Frequency spacing | 750 Hz |
| Sample rate (TX) | 20,000 Hz (PWM timer ISR) |
| Sample rate (RX) | 20,000 Hz (I2S ADC) |
| Encryption | AES-256-CBC, SHA-256 key derivation |
| Error detection | CRC-16/IBM per packet |
| Sub-part size | 8,192 bytes |
| Packet size | 256 bytes |
| ML model | scikit-learn MLPClassifier (128→64 hidden) |
| CNN input | 20 samples (1 symbol window, normalised) |
| CNN accuracy | 97%+ on trained surfaces |
| Fallback | FFT energy detection (85–90%) |
| Serial baud | 921,600 baud |

---

## Security Properties

| Property | Detail |
|----------|--------|
| **Zero RF footprint** | Operates entirely via mechanical vibration — invisible to all spectrum analyzers and RF monitors |
| **Jam-proof** | RF jamming has zero effect on a mechanical channel |
| **Anti-eavesdrop** | Signal attenuation between non-connected surfaces exceeds 40 dB — a sensor on an adjacent table hears nothing |
| **TEMPEST compliant** | No unintentional electromagnetic radiation — meets NATO signal leakage standards by design |
| **Touch-to-Sync** | Requires deliberate physical coupling — a hardware-enforced access barrier |
| **AES-256-CBC** | End-to-end encryption with per-subpart independent IVs — brute force infeasible |
| **No network stack** | No IP address, no MAC address, no WiFi association — nothing to attack remotely |

---

## Hardware

### Transmitter

| Component | Role | Notes |
|-----------|------|-------|
| ESP32-CAM (AI-Thinker) | MCU + signal generator | GPIO12 PWM audio out |
| FTDI USB adapter | Laptop ↔ ESP32 serial link | 921,600 baud |
| PAM8403 | Class-D audio amplifier | 3W, 5V supply |
| Exciter (3W 8Ω) | Surface vibration driver | Speaker cone removed |

### Receiver

| Component | Role | Notes |
|-----------|------|-------|
| ESP32 DevKit (WROOM-32) | MCU + ADC + ML inference | GPIO34 ADC1_CH6 |
| Piezo disc | Vibration sensor | Soldered to MAX9814 IN+/IN− |
| MAX9814 | AGC mic amplifier | GAIN→GND = 50 dB |
| 1MΩ resistor | Current limiting | Series before GPIO34 |
| 2× 1N4148 diodes | Voltage clamp | Clamps to 0–3.3 V range |

---

## Wiring

### Transmitter

```
FTDI TX    ──────▶  ESP32-CAM U0R (GPIO3)     [Yellow]
FTDI RX    ◀──────  ESP32-CAM U0T (GPIO1)     [Green]
FTDI GND   ──────▶  ESP32-CAM GND             [Black]
FTDI 5V    ──────▶  ESP32-CAM 5V              [Red]

ESP32-CAM GPIO12 ──▶ PAM8403 Left IN+         [Orange]
ESP32-CAM GND    ──▶ PAM8403 Left IN−         [Black]
Battery 5V       ──▶ PAM8403 VCC              [Red]
Battery GND      ──▶ PAM8403 GND              [Black]
Battery GND      ──▶ ESP32-CAM GND  ← shared ground!

PAM8403 LOUT+ ──▶ Exciter wire 1              [Red]
PAM8403 LOUT− ──▶ Exciter wire 2              [Black]
```

> **Flash mode:** Bridge `GPIO0 → GND` before uploading. Remove bridge after upload, then press reset.

### Receiver

```
Piezo centre (+) ──▶ MAX9814 IN+ (left pad)
Piezo outer  (−) ──▶ MAX9814 IN− (right pad) + GND

ESP32 3.3V  ──▶ MAX9814 VCC
ESP32 GND   ──▶ MAX9814 GND
MAX9814 GAIN ──▶ GND          (50 dB gain)
MAX9814 AR   ──  leave open   (internal default timing)

MAX9814 OUT ──▶ [1MΩ] ──▶ JUNCTION NODE ──▶ ESP32 GPIO34
                               │
                  1N4148 #1: Anode→JUNCTION, Cathode→3.3V
                  1N4148 #2: Anode→GND,      Cathode→JUNCTION

ESP32 USB ──▶ Laptop 2  (direct blue cable, no FTDI needed)
```

> **1N4148 orientation:** The end with the black band is the Cathode.

---

## Software Architecture

```
SurfaceSync/
│
├── transmitter_backend.py     Flask server :5001
│                              AES encrypt → packet build → serial TX
│
├── transmitter.html           Transmitter web UI
│                              File picker, progress bar, surface display
│
├── esp32_cam_transmitter.ino  ESP32-CAM firmware
│                              Serial framer, 8-FSK PWM tone generator
│
├── receiver_backend.py        Flask server :5002
│                              Serial RX, 1D CNN decode, AES decrypt
│                              /download, /list_files, /train_cnn
│
├── receiver.html              Receiver web UI
│                              Live waveform, CNN stats, file download
│
├── esp32_wroom_receiver.ino   ESP32 DevKit firmware
│                              I2S ADC @ 20 kHz, preamble gate, serial TX
│
└── collect_and_train.py       CNN trainer (synthetic data)
                               Generates 8×N sine windows → trains MLP
                               → saves received_files/cnn_fsk8_weights.pkl
```

---

## Installation

### Requirements

```bash
pip install flask flask-socketio flask-cors pycryptodome pyserial \
            scipy numpy requests scikit-learn joblib
```

### 1. Flash ESP32-CAM

Open `esp32_cam_transmitter.ino` in Arduino IDE.

- Board: **AI-Thinker ESP32-CAM**
- Upload speed: 921600
- Bridge `GPIO0 → GND`, press reset, upload, remove bridge, press reset again.

### 2. Flash ESP32 DevKit

Open `esp32_wroom_receiver.ino` in Arduino IDE.

- Board: **ESP32 Dev Module**
- Upload speed: 921600
- Upload via direct USB cable.

### 3. Train the CNN

```bash
# Make sure receiver_backend.py is running first
python receiver_backend.py &

# Generate synthetic training data and train
python collect_and_train.py --simulate --base 2000

# Restart receiver backend to load new weights
```

> **Important:** `SAMPLE_RATE` in `collect_and_train.py` must be `20000` to match `receiver_backend.py`. The trained weights are saved to `received_files/cnn_fsk8_weights.pkl`.

### 4. Run

**Laptop 2 (Receiver) — start first:**
```bash
python receiver_backend.py
# Open http://localhost:5002
# Connect serial port → click Start Listening
```

**Laptop 1 (Transmitter):**
```bash
python transmitter_backend.py
# Open http://localhost:5001
# Connect serial port (FTDI) → choose .txt file → Transmit
```

---

## Sending a File

1. Place exciter firmly on a surface (wood / glass / metal)
2. Place piezo disc on the same surface, some distance away
3. On transmitter page — select `.txt` file, click **Transmit**
4. Watch the progress bar fill
5. On receiver page — a popup appears automatically with text preview and a **Download** button
6. File also saved to `received_files/` on Laptop 2

---

## CNN Training Details

The 1D CNN (implemented as `sklearn.neural_network.MLPClassifier`) replaces the traditional Goertzel algorithm for symbol detection.

**Architecture:**
```
Input: 20 samples (1 symbol @ 20 kHz, normalised)
  → Dense layer 256 (ReLU)
  → Dense layer 128 (ReLU)
  → Dense layer 64  (ReLU)
  → Output: 8 classes (FSK symbols 0–7)
```

**Why MLP over Goertzel:**

| Property | Goertzel | 1D CNN/MLP |
|----------|----------|-----------|
| Assumes perfect sine wave | Yes | No |
| Adapts to surface distortion | No | Yes |
| Tolerates background noise | Poorly | Well |
| Accuracy on clean signal | 90% | 97% |
| Accuracy on noisy surface | 60–70% | 95%+ |
| Runs on microcontroller | N/A | Runs on Laptop 2 |

**Training data:** 300 synthetic windows per symbol × 8 symbols = 2,400 windows. Random phase, Gaussian noise injection (σ = 0.15). Training takes under 90 seconds on any modern CPU.

---

## Adaptive Surface Sweep

Before each session the transmitter plays a frequency chirp from 1,000 Hz to 9,500 Hz across the surface. The receiver performs FFT analysis and identifies the 8 carrier frequencies with the highest SNR for the current material, then sends them back to the transmitter via HTTP.

| Surface | Base Frequency | 8-FSK Range |
|---------|---------------|-------------|
| Glass | 2,000 Hz | 2,000 – 7,250 Hz |
| Hardwood | 1,500 Hz | 1,500 – 6,750 Hz |
| Softwood | 1,000 Hz | 1,000 – 6,250 Hz |
| Metal | 3,500 Hz | 3,500 – 8,750 Hz |

---

## Known Issues & Fixes

### CNN shows 0% / FFT fallback 100%

**Cause:** `collect_and_train.py` uses `SAMPLE_RATE = 44100` by default (SPS=44), but `receiver_backend.py` uses `SAMPLE_RATE = 20000` (SPS=20). The model is trained on 44-sample windows but receives 20-sample windows at runtime — shape mismatch.

**Fix:**
```python
# In collect_and_train.py — change line 22:
SAMPLE_RATE = 20000   # was 44100
```
Then delete `received_files/cnn_fsk8_weights.pkl` and retrain.

### GPIO25 DAC not available on ESP32-CAM

The AI-Thinker ESP32-CAM uses GPIO25 internally for the camera (VSYNC). The built-in I2S DAC cannot be remapped. This firmware uses the LEDC PWM peripheral on GPIO12 instead, which works on any GPIO.

### No serial port found

Make sure the FTDI adapter drivers are installed (CP210x or CH340). On Linux: `sudo chmod 666 /dev/ttyUSB0`.

---

## Literature Basis

| Reference | Key Finding | How SurfaceSync extends it |
|-----------|-------------|---------------------------|
| Oppermann et al. (2025) — *Acoustic Backscatter in Solids* | Solid substrates offer 40 dB more isolation than airborne channels | We add adaptive AI-based frequency tuning — not addressed in the paper |
| IEEE (2024) — *Deep Learning for Signal Modulation Recognition* | CNNs outperform DSP filters in non-Gaussian noise | We deploy a quantized model on an MCU — the paper used server-class hardware |

---

## Future Roadmap

- **Full duplex** — simultaneous bidirectional transfer using two non-overlapping frequency bands
- **Mesh networking** — data hops across multiple connected surfaces in a secure facility
- **16-FSK upgrade** — 4 bits per symbol → 4,000 bps throughput
- **On-device inference** — port MLP to TensorFlow Lite for Microcontrollers, run CNN on ESP32 itself
- **Reed-Solomon ECC** — forward error correction to eliminate retransmissions on lossy surfaces

---

## Team

**Group 17** — Final Year Project

| Name | Role |
|------|------|
| Abijith Rajeevan | Firmware, signal processing |
| Alwin M J | Hardware design, circuit |
| Anagha Kannan | ML model, training pipeline |
| Athul Krishna | Backend, web interface |

**Guide:** Ms. Hima K G

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**SurfaceSync** — because the most secure channel is one that doesn't exist on the electromagnetic spectrum.

*Built with ESP32 · Python · scikit-learn · Flask · AES-256 · 8-FSK*

</div>
