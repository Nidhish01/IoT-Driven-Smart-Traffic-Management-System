# Smart Traffic Control & Analysis

This project provides an AI-powered smart traffic monitoring and control system. Leveraging the YOLOv8 object detection model, it analyzes video footage of traffic to calculate key performance indicators (KPIs) such as traffic flow efficiency, congestion levels, waiting times, and vehicle speeds.

## Features

- **Vehicle Detection & Tracking:** Uses a pre-trained YOLOv8 nano model (`yolov8n.pt`) to detect and track vehicles across different frames.
- **Lane Classification:** Differentiates between left and right traffic lanes based on configurable coordinate thresholds.
- **Speed Calculation:** Estimates the speed of moving vehicles by mapping pixel displacement to real-world meters.
- **KPI Metrics Generation:** Calculates sophisticated traffic insights such as:
  - Traffic Flow Efficiency
  - Average Waiting Time (for stationary vehicles)
  - Congestion Level
  - Total Unique Vehicles count
- **Automated Reporting:** Generates a detailed session JSON report (`traffic_analytics_report.json`) containing timestamps, frame data, and end-of-session metrics.
- **Video Augmentation:** Processes the input video (e.g., `sample_video.mp4`) and overlays detection bounding boxes, tracking IDs, and real-time KPI data, saving the output as `enhanced_traffic_analysis.mp4`.

## Project Structure

- `traffic_analysis.ipynb`: The main execution Jupyter Notebook containing the video processing, object detection, and KPI calculation logic.
- `traffic_config.json`: Configuration file defining heavy traffic thresholds, coordinates for detection regions, display positions for overlays, and parameters for speed/KPI calculations.
- `traffic_analytics_report.json`: Automatically generated report providing a detailed overview of the processed traffic session.
- `yolov8n.pt`: The underlying YOLOv8 weights used for computer vision tasks.
- `input_traffic.mp4`: The raw input traffic video used for analysis.
- `output_traffic.mp4` / `output_traffic_timestamped.mp4`: The final output video displaying the computer vision overlays and real-time dashboard.

## Requirements

To run this project, make sure you have the following libraries installed in your Python environment:
- `ultralytics` (for YOLOv8)
- `opencv-python` (for video reading/writing and image processing)
- `numpy`
- `pandas` (if required for data manipulation)

*(We recommend using the included `.venv` virtual environment to fulfill all standard dependencies.)*

## Usage

1. **Configure Parameters:** Review/edit `traffic_config.json` to define your detection areas using coordinates suitable for your own video.
2. **Run Analysis:** Open `traffic_analysis.ipynb` in Jupyter Notebook or Jupyter Lab and run the cells. It will load `input_traffic.mp4` and start the detection pipeline.
3. **Review Results:** Once execution completes, check out `output_traffic.mp4` for a visual review and `traffic_analytics_report.json` for summary statistics.
