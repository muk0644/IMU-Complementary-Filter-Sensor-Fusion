# 🎯 IMU Complementary Filter

A Python-based **sensor fusion system** that combines accelerometer and gyroscope data to accurately track 3D orientation angles (roll, pitch, yaw) in real-time.

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📚 What is a Complementary Filter?

An **IMU (Inertial Measurement Unit)** is a sensor that measures motion. This project implements a **Complementary Filter** — a sensor fusion algorithm that blends two imperfect sensors into one accurate measurement.

### The Problem: Two Imperfect Sensors

| Sensor | Strength ✅ | Weakness ❌ |
|--------|----------|----------|
| **Accelerometer** | Long-term accurate | Noisy, fluctuates short-term |
| **Gyroscope** | Quick response, smooth | Drifts over time (integration error) |

### The Solution: Complementary Filter

The complementary filter **blends both sensors** to get the best of both worlds:

```
final_angle = α × (gyro_angle) + (1-α) × (accel_angle)
```

Where:
- **α (alpha)** = weighting factor (typically 0.98)
- **0.98** = trust the gyroscope (fast, smooth)
- **0.02** = trust the accelerometer (corrects drift)

**Explanation with Analogy:** Like averaging two weather forecasts — one predicts sudden changes well, the other is accurate long-term. Together they're better than either alone.

### Complementary Filter vs. IMU - The Key Differenceof these Terminologies

This is **crucial to understand**:

| Term | What It Is | Example |
|------|-----------|---------|
| **IMU** | 🔧 The **hardware sensor** with accelerometer + gyroscope | The physical chip in your phone/drone |
| **Complementary Filter** | 📝 The **software algorithm** that combines the two sensors | Math formula that blends the data |

### Effect after Combining them:

**Timeline:**

```
🏭 START
    │
    ├─→ You have an IMU (hardware - accelerometer + gyroscope)
    │
    ├─→ IMU sends raw data: ax, ay, az, gx, gy, gz
    │
    ├─→ You apply the Complementary Filter ALGORITHM
    │   (blending formula: 0.98×gyro + 0.02×accel)
    │
    └─→ You get BETTER orientation angles (roll, pitch, yaw)
    
🎯 END
```

### Most Important

- **Before combining:** It's IMU data (raw readings)
- **After combining:** It's still IMU data, but PROCESSED through Complementary Filter

The **IMU is always called an IMU** — it's the hardware. The **Complementary Filter is what you DO with the data** — it's the algorithm.


## 📋 Overview

This application provides real-time visualization of IMU sensor data (accelerometer and gyroscope) and implements a complementary filter for orientation estimation. It supports both recorded data playback and live sensor streaming.

### Features

- ✨ Real-time plotting of 6-axis IMU data (ax, ay, az, gx, gy, gz)
- 🔄 Complementary filter for sensor fusion
- 📊 Multiple visualization tabs for different data perspectives
- 💾 CSV data recording functionality
- ⏸️ Pause/resume capability
- 🔌 Support for both file playback and device streams
- 📈 Accurate roll, pitch, and yaw angle calculation

## 📊 How It Works: Data Flow

```
┌──────────────────────────────────────┐
│   imudata.txt (Raw Sensor Data)     │
│   Format: timestamp, ax, ay, az,    │
│           gx, gy, gz                │
└────────────┬─────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────────┐
│  DataPlot.py (Setup)                        │
│  - Creates matplotlib figure templates      │
│  - Initializes graph objects                │
│  - Prepares animation framework             │
└────────────┬─────────────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────────────┐
│  imu.py (Main Processing) ⭐ RUN THIS FILE    │
│                                                  │
│  1. DataReader() - Reads CSV from imudata.txt  │
│  2. complementary_filter() - Applies algorithm │
│     • Calculate accel angles                   │
│     • Integrate gyro data                      │
│     • Blend: 0.98×gyro + 0.02×accel           │
│  3. Calculates roll, pitch, yaw angles        │
│  4. Imports DataPlot classes                   │
│  5. Animates real-time graphs                 │
└────────────┬─────────────────────────────────────┘
             │
             ▼
     📊 GRAPHS DISPLAYED
   (Roll, Pitch, Yaw angles)
     Real-time animation
```

### Data Flow Explanation

1. **Input (`imudata.txt`):** Raw sensor readings
   - `ax, ay, az` = acceleration in X, Y, Z directions
   - `gx, gy, gz` = angular velocity in X, Y, Z directions

2. **DataPlot.py Setup:** Prepares the visualization framework before actual computation

3. **imu.py Processing:** The main file that:
   - Reads sensor data
   - Applies the complementary filter math
   - Calculates orientation angles
   - Uses DataPlot to animate results

4. **Output:** Real-time graphs showing roll, pitch, and yaw angles

## 🎬 Demo - Output Graphs

### Graph 1: Accelerometer Data
![Accelerometer Raw](screenshots/accel-raw.PNG)
*Raw accelerometer readings (ax, ay, az). Notice the noise — why we need the complementary filter!*

### Graph 2: Gyroscope Data
![Gyroscope Raw](screenshots/gyro-raw.PNG)
*Raw gyroscope readings. Over time, these drift — the accelerometer fixes this drift.*

### Graph 3: Accelerometer-based Orientation
![Accelerometer Orientation](screenshots/accel-orientation.PNG)
*Orientation calculated from accelerometer alone. Noisy but accurate long-term.*

### Graph 4: Gyroscope-based Orientation
![Gyroscope Orientation](screenshots/gyro-orientation.PNG)
*Orientation from gyroscope integration. Smooth but drifts over time.*

### Graph 5: Complementary Filter Result ⭐
![Complementary Filter](screenshots/complementary-filter.PNG)
*The winning combination! Smooth curve that doesn't drift. This is what we want!*

## 🚀 Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/syedrafayme143/IMU-Complementary-Filter.git
cd IMU-Complementary-Filter
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

This installs:
- `matplotlib` — for creating and animating graphs
- `numpy` — for mathematical calculations
- `pandas` — for reading CSV data

### Usage

#### Method A (Recommended):
```bash
python -m src.imu
```

#### Method B:
```bash
cd src
python imu.py
```

### What Happens When You Run It?

1. Reads raw sensor data from `imudata.txt`
2. Applies complementary filter algorithm
3. Calculates roll, pitch, yaw angles
4. Displays animated graphs in real-time
5. (Optional) Saves output to CSV file

## � Input Data Format (`imudata.txt`)

Input data should be CSV formatted with 7 columns:
```
timestamp,ax,ay,az,gx,gy,gz
```

Where:
- `timestamp`: Time in seconds (s)
- `ax, ay, az`: Acceleration in X, Y, Z directions (m/s²)
- `gx, gy, gz`: Angular velocity in X, Y, Z directions (rad/s)

Example:
```csv
0.508000,-2.031250,-0.113281,9.613281,0.001953,-0.001953,0.005859
0.516000,-1.992188,-0.113281,9.652344,-0.001953,-0.005859,-0.003906
0.524000,-1.953125,-0.156250,9.613281,-0.001953,-0.001953,0.007813
```

| Column | Description | Unit |
|--------|-------------|------|
| `timestamp` | Time in seconds | s |
| `ax, ay, az` | Acceleration in X, Y, Z | m/s² |
| `gx, gy, gz` | Angular velocity in X, Y, Z | rad/s |

## 🗂️ Project Structure

```
IMU-Complementary-Filter/
├── src/                          # Main package folder
│   ├── __init__.py              # Makes src/ a Python package
│   ├── imu.py                   # ⭐ Main program (RUN THIS)
│   ├── DataPlot.py              # Creates graphs & animation
│   └── imudata.txt              # Sample sensor data (CSV format)
│
├── data/                        # Alternative data folder
│   └── imudata.txt
│
├── docs/                        # Documentation
│   └── algorithms.md            # Mathematical details
│
├── screenshots/                 # Output graphs
│   └── (generated plots saved here)
│
├── README.md                    # This file
├── requirements.txt             # Python dependencies
├── .gitignore                   # Git ignore rules
└── LICENSE                      # License info
```

## 🔧 Understanding `__init__.py`

### What is `__init__.py`?

`__init__.py` is a **special Python file** that tells Python: *"This folder is a package!"*

### Do You Always Need It?

| Scenario | Need `__init__.py`? | Example |
|----------|------------------|----------|
| **Loose files in root** | ❌ No | `imu.py` and `DataPlot.py` directly in project/ |
| **Files inside folder, only locally imported** | ❌ No | Inside `src/`, only `imu.py` imports from `DataPlot.py` |
| **Files inside folder, imported from outside** | ✅ **YES** | `main.py` outside `src/` imports from `src/imu.py` |
| **Professional package** | ✅ Recommended | Makes code reusable and installable |

### Empty vs. With Code?

#### **Empty `__init__.py`** (Simple)
```python
# filepath: src/__init__.py
# (completely empty - no code)
```

**Usage:**
```python
from src.imu import IMUGui
from src.DataPlot import DataPlot
```

#### **`__init__.py` With Code** (Recommended)
```python
# filepath: src/__init__.py
from .imu import IMUGui, DataReader
from .DataPlot import DataPlot

__all__ = ["IMUGui", "DataReader", "DataPlot"]
```

**Usage (cleaner):**
```python
from src import IMUGui, DataPlot  # Direct import!
```

### Can You Rename It?

- ❌ **Cannot rename `__init__.py`** — must be exactly `__init__.py`
- ✅ **Can rename `src/`** — use any name like `filters/`, `modules/`, `complementary_filter/`, etc.

---

## 🧮 Algorithms

### Step-by-Step Process

For each sensor reading:

1. **Calculate accelerometer angle:**
   ```
   accel_angle = atan2(ay, sqrt(ax² + az²))
   ```

2. **Integrate gyroscope data:**
   ```
   gyro_angle = previous_angle + (gx * Δt)
   ```

3. **Blend both (Complementary Filter):**
   ```
   final_angle = 0.98 × gyro_angle + 0.02 × accel_angle
   ```

### Why 0.98 and 0.02?

- **0.98** (gyro) — trusts the gyroscope because it's smooth and responsive
- **0.02** (accel) — slowly corrects gyroscope drift using the accelerometer
- **Together** — they create a stable, accurate angle measurement

### Accelerometer-based Orientation (Alternative)
Calculates roll and pitch angles from gravity vector:
```python
roll = atan2(ay, az)   # Rotation around X-axis (alpha)
pitch = asin(ax / g)   # Rotation around Y-axis (beta)
```

### Gyroscope Integration (Alternative)
Integrates angular velocity to estimate orientation:
```python
roll(t) = roll(t-1) + gx * dt
pitch(t) = pitch(t-1) + gy * dt
```

For detailed algorithm documentation, see [docs/algorithms.md](docs/algorithms.md).

## 📖 Key Files Explained

### `imu.py` ⭐ (Main Program)
**This is the file you RUN.**

```python
class DataReader:
    """Reads sensor data from CSV file"""
    
class IMUGui:
    """Main controller that:
    - Reads data
    - Applies complementary filter
    - Creates animations
    """

def complementary_filter(accel_angle, gyro_angle):
    """The core algorithm: blends two sensors"""
    # final = 0.98 * gyro + 0.02 * accel
```

### `DataPlot.py`
**Creates and animates the graphs.**

```python
class DataPlot:
    """Handles visualization:
    - Matplotlib figure creation
    - Real-time animation
    - Graph updates
    """
```

### `__init__.py`
**Makes `src/` importable as a package.**

```python
from .imu import IMUGui, DataReader
from .DataPlot import DataPlot
```

## 🎨 Output Visualization

The program creates multiple real-time graphs:

1. **Raw Accel**: Accelerometer data (ax, ay, az)
2. **Raw Gyro**: Gyroscope data (gx, gy, gz)
3. **Accel Angles**: Roll and pitch from accelerometer alone
4. **Gyro Angles**: Roll and pitch from gyroscope integration alone
5. **Complementary Filter Angles**: The fused, accurate result

## ⚙️ Configuration

You can customize the complementary filter coefficient when creating the GUI:

```python
gui = IMUGui(reader, complK=0.02)  # Default: 0.02 (2% accelerometer, 98% gyroscope)
```

**Filter Coefficient Tuning:**
- **Lower values** (e.g., 0.01): More trust in gyroscope, smoother but drifts more
- **Medium values** (e.g., 0.02): Good balance (default)
- **Higher values** (e.g., 0.1): More trust in accelerometer, corrects drift but noisier

## 🎯 Real-World Applications

- **Drone orientation tracking** 🛸 — Maintain stable flight with accurate angle data
- **Mobile device tilt detection** 📱 — Screen rotation, game controls
- **Robot balance control** 🤖 — Self-balancing robots need accurate orientation
- **Motion capture systems** 🎬 — Actor tracking in film/games
- **Sports analytics** ⚽ — Analyze athlete movement
- **Virtual reality headsets** 🥽 — Head tracking for immersive experience

## 💡 Troubleshooting

### Issue: `ModuleNotFoundError: No module named 'src'`
**Solution:** Make sure `src/__init__.py` exists. Without it, Python won't recognize `src/` as a package. Create an empty file at `src/__init__.py` if needed.

### Issue: Graphs not displaying
**Solution:** Ensure `matplotlib` is installed:
```bash
pip install matplotlib
```

### Issue: Data file not found
**Solution:** Check that `imudata.txt` exists in the `src/` folder with the correct format.

### Issue: Imports not working from `src/` folder
**Solution:** Verify `src/__init__.py` exists. You can leave it empty or add imports for convenient access.

## 📚 Learn More

- **Complementary Filters:** https://en.wikipedia.org/wiki/Complementary_filter
- **Sensor Fusion:** https://en.wikipedia.org/wiki/Sensor_fusion
- **IMU Basics:** Understanding accelerometers and gyroscopes
- **Python Packages:** What does `__init__.py` do? (See "Understanding `__init__.py`" section above)

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## �️ Roadmap

- [ ] Add Kalman filter option
- [ ] Support for magnetometer data (9-DOF IMU)
- [ ] Export visualization to video
- [ ] GUI controls for filter parameters
- [ ] Quaternion-based orientation tracking
- [ ] 3D visualization of orientation

---

**Questions?** Check the docs folder or review the commented code in `imu.py` and `DataPlot.py`!

Useful for people intereseted in robotics and sensor fusion.

## Areas for Contribution

Here are some areas where contributions are especially welcome:

### High Priority
- [ ] Unit tests for core algorithms
- [ ] Kalman filter implementation
- [ ] Better error handling
- [ ] Performance optimizations

### Medium Priority
- [ ] 3D visualization
- [ ] Magnetometer support (9-DOF)
- [ ] Export to video/GIF
- [ ] GUI controls for filter parameters

### Low Priority (but still welcome!)
- [ ] Additional plot styles
- [ ] Dark mode theme
- [ ] Configuration file support
- [ ] Multi-language support

## Questions?

Feel free to open an issue with the "question" label if you have any questions about contributing.

## 🙏 Acknowledgments

- Built with [DearPyGUI](https://github.com/hoffstadt/DearPyGui)
- Complementary filter algorithm based on standard sensor fusion techniques