# Radial Pixel LED Chorki (Spinning Wheel)

> **Author**: sndpbag4you.com  
> **Platform**: Arduino ATmega328P  
> **LED Type**: WS2811 Addressable RGB LEDs

A mesmerizing radial LED display that creates dynamic color patterns in a circular "Chorki" (spinning wheel) formation. This project controls 50 WS2811 RGB LEDs arranged in a 5x10 matrix to create stunning visual effects with programmable animations.

---

## 📋 Table of Contents

- [Features](#-features)
- [Hardware Requirements](#-hardware-requirements)
- [Circuit Diagram](#-circuit-diagram)
- [LED Matrix Layout](#-led-matrix-layout)
- [Software Architecture](#-software-architecture)
- [Animation Patterns](#-animation-patterns)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [How It Works](#-how-it-works)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## ✨ Features

- **50 Addressable LEDs**: Full RGB control with WS2811 chipset
- **4 Animation Groups**: Multiple pre-programmed color patterns
  - Pattern A: 6 color variations (Red, Green, Blue, Yellow, Magenta, Cyan)
  - Pattern B: 6 gradient variations
  - Pattern C: 2 complex spiral patterns
  - Pattern D: 8 progressive color sequences
- **Bidirectional Serpentine Display**: Optimized wiring for radial arrangement
- **Smooth Transitions**: 150ms delay for fluid animations
- **Low Power Design**: 5V SMPS compatible

---

## 🔧 Hardware Requirements

### Components List

| Component | Specification | Quantity |
|-----------|--------------|----------|
| **Microcontroller** | ATmega328P U (Arduino Nano/Uno) | 1 |
| **LED Strip** | WS2811 RGB Addressable LEDs | 50 LEDs |
| **Power Supply** | 5V SMPS (Switching Mode Power Supply) | 1 |
| **Capacitor** | 47µF 16V Electrolytic | 1 |
| **Resistor (Data)** | 330Ω ¼W | 1 |
| **Resistor (Pull-up)** | 10kΩ ¼W | 1 |
| **Crystal Oscillator** | 16MHz | 1 |
| **Capacitor (Crystal)** | 22pF Ceramic | 2 |
| **Indicator LED** | Standard LED (any color) | 1 |

### Technical Specifications

- **Operating Voltage**: 5V DC
- **LED Current**: ~60mA per LED at full brightness (white)
- **Total Power**: Up to 3A at maximum brightness
- **Data Pin**: Digital Pin 3
- **Brightness Level**: 100/255 (39% intensity)
- **Refresh Rate**: ~6.7 Hz (150ms per frame)

---

## 🔌 Circuit Diagram

### Complete Wiring Schematic

```mermaid
graph LR
    subgraph Power["Power Supply"]
        SMPS["5V SMPS<br/>3A+ Rated"]
    end
    
    subgraph Microcontroller["ATmega328P"]
        MCU["ATmega328P U<br/>Arduino Nano/Uno"]
        D3["Data Pin 3"]
        VCC["VCC (5V)"]
        GND["GND"]
        XTAL["16MHz Crystal"]
        C1["22pF"]
        C2["22pF"]
    end
    
    subgraph LEDs["LED Strip"]
        STRIP["WS2811 LED Strip<br/>50 LEDs"]
        LED_DATA["Data In"]
        LED_VCC["+5V"]
        LED_GND["GND"]
    end
    
    subgraph Protection["Protection Circuit"]
        R330["330Ω Resistor"]
        C47["47µF 16V Capacitor"]
        R10K["10kΩ Pull-up"]
    end
    
    SMPS -->|"+5V"| VCC
    SMPS -->|"+5V"| LED_VCC
    SMPS -->|"GND"| GND
    SMPS -->|"GND"| LED_GND
    
    VCC -.->|"Power"| R10K
    R10K -.->|"Pull-up"| D3
    
    D3 -->|"Data Signal"| R330
    R330 -->|"Protected Data"| LED_DATA
    
    LED_VCC -.->|"Power Filter"| C47
    C47 -.->|"to GND"| LED_GND
    
    XTAL -.->|"Clock"| C1
    XTAL -.->|"Clock"| C2
    C1 -.-> GND
    C2 -.-> GND
    
    style SMPS fill:#ff6b6b
    style MCU fill:#4ecdc4
    style STRIP fill:#ffe66d
    style R330 fill:#95e1d3
    style C47 fill:#95e1d3
```

### Pin Connections

| ATmega328P Pin | Connection | Notes |
|----------------|------------|-------|
| **Pin 3 (Digital)** | 330Ω → LED Data | Data output to LED strip |
| **VCC** | 5V SMPS + | Power supply positive |
| **GND** | 5V SMPS - | Common ground |
| **XTAL1/XTAL2** | 16MHz Crystal + 22pF caps | Clock oscillator |

> [!IMPORTANT]
> **Power Supply**: Ensure your 5V power supply can handle at least 3A. At full white brightness, 50 LEDs can draw up to 3A (60mA × 50).

> [!CAUTION]
> **Always connect the 47µF capacitor** between VCC and GND near the LED strip to prevent voltage spikes that could damage the LEDs.

---

## 🎨 LED Matrix Layout

### Physical Arrangement (5 rows × 10 columns)

The LEDs are arranged in a serpentine (zigzag) pattern for efficient wiring:

```mermaid
graph TD
    subgraph Matrix["LED Matrix - Serpentine Layout"]
        subgraph Row0["Row 0 (Outer Ring)"]
            L0["0"] --> L1["1"] --> L2["2"] --> L3["3"] --> L4["4"]
        end
        subgraph Row1["Row 1"]
            L9["9"] --> L8["8"] --> L7["7"] --> L6["6"] --> L5["5"]
        end
        subgraph Row2["Row 2"]
            L10["10"] --> L11["11"] --> L12["12"] --> L13["13"] --> L14["14"]
        end
        subgraph Row3["Row 3"]
            L19["19"] --> L18["18"] --> L17["17"] --> L16["16"] --> L15["15"]
        end
        subgraph Row4["Row 4 (Inner Ring)"]
            L20["20"] --> L21["21"] --> L22["22"] --> L23["23"] --> L24["24"]
        end
    end
    
    L4 -.->|"continues"| L5
    L9 -.->|"continues"| L10
    L14 -.->|"continues"| L15
    L19 -.->|"continues"| L20
    L24 -.->|"continues to 25-49"| L25["..."]
    
    style Row0 fill:#ff6b6b
    style Row1 fill:#4ecdc4
    style Row2 fill:#95e1d3
    style Row3 fill:#ffe66d
    style Row4 fill:#f38181
```

**Layout Characteristics**:
- **Even rows (0, 2, 4, 6, 8)**: Left to right (ascending)
- **Odd rows (1, 3, 5, 7, 9)**: Right to left (descending)
- This serpentine pattern minimizes wire length and simplifies physical construction

---

## 🏗️ Software Architecture

### System Overview

```mermaid
flowchart TB
    START([Power On]) --> INIT[Initialize FastLED<br/>Brightness: 100<br/>Delay: 150ms]
    INIT --> LOOP{Main Loop}
    
    LOOP --> PATTERN_A[Pattern Group A<br/>6 Color Variations<br/>3 Cycles]
    PATTERN_A --> A1[A_1: Red Columns]
    A1 --> A2[A_2: Green Columns]
    A2 --> A3[A_3: Blue Columns]
    A3 --> A4[A_4: Yellow Columns]
    A4 --> A5[A_5: Magenta Columns]
    A5 --> A6[A_6: Cyan Columns]
    
    A6 --> SHIFT1[Shift Up<br/>Clear Display]
    
    SHIFT1 --> PATTERN_B[Pattern Group B<br/>6 Gradient Patterns<br/>2 Cycles]
    PATTERN_B --> B1[B_1: Red Radial]
    B1 --> B2[B_2: Blue Radial]
    B2 --> B3[B_3: Green Radial]
    B3 --> B4[B_4: Yellow Radial]
    B4 --> B5[B_5: Magenta Radial]
    B5 --> B6[B_6: White Radial]
    
    B6 --> SHIFT2[Shift Up<br/>Clear Display]
    
    SHIFT2 --> PATTERN_C[Pattern Group C<br/>2 Spiral Patterns<br/>3 Cycles]
    PATTERN_C --> C1[C_1: Complex Spiral 1]
    C1 --> C2[C_2: Complex Spiral 2]
    
    C2 --> SHIFT3[Shift Up<br/>Clear Display]
    
    SHIFT3 --> PATTERN_D[Pattern Group D<br/>8 Progressive Sequences<br/>4 Cycles]
    PATTERN_D --> D1[D_1: Red Arc]
    D1 --> D2[D_2: Green Arc]
    D2 --> D3[D_3: Blue Arc]
    D3 --> D4[D_4: Yellow Arc]
    D4 --> D5[D_5: Magenta Arc]
    D5 --> D6[D_6: Cyan Arc]
    D6 --> D7[D_7: White Arc]
    D7 --> D8[D_8: Orange Arc]
    
    D8 --> SHIFT4[Shift Up<br/>Clear Display]
    
    SHIFT4 --> LOOP
    
    style START fill:#ff6b6b
    style LOOP fill:#4ecdc4
    style PATTERN_A fill:#ffe66d
    style PATTERN_B fill:#95e1d3
    style PATTERN_C fill:#f38181
    style PATTERN_D fill:#aa96da
```

### Core Functions

```mermaid
graph LR
    subgraph Arrays["Data Arrays"]
        MAIN["mainarray[5][10][3]<br/>Current Display Buffer"]
        A8X25["a8x25[5][10][3]<br/>Pattern Buffer"]
    end
    
    subgraph Display["Display Functions"]
        DISP["display()"]
        CLEAR_MAIN["clearmainarray()"]
        CLEAR_A["cleara8x25()"]
    end
    
    subgraph Movement["Movement Functions"]
        UP["up()"]
        DOWN["down()"]
        LEFT["moveleft()"]
        RIGHT["moveright()"]
    end
    
    subgraph Transfer["Row/Column Transfer"]
        SET_BOTTOM["setbottomrow(x)"]
        SET_TOP["settoprow(x)"]
        SET_LEFT["setleftcolumn(x)"]
        SET_RIGHT["setrightcolumn(x)"]
    end
    
    subgraph Animation["Animation Controllers"]
        PT["pt8x25(direction, speed)"]
        SHIFT["shiftsteps8x25(direction, speed, steps)"]
    end
    
    A8X25 --> SET_BOTTOM
    A8X25 --> SET_TOP
    A8X25 --> SET_LEFT
    A8X25 --> SET_RIGHT
    
    SET_BOTTOM --> MAIN
    SET_TOP --> MAIN
    SET_LEFT --> MAIN
    SET_RIGHT --> MAIN
    
    UP --> MAIN
    DOWN --> MAIN
    LEFT --> MAIN
    RIGHT --> MAIN
    
    PT --> Transfer
    PT --> Movement
    PT --> DISP
    
    SHIFT --> Movement
    SHIFT --> DISP
    
    MAIN --> DISP
    DISP --> LEDS["FastLED.show()"]
    
    style MAIN fill:#4ecdc4
    style A8X25 fill:#ffe66d
    style DISP fill:#ff6b6b
```

### RGB Color Array Structure

Each LED position is stored as a 3D array:
- **Dimension 1**: Row (0-4)
- **Dimension 2**: Column (0-9)
- **Dimension 3**: Color channel (0=Red, 1=Green, 2=Blue)

Example: `mainarray[2][5][0] = 255` sets Row 2, Column 5 to full Red.

---

## 🎭 Animation Patterns

### Pattern Group A - Solid Color Columns

All 10 columns light up in different colors:

| Pattern | Color | RGB Values |
|---------|-------|------------|
| **A_1** | Red | (255, 0, 0) |
| **A_2** | Green | (0, 255, 0) |
| **A_3** | Blue | (0, 0, 255) |
| **A_4** | Yellow | (255, 255, 0) |
| **A_5** | Magenta | (255, 0, 255) |
| **A_6** | Cyan | (0, 255, 255) |

**Behavior**: All columns fill simultaneously, scroll upward, repeat 3 times.

---

### Pattern Group B - Radial Gradients

Radial spoke patterns radiating from center:

| Pattern | Colors | Description |
|---------|--------|-------------|
| **B_1** | Red | Diagonal radial spokes |
| **B_2** | Blue | Diagonal radial spokes |
| **B_3** | Green | Diagonal radial spokes |
| **B_4** | Yellow | Double-color radial |
| **B_5** | Magenta | Double-color radial |
| **B_6** | White (RGB) | Full-color radial |

**Behavior**: Each pattern repeats 3 times, then shifts, entire group cycles 2 times.

---

### Pattern Group C - Complex Spirals

Intricate spiral patterns with varied color placement:

| Pattern | Description |
|---------|-------------|
| **C_1** | Red/Green spiral with varied pixel density |
| **C_2** | Blue variant with offset spiral pattern |

**Behavior**: Each pattern repeats 4 times, entire group cycles 3 times.

---

### Pattern Group D - Progressive Arcs

Simple arc patterns showing only the first 2 rows (outer arcs):

| Pattern | Color | RGB Values |
|---------|-------|------------|
| **D_1** | Red | (255, 0, 0) |
| **D_2** | Green | (0, 255, 0) |
| **D_3** | Blue | (0, 0, 255) |
| **D_4** | Yellow | (255, 255, 0) |
| **D_5** | Magenta | (255, 0, 255) |
| **D_6** | Cyan | (0, 255, 255) |
| **D_7** | White | (255, 255, 255) |
| **D_8** | Orange | (255, 165, 0) |

**Behavior**: Single display per pattern, entire sequence repeats 4 times.

---

## 📥 Installation

### Step 1: Install Arduino IDE

Download and install from [arduino.cc](https://www.arduino.cc/en/software)

### Step 2: Install FastLED Library

```bash
# In Arduino IDE:
# Sketch → Include Library → Manage Libraries
# Search for "FastLED" and install the latest version
```

Or via Arduino CLI:
```bash
arduino-cli lib install FastLED
```

### Step 3: Upload Code

1. Connect your Arduino board via USB
2. Open `Radial_Pixel_Chakri.ino` in Arduino IDE
3. Select your board: **Tools → Board → Arduino Nano/Uno**
4. Select correct port: **Tools → Port → (your port)**
5. Click **Upload** button (→)

### Step 4: Hardware Assembly

1. Connect the WS2811 LED strip data pin to Arduino Pin 3 (via 330Ω resistor)
2. Connect power: 5V SMPS → LED strip VCC and Arduino VCC
3. Connect ground: Common GND for all components
4. Add 47µF capacitor between LED strip VCC and GND
5. Ensure all connections are secure

---

## ⚙️ Configuration

### Adjustable Parameters

You can modify these values at the top of the code:

```cpp
#define NUM_LEDS 50        // Total number of LEDs (change for different matrix sizes)
#define DATA_PIN 3         // Arduino pin connected to LED data (any digital pin)
#define BRIGHTNESS 100     // LED brightness (0-255, default 100 = 39%)
int DELAY = 150;           // Animation speed in milliseconds (lower = faster)
```

### Animation Speed Control

- **Faster animations**: Decrease `DELAY` (e.g., `DELAY = 50;`)
- **Slower animations**: Increase `DELAY` (e.g., `DELAY = 300;`)

### Brightness Adjustment

> [!WARNING]
> Higher brightness increases power consumption. Ensure your power supply can handle the load:
> - **Brightness 100**: ~1.5A
> - **Brightness 200**: ~2.5A
> - **Brightness 255**: ~3A

---

## 🔍 How It Works

### Display Mechanism

1. **Pattern Definition**: Animation functions (e.g., `A_1()`) populate the `a8x25[]` buffer with RGB color values
2. **Pattern Transfer**: Functions like `pt8x25()` transfer rows/columns from `a8x25[]` to `mainarray[]`
3. **Serpentine Mapping**: The `display()` function handles the bidirectional layout:
   - Even rows: Direct mapping (left→right)
   - Odd rows: Reverse mapping (right→left)
4. **LED Update**: `FastLED.show()` sends color data to the WS2811 strip via one-wire protocol

### Animation Flow

```mermaid
sequenceDiagram
    participant Pattern as Pattern Function
    participant Buffer as a8x25 Buffer
    participant Transfer as Transfer Function
    participant Main as mainarray Buffer
    participant Display as display()
    participant Hardware as WS2811 LEDs
    
    Pattern->>Buffer: Set RGB values
    Transfer->>Buffer: Read row/column
    Transfer->>Main: Write to position
    Display->>Main: Read all pixels
    Display->>Display: Apply serpentine mapping
    Display->>Hardware: FastLED.show()
    Hardware->>Hardware: Update LED colors
```

---

## 🛠️ Troubleshooting

### LEDs Don't Light Up

- ✅ Check power supply connections (5V and GND)
- ✅ Verify data pin is connected to Pin 3
- ✅ Ensure 330Ω resistor is in the data line
- ✅ Confirm FastLED library is installed
- ✅ Check LED strip polarity (Data In vs Data Out)

### Wrong Colors Displayed

- ✅ Try changing LED type in code: `FastLED.addLeds<WS2811, DATA_PIN, GRB>(leds, NUM_LEDS);` to `RGB` or `BRG`
- ✅ Some WS2811 strips use different color orders

### Flickering or Random Colors

- ✅ Add/increase capacitor size (try 100µF or 1000µF)
- ✅ Shorten data wire between Arduino and LEDs
- ✅ Check for loose connections
- ✅ Ensure power supply has sufficient current rating

### Patterns Not Changing

- ✅ Verify the loop is running (add Serial debug if needed)
- ✅ Check delay value isn't too high
- ✅ Reset Arduino and re-upload code

### Dim LEDs

- ✅ Increase `BRIGHTNESS` value in code
- ✅ Check power supply voltage (should be exactly 5V)
- ✅ Verify power supply current capacity

---

## 📄 License

This project is created by **sndpbag4you.com**. 

Feel free to modify and use for personal and educational purposes. Please credit the original author when sharing or redistributing.

---

## 🙏 Credits

- **Author**: sndpbag4you.com
- **LED Library**: [FastLED](https://github.com/FastLED/FastLED) by Daniel Garcia
- **Hardware**: Arduino ATmega328P, WS2811 LEDs

---

## 📧 Support

For questions or suggestions, visit [sndpbag4you.com](http://sndpbag4you.com)

---

**Happy Making! 🎨✨**
