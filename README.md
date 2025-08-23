# 🚗 EmotionDesignAI – Autonomous Driving System

**EmotionDesignAI** is an AI-powered autonomous driving project that integrates **lane detection, object detection, and decision-making** into a single pipeline.  
Using computer vision and deep learning, this project simulates a self-driving car that can detect lanes, identify objects, and make navigation decisions in real time.

---

Features
- **Lane Detection** – Detects road lanes using computer vision techniques.  
- **Object Detection** – Identifies obstacles, vehicles, and pedestrians.  
- **Decision Module** – Makes real-time navigation decisions based on inputs.  
- **Video Testing** – Works with real road test videos for validation.  

Tech Stack
- **Languages:** Python  
- **Libraries:** OpenCV, TensorFlow / Keras, NumPy  
- **Modules:**  
  - `lane_detection.py` – Lane detection logic  
  - `object_detection.py` – Object detection system  
  - `decision_module.py` – Navigation decision-making  
  - `utils.py` – Utility functions  

Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/EmotionDesignAI.git
   cd EmotionDesignAI

2. pip install -r requirements.txt

3. python main.py

4. python main.py --video test_videos/road_test.mp4

5. ├── main.py                 # Entry point
├── lane_detection.py       # Lane detection module
├── object_detection.py     # Object detection module
├── decision_module.py      # Decision-making logic
├── utils.py                # Helper functions
├── requirements.txt        # Dependencies
├── test_videos/road_test.mp4  # Test video
└── README.md               # Project documentation



