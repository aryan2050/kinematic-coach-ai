Here is a comprehensive and professional `README.md` file tailored specifically for your **Kinematic Coach AI** repository. It covers the project description, features, architecture, installation steps, and usage instructions based on the codebase you provided.

---

```markdown
# 🏋️‍♂️ Kinematic Coach AI

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-FF4B4B)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-00A67E)
![Groq](https://img.shields.io/badge/Groq-LLM_Voice-f55036)

**Kinematic Coach AI** is a real-time, computer vision-driven fitness companion. Built with Streamlit and WebRTC, it analyzes live video feeds to track user biomechanics, count repetitions, detect form deviations, and provide proactive, low-latency audio feedback via a Groq-powered LLM voice pipeline.

---

## ✨ Key Features

- **Real-Time Pose Estimation:** Utilizes Google MediaPipe and WebRTC to process browser-based video streams with minimal latency.
- **Form & Posture Correction:** Dynamically calculates joint angles and offsets to identify unsafe or inefficient form (e.g., hip sagging in push-ups, swinging in biceps curls).
- **Proactive AI Voice Coach:** Integrates Groq LLM and Text-to-Speech (TTS) to generate natural, conversational, and corrective audio feedback on the fly.
- **Automated Rep Counting:** Intelligent state-machine logic accurately logs repetitions based on precise geometric thresholds.
- **Progress Tracking & History:** Saves completed workout metrics to a local repository and visualizes progress over time using Pandas DataFrames.
- **Secure Access:** Built-in authentication wall for multi-user session management.

## 🤸 Supported Exercises & Biometrics Tracked

| Exercise | Tracked Metrics | Form Deviations Flagged |
| :--- | :--- | :--- |
| **Squats** | Knee Angle, Back Angle | Poor depth ("Too High"), Excessive back arch |
| **Push-ups** | Elbow Angle, Body Alignment | Hip sagging, Piked hips, Poor alignment |
| **Biceps Curls** | Elbow Angle, Swing Status | Elbow drifting from torso, Torso swinging |
| **Shoulder Press** | Elbow Angle, Back Arch | Incomplete extension, Excessive back arch |
| **Lunges** | Front Knee Angle, Torso Angle | Off-balance lateral shifts, Torso leaning |

---

## 🏗️ Project Architecture

```text
kinematic-coach-ai/
├── main.py                          # Streamlit application entry point
├── static/
│   ├── style.css                    # Custom UI styling
│   └── AdobeClean.otf               # Local font assets
├── core/
│   ├── base_exercise.py             # Abstract base class for angle math & thresholds
│   ├── biceps_curl.py               # Biceps curl detector logic
│   ├── lunges.py                    # Lunge detector logic
│   ├── pushup.py                    # Push-up detector logic
│   ├── shoulder_press.py            # Shoulder press detector logic
│   └── squat.py                     # Squat detector logic
└── services/
    ├── auth/                        # Login wall and user validation
    ├── coaching/                    # Groq LLM prompt pipelines, Voice/TTS handling
    ├── config/                      # Global configurations and threshold variables
    ├── persistence/                 # SQLite database initialization and CRUD operations
    ├── state/                       # Streamlit session state management
    ├── tracking/                    # Syncing metrics between WebRTC and UI
    ├── ui/                          # Style loaders and CSS injection
    └── vision/                      # MediaPipe integration and WebRTC frame processing

```

---

## 🚀 Getting Started

### Prerequisites

* Python 3.9 or higher
* A webcam (for real-time tracking)
* A [Groq API Key](https://console.groq.com/) for the AI Voice Coach

### Installation

1. **Clone the repository:**

```bash
   git clone [https://github.com/aryan2050/kinematic-coach-ai.git](https://github.com/aryan2050/kinematic-coach-ai.git)
   cd kinematic-coach-ai

```

2. **Create a virtual environment:**

```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate

```

3. **Install dependencies:**

```bash
   pip install -r requirements.txt

```

*(Ensure `streamlit`, `streamlit-webrtc`, `mediapipe`, `opencv-python`, `pandas`, and `groq` are in your `requirements.txt`)*

4. **Set up Environment Variables:**
Create a `.streamlit/secrets.toml` file in the root directory OR export the variable to your system:

```toml
   # .streamlit/secrets.toml
   GROQ_API_KEY = "your_groq_api_key_here"

```

### Running the Application

Start the Streamlit server:

```bash
streamlit run main.py

```

1. Navigate to `http://localhost:8501` in your browser.
2. Log in using your credentials.
3. Select an exercise, set your target Sets and Reps in the sidebar, and click **Start Workout**.
4. Grant camera permissions when prompted and begin your session!

---

## 🛠️ How it Works under the Hood

1. **Video Ingestion:** `streamlit-webrtc` captures the browser's video stream and routes the frames to the Python backend.
2. **Pose Detection:** `services/vision/exercise_video_processor.py` passes the frames to MediaPipe, extracting 33 3D bodily landmarks.
3. **Kinematic Analysis:** The coordinates are sent to the respective exercise class (e.g., `SquatDetector`). Trigonometric calculations determine the angles between joints (e.g., Hip, Knee, Ankle).
4. **State Machine:** As angles cross defined thresholds (e.g., `< 100°` for a squat descent, `> 160°` for a standing position), the internal rep counter increments.
5. **AI Coaching:** Form anomalies trigger events in `services/coaching/voice_pipeline.py`. The Groq API generates a contextual, encouraging correction which is converted to audio and auto-played in the browser.

## 🤝 Contributing

Contributions are welcome! If you'd like to add new exercises (e.g., Deadlifts, Pull-ups) or improve tracking accuracy:

1. Fork the repository.
2. Create your feature branch (`git checkout -b feature/NewExercise`).
3. Commit your changes (`git commit -m 'Add deadlift tracking'`).
4. Push to the branch (`git push origin feature/NewExercise`).
5. Open a Pull Request.

## 📝 License

This project is licensed under the MIT License.

```

### Tips for Implementation:
* If you haven't created a `requirements.txt` yet, make sure you generate one using `pip freeze > requirements.txt` so users can easily install the necessary libraries (`streamlit`, `streamlit-webrtc`, `mediapipe`, `groq`, `pandas`, etc.).
* Replace `"your_groq_api_key_here"` with actual instructions if you use `.env` files instead of Streamlit secrets.

```
