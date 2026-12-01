# Student Attention Detection (Classroom Behaviour Detection)

A student attention monitoring system that uses a custom-trained **YOLO11** model to detect classroom behaviour from images and live webcam video. The project includes a **Flask web application** (user and admin portals, MySQL database, email/SMS alerts, activity reports) and a standalone **Tkinter desktop application**.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Configuration](#configuration)
- [Model Training](#model-training)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Detected Classes](#detected-classes)
- [Results](#results)
- [Limitations](#limitations)
- [Security Notes](#security-notes)
- [Privacy and Ethics](#privacy-and-ethics)
- [Future Improvements](#future-improvements)
- [License](#license)
- [Author](#author)

---

## Features

- **Image prediction**: upload an image and get detected behaviours with labelled bounding boxes
- **Live camera detection**: real-time webcam monitoring
- **Inattention alerts**: when the detected behaviour is not `awake` for a set number of detections (20 in the web app, 50 in the desktop app), the system can:
  - play an alert sound (Windows)
  - save the annotated frame
  - send an email with the image attached
  - send an SMS to the user's registered mobile number
  - log the event in the database
- **User portal**: register, log in, run predictions, view personal reports
- **Admin portal**: view registered users and all reports
- **Desktop app**: simple Tkinter GUI with Image and Camera modes

---

## Tech Stack

| Area | Technology |
|------|------------|
| Language | Python 3.x |
| Detection model | Ultralytics YOLO11 |
| Computer vision | OpenCV |
| Web framework | Flask |
| Database | MySQL (`mysql-connector-python`) |
| Desktop GUI | Tkinter |
| Frontend | HTML (Jinja2 templates) |

---

## Project Structure

```
Classroom_behaviour_detection/
├── app.py                               # Flask web application
├── main.py                              # Tkinter desktop application
├── train.py                             # Model training script
├── datasets/
│   └── data.yaml                        # Dataset configuration
├── runs/
│   └── detect/
│       └── stuatt/weights/best.pt       # Trained model weights
├── templates/                           # HTML templates
│   ├── index.html
│   ├── AdminLogin.html
│   ├── UserLogin.html
│   ├── Newuser.html
│   ├── AdminHome.html
│   ├── Userhome.html
│   ├── ImPredict.html
│   ├── AReport.html
│   ├── UReport.html
│   └── Result.html
├── static/
│   └── upload/                          # Uploaded and annotated images
├── alert.wav                            # Alert sound (Windows)
└── requirements.txt
```

> Adjust this tree to match your actual folder layout.

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/balaganeshanps/Classroom_behaviour_detection.git
   cd Classroom_behaviour_detection
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   venv\Scripts\activate          # Mac/Linux: source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install flask mysql-connector-python ultralytics opencv-python numpy matplotlib requests
   ```

4. **Check required files and folders**
   - Trained weights at `runs/detect/stuatt/weights/best.pt`
   - Folder `static/upload/` (create it if missing)
   - `alert.wav` in the project root (Windows alert sound)

---

## Database Setup

1. Install and start MySQL (for example via XAMPP or WAMP).
2. Create the database:
   ```sql
   CREATE DATABASE 25studentattendb;
   ```
3. Create the tables:
   ```sql
   CREATE TABLE regtb (
     id INT AUTO_INCREMENT PRIMARY KEY,
     name VARCHAR(100),
     gender VARCHAR(20),
     age VARCHAR(10),
     email VARCHAR(100),
     mobile VARCHAR(20),
     address VARCHAR(255),
     username VARCHAR(50),
     password VARCHAR(255)
   );

   CREATE TABLE reporttb (
     id INT AUTO_INCREMENT PRIMARY KEY,
     username VARCHAR(50),
     date VARCHAR(20),
     time VARCHAR(20),
     image VARCHAR(255),
     behaviour VARCHAR(50)
   );
   ```
   > Column layout is inferred from the application code. Verify it against your actual schema or SQL dump.

4. Update the connection settings in `app.py` if your MySQL user, password, or host differ from the defaults (`root`, empty password, `localhost`).

---

## Configuration

**Never hardcode credentials in source code.** Use environment variables for alerts and the Flask secret key:

```bash
# Linux / Mac
export ALERT_EMAIL_FROM="your_email@gmail.com"
export ALERT_EMAIL_PASSWORD="your_gmail_app_password"
export SMS_API_KEY="your_sms_api_key"
export FLASK_SECRET_KEY="a-long-random-string"

# Windows (PowerShell)
$env:ALERT_EMAIL_FROM="your_email@gmail.com"
$env:ALERT_EMAIL_PASSWORD="your_gmail_app_password"
$env:SMS_API_KEY="your_sms_api_key"
$env:FLASK_SECRET_KEY="a-long-random-string"
```

Read them in code with `os.environ["NAME"]`. For Gmail, use an **App Password**, not your account password.

Other settings in the code:

| Setting | Where | Default |
|---------|-------|---------|
| Model path | `app.py`, `main.py` | `runs/detect/stuatt/weights/best.pt` |
| Confidence (image) | `app.py`, `main.py` | 0.1 |
| Confidence (camera) | `app.py` / `main.py` | 0.2 / 0.4 |
| Alert threshold | `app.py` / `main.py` | 20 / 50 non-`awake` detections |

---

## Model Training

The model is fine-tuned from the pretrained **YOLO11n** (nano) weights with Ultralytics.

| Parameter | Value |
|-----------|-------|
| Base model | `yolo11n.pt` |
| Dataset config | `datasets/data.yaml` |
| Epochs | 20 |
| Image size | 440 (rounded up to 448 by Ultralytics) |
| Batch size | 8 |
| Mixed precision (AMP) | Enabled |

**Dataset structure**
```
datasets/
├── data.yaml
├── train/
│   ├── images/
│   └── labels/
└── valid/
    ├── images/
    └── labels/
```

**Training script (`train.py`)**
```python
if __name__ == "__main__":
    from ultralytics import YOLO
    model = YOLO('yolo11n.pt')
    model.train(data='datasets/data.yaml', epochs=20, imgsz=440, batch=8, amp=True)
```

**Run training**
```bash
python train.py
```

After training, the best weights are saved to `runs/detect/<run_name>/weights/best.pt`. Place or rename the run folder so the apps can find it at `runs/detect/stuatt/weights/best.pt`, or add `name='stuatt'` to `model.train(...)`.

**Dataset:** `[dataset name / source link / self-collected]`

---

## Usage

### Web Application

```bash
python app.py
```

Open `http://127.0.0.1:5000/` in your browser.

| Role | What you can do |
|------|-----------------|
| **User** | Register, log in, upload an image or start camera detection, view personal reports |
| **Admin** | Log in from the Admin Login page, view registered users and all reports |

**Web app routes**

| Route | Purpose |
|-------|---------|
| `/` | Home page |
| `/NewUser` | User registration |
| `/UserLogin` | User login |
| `/AdminLogin` | Admin login |
| `/ImPredict` | Image upload and prediction |
| `/Predict` | Live camera detection |
| `/UReport` | User's reports |
| `/Report` | All reports (admin) |

In camera mode, press **q** in the video window to stop.

### Desktop Application

```bash
python main.py
```

A window titled **Student Attention Detection** opens with two buttons:

| Button | Action |
|--------|--------|
| **Image** | Choose an image file; the annotated result opens in a window (press any key to close) |
| **Camera** | Start live webcam detection (press **q** to quit) |

---

## How It Works

1. A YOLO11 model trained on classroom behaviour images detects each behaviour in a frame.
2. For images, every detection is drawn as a bounding box with its class label.
3. In camera mode, each frame is checked and a counter increases whenever the detected behaviour is not `awake`.
4. When the counter reaches the threshold, the annotated frame is saved, alerts are sent (email and SMS), and a record is stored in `reporttb` with the username, date, time, image path, and behaviour.
5. Users and admins can review these records from the Reports pages.

---

## Detected Classes

- `awake`
- `[add the remaining classes from data.yaml, e.g., sleeping, yawning, using_phone]`

You can list them with `print(model.names)`.

---

## Results

| Metric | Value |
|--------|-------|
| Precision | `[ ]` |
| Recall | `[ ]` |
| mAP@0.5 | `[ ]` |
| mAP@0.5:0.95 | `[ ]` |

Add your confusion matrix and sample predictions from `runs/detect/<run_name>/` here.

---

## Limitations

- Camera detection opens the webcam on the machine running the server, so it works for local use, not for a remote deployed server
- The alert sound uses `winsound`, which works only on Windows
- Attention is judged from the first detected box in each frame, so multiple students in one frame are not tracked individually
- Accuracy depends on lighting, camera angle, and occlusion
- The model was trained for a limited number of epochs on a limited dataset

---

## Security Notes

Before deploying this project beyond local use:

- Use parameterized SQL queries instead of string concatenation
- Hash passwords (for example with `werkzeug.security`)
- Replace the default admin credentials and the Flask `SECRET_KEY`
- Turn off `debug=True`
- Add login checks to admin and report pages
- Keep API keys and passwords out of the repository (use environment variables and `.gitignore`)

---

## Privacy and Ethics

This project analyses images of students. Use it only with proper consent and in line with your institution's policies and applicable data protection laws. Detection results should support teaching, not be used for punitive decisions about individual students.

---

## Future Improvements

- [ ] Multi-student tracking and per-student attention scores
- [ ] Browser-based camera streaming for deployment
- [ ] Cross-platform alert sound
- [ ] Analytics dashboard for teachers
- [ ] Longer training with a larger, more varied dataset

---

## License

`[MIT / Apache 2.0 / etc.]` Add a `LICENSE` file to the repository.

---

## Author

**Bala Ganesh** ([@balaganeshanps](https://github.com/balaganeshanps))
