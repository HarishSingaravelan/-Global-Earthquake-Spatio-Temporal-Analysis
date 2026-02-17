# 🌍 Global Earthquake Spatio-Temporal Analysis

A visual analytics project that explores the non-random distribution of global seismic activity over a 30-day period. This project leverages **QGIS** for geospatial processing and **Python (OpenCV)** for temporal animation, revealing the dynamic nature of Earth's tectonic plates.

![Earthquakre Visualization Demo](map_vid.gif)

## 🔍 Key Analysis & Findings

Based on the spatial and temporal distribution of data, several geophysical patterns were confirmed:

### 1. Tectonic Plate Confirmation
The analysis reveals that earthquakes are not randomly scattered but are **intensely concentrated in narrow, linear zones**. This strongly validates plate tectonic theory, where seismic activity is driven by the interaction of rigid lithospheric plates. The most prominent feature observed is the **Ring of Fire**, a horseshoe-shaped basin in the Pacific Ocean containing the vast majority of the documented seismic and volcanic activity.

### 2. Spatial Clustering "Hot Spots"
Beyond major plate boundaries, distinct spatial clustering was observed in specific high-activity regions:
* **West Coast of South America** (Subduction zones)
* **Japan and Indonesia**
* **Mediterranean-Asia Minor Region**

### 3. Temporal Dynamics & Stress Systems
The temporal animation highlights that the Earth's crust is in constant, dynamic motion. While the general shape of the Ring of Fire remains stable, specific locations exhibit rapid variability.
* **Observation:** We observed distinct "flare-ups" along the coast of **Chile and Peru**, where clusters of high-magnitude events (red/yellow indicators) would occur in rapid succession before subsiding, suggesting a dynamic, interconnected stress system.

## 🛠️ Technical Workflow

The project follows a two-stage pipeline:

### 1. Geospatial Processing (QGIS)
* **Data Source:** USGS "Past 30 Days, M2.5+ Earthquakes" live feed.
* **Visualization:** Data was categorized by magnitude to visually distinguish between minor tremors and major seismic events.
* **Temporal Export:** The **QGIS Temporal Controller** was used to generate individual frame exports, capturing the accumulation of seismic events over time.

### 2. Video Generation (Python)
A custom Python script utilizes `OpenCV` to stitch the exported map frames into a cohesive video timeline.

**Script Logic:**
```python
import cv2
import glob

img_array = []
# Sorts images to ensure correct chronological order
for filename in sorted(glob.glob('images/*.png')):
    img = cv2.imread(filename)
    height, width, layers = img.shape
    size = (width,height)
    img_array.append(img)

# Generates 'earthquakes.avi' at 1 FPS
out = cv2.VideoWriter('earthquakes.avi', cv2.VideoWriter_fourcc(*'DIVX'), 1, size)

for i in range(len(img_array)):
    out.write(img_array[i])
out.release()
```

## 🚀 How to Run

1. **Prerequisites:** Ensure you have Python installed with OpenCV.
```bash
pip install opencv-python
```

2. **Generate Video:** Ensure your QGIS exported frames are in a folder named `images/`.
```bash
python generate_video.py
```

3. **View Results:** Open `earthquakes.avi` in any standard media player (VLC recommended).

## 📂 Project Files
* `earthquake_viz.qgz`: Main QGIS project file containing layers, symbology, and temporal settings.
* `generate_video.py`: Automation script for video stitching.
* `earthquakes.avi`: Final rendered analysis video.
* `images/`: Directory containing raw temporal frames.