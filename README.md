<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,24&height=200&section=header&text=🌐%20SnapClass%20Landing%20Page&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Marketing%20Site%20for%20the%20SnapClass%20AI%20Attendance%20System&descAlignY=60&descAlign=50" width="100%"/>

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

**[🚀 Live App →](https://snapclass-ai-attendance-bytechwithronak.streamlit.app/)**

</div>

---

## 📌 Project Overview

The **SnapClass Landing Page** is the marketing frontend for the [SnapClass AI Attendance](https://github.com/ronakrajput8882/SnapClass-Ai-Attendance) system — a multi-modal biometric attendance platform using face recognition and voice identification.

Built with **Flask + Jinja2** and deployed on **Vercel**, the landing page showcases the product's features, walks through the teacher and student journey step-by-step, and drives conversions to the live Streamlit app.

| Attribute | Details |
|:---|:---|
| 🖥️ Framework | Flask (Python) + Jinja2 templating |
| 🎨 Frontend | Vanilla HTML5 / CSS3 / JavaScript |
| ☁️ Deployment | Vercel (serverless Python via `@vercel/python`) |
| 🔗 Live Product | [snapclass-ai-attendance-bytechwithronak.streamlit.app](https://snapclass-ai-attendance-bytechwithronak.streamlit.app/) |

---

## 🔄 Pipeline Workflow

```
Flask Route (/) → Jinja2 render_template → index.html → Static Assets (CSS/JS/IMG) → Vercel CDN
```

### 1️⃣ Flask Backend

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')
```

- Single-route Flask app — all page logic lives in the HTML/CSS/JS layer
- Jinja2 handles static asset URL generation (`url_for('static', ...)`)
- Gunicorn serves the app in production

### 2️⃣ Vercel Deployment

```json
{
  "builds": [{ "src": "app.py", "use": "@vercel/python" }],
  "routes": [{ "src": "/(.*)", "dest": "app.py" }]
}
```

- All routes forwarded to `app.py` via Vercel's Python runtime
- Static files served through Flask's static handler
- Zero-config CI/CD — push to main → auto-deploy

---

## 🎨 Page Sections

| Section | Description |
|:---|:---|
| 🦸 **Hero** | Full-screen header with floating demo cards, CTA buttons, and product tagline |
| ✨ **Features** | 3-card grid — AI Face Analysis, Sequential Voice ID, QR-Driven Roster |
| 👨‍🏫 **Teacher's Journey** | 6-step visual walkthrough (Login → Dashboard → Course → FaceID → VoiceID → Records) |
| 🛠️ **Tech Stack** | 4-card layout covering Streamlit/Flask, Vision AI, Audio AI, and Supabase |
| 🎓 **Student's Journey** | 3-phase flow (Enrollment → Biometric Registration → Dashboard) |
| 📣 **CTA Strip** | Full-width purple conversion section with direct app link |
| 🔗 **Footer** | Brand info, product links, experience links, company links |

---

## 🗂️ Repository Structure

```
SnapClass-Landing-Page/
│
├── app.py                  # Flask app — single route, renders index.html
├── requirements.txt        # flask, gunicorn
├── vercel.json             # Vercel deployment config
├── LICENSE
│
├── templates/
│   └── index.html          # Full landing page (Jinja2 template)
│
└── static/
    ├── css/
    │   └── style.css       # All page styles
    ├── js/
    │   └── script.js       # Scroll animations, interactions
    ├── fonts/              # Custom font files
    └── img/
        ├── logo.png
        ├── app_logo.png
        └── demo/           # Product screenshot assets
            ├── snap-landing.png
            ├── snap-teacher-flow-1-login.png
            ├── snap-teacher-flow-2-dashboard.png
            ├── snap-teacher-flow-3-create-course.png
            ├── snap-teacher-flow-5.1-voice-attendance.png
            ├── snap-teacher-flow-5.2-photo-attendance.png
            ├── snap-teacher-flow-5-see-stored-records.png
            ├── snap-student-flow-1-login.png
            ├── snap-student-flow-2-enroll.png
            └── snap-student-flow-3-dashboard.png
```

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/ronakrajput8882/SnapClass-Landing-Page.git
cd SnapClass-Landing-Page

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run locally
python app.py
# → http://localhost:5002

# 4. Deploy to Vercel
vercel --prod
```

---

## 🧠 Key Learnings

- A minimal Flask app is all you need to serve a production landing page on Vercel — no Django overhead required
- Jinja2's `url_for('static', filename=...)` keeps asset paths consistent between local dev and Vercel's serverless environment
- Structuring the landing page as a single `index.html` with CSS/JS split into static files makes Vercel deployment trivially simple
- Floating card animations in pure CSS (no libraries) significantly reduce page weight while maintaining visual impact

---

## 🛠️ Tech Stack

| Tool | Purpose |
|:---|:---|
| Python 3.10+ | Backend runtime |
| Flask | Web framework / route handler |
| Jinja2 | HTML templating |
| Gunicorn | WSGI production server |
| HTML5 / CSS3 | Page structure & styling |
| Vanilla JavaScript | Scroll animations & interactions |
| Vercel | Serverless deployment & CDN |

---

## 🔗 Related Repositories

| Repo | Description |
|:---|:---|
| [SnapClass-Ai-Attendance](https://github.com/ronakrajput8882/SnapClass-Ai-Attendance) | Core AI attendance app (Streamlit + dlib + Resemblyzer + Supabase) |
| [SnapClass-Landing-Page](https://github.com/ronakrajput8882/SnapClass-Landing-Page) | This repo — marketing landing page (Flask + Vercel) |

---

<div align="center">

### Connect with me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ronaksinh-rajput8882)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/techwithronak)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ronakrajput8882)

*If you found this useful, please ⭐ the repo!*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,24&height=100&section=footer" width="100%"/>

</div>
