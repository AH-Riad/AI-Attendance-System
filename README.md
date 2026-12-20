# SnapClass — AI-Powered Attendance System

SnapClass is a Streamlit-based attendance management application that uses AI-assisted face recognition to help teachers record classroom attendance. Students can create a profile, sign in using their face, join subjects with a subject code or QR link, and review their attendance. Teachers can manage subjects, share enrollment links, analyze classroom photos, review attendance results, and save confirmed records.

- **Live application:** [SnapClass attendance app](https://snapclass-riad.streamlit.app/)
- **Application source code:** [AI-Attendance-System](https://github.com/AH-Riad/AI-Attendance-System)
- **Live landing page:** [Visit SnapClass landing page](https://snap-class-landing-page-coral-eight.vercel.app/)
- **Landing page source code:** [SnapClass-LandingPage](https://github.com/AH-Riad/SnapClass-LandingPage)

---

## Features

### Student portal

- Register a student profile using a name and a camera image.
- Generate a facial embedding during registration and use face recognition for subsequent sign-ins.
- Optionally record a voice sample for the experimental voice-attendance feature.
- Join a subject using a subject code or a teacher-shared QR/link.
- View enrolled subjects and attendance totals.
- Unenroll from a subject.

### Teacher portal

- Register and sign in with a username and password. Passwords are hashed with `bcrypt` before storage.
- Create subjects with a subject code, name, and section.
- Share a subject code and QR/link so students can join a class.
- Capture classroom photos using the camera or upload image files.
- Run face analysis on the selected classroom photos and review the detected attendance before saving it.
- Use the experimental voice-attendance interface to analyze a classroom audio recording.
- View attendance records grouped by session, subject, and subject code.

### Recognition and data

- Face processing uses `dlib` face detection and a 128-dimensional face descriptor.
- A scikit-learn Support Vector Classifier (SVC) is trained from stored student face embeddings.
- Voice processing uses `librosa` and `Resemblyzer`; this feature should be considered experimental and validated with real recordings before relying on it for official attendance.
- Supabase provides the database and REST API used by the application.

---

## Technology stack

| Area | Technologies |
|---|---|
| User interface | Streamlit |
| Language | Python |
| Face recognition | dlib, `face_recognition_models`, NumPy, scikit-learn |
| Voice processing | librosa, Resemblyzer |
| Database/API | Supabase |
| Password hashing | bcrypt |
| QR code generation | Segno |
| Image handling | Pillow |
| Data handling | pandas, NumPy |

---

## Project structure

```text
AI-Attendance-System/
├── app.py
├── requirements.txt
├── README.md
└── src/
    ├── components/
    │   ├── dialog_add_photo.py
    │   ├── dialog_attendance_results.py
    │   ├── dialog_auto_enorll.py
    │   ├── dialog_create_subject.py
    │   ├── dialog_enroll.py
    │   ├── dialog_share_subject.py
    │   ├── dialog_voice_attendance.py
    │   ├── footer.py
    │   ├── header.py
    │   └── subject_card.py
    ├── database/
    │   ├── config.py
    │   └── db.py
    ├── pipelines/
    │   ├── face_pipeline.py
    │   └── voice_pipeline.py
    ├── screens/
    │   ├── home_screen.py
    │   ├── student_screen.py
    │   └── teacher_screen.py
    └── ui/
        └── base_layout.py
```

---

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/AH-Riad/AI-Attendance-System.git
cd AI-Attendance-System
```

### 2. Create and activate a virtual environment

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The requirements pin `setuptools==80.9.0` because the current `face_recognition_models` dependency imports `pkg_resources`. Keep this pin unless the face-recognition dependency is updated and compatibility is verified.

### 4. Configure Supabase credentials

The application reads its Supabase connection settings from Streamlit secrets in `src/database/config.py`:

```python
st.secrets["SUPABASE_URL"]
st.secrets["SUPABASE_KEY"]
```

Create a local secrets file at `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "https://YOUR-PROJECT-REF.supabase.co"
SUPABASE_KEY = "YOUR-SUPABASE-API-KEY"
```

Replace the placeholders with the URL and API key from your Supabase project. Do not commit this file or publish your credentials. The repository's current `.gitignore` excludes the `.streamlit/` directory.

### 5. Start the application

```bash
streamlit run app.py
```

Streamlit will print a local URL, usually `http://localhost:8501`.

---

## Supabase database setup

Create the following tables in the Supabase project. The names and columns below reflect the fields queried or written by the current application code. Configure primary keys and foreign keys so that Supabase can resolve the nested relationships used in the queries.

| Table | Columns used by the application |
|---|---|
| `teachers` | `teacher_id`, `username`, `password`, `name` |
| `students` | `student_id`, `name`, `face_embedding`, `voice_embedding` |
| `subjects` | `subject_id`, `subject_code`, `name`, `section`, `teacher_id` |
| `subject_students` | `student_id`, `subject_id` |
| `attendance_logs` | `student_id`, `subject_id`, `timestamp`, `is_present` |

### Required relationships

- `subjects.teacher_id` references `teachers.teacher_id`.
- `subject_students.student_id` references `students.student_id`.
- `subject_students.subject_id` references `subjects.subject_id`.
- `attendance_logs.student_id` references `students.student_id`.
- `attendance_logs.subject_id` references `subjects.subject_id`.

The `subject_students` table name is intentional: the application uses the singular `subject` form. Do not rename it to `subjects_students` unless you also update every matching query in the code.

Make sure the tables are exposed through the Supabase Data API and that the API key and database permissions allow the operations the application needs. Apply appropriate Row Level Security (RLS) policies for your deployment; do not disable security policies blindly just to make a query work.

> The table list documents the columns referenced by this codebase. It is not a complete SQL migration or a substitute for checking your existing Supabase schema, column types, defaults, indexes, and RLS policies.

---

## Application workflow

1. A visitor chooses the Student Portal or Teacher Portal from the home screen.
2. A student registers with a face image, or signs in by presenting their face to the camera.
3. A teacher registers or signs in, then creates a subject.
4. The teacher shares the subject code or QR/link with students.
5. Students join the subject from their portal or follow the QR/link to the quick-enrollment flow.
6. The teacher selects a subject, captures or uploads classroom photos, and runs face analysis.
7. The teacher reviews the proposed attendance and confirms it to save the records in Supabase.
8. Students and teachers can view attendance information from their respective portals.

---

## Deployment on Streamlit Community Cloud

1. Push the project to GitHub.
2. Create or open the app in [Streamlit Community Cloud](https://share.streamlit.io/).
3. Select this repository, the deployment branch, and `app.py` as the main file.
4. Add the following values in the app's **Secrets** settings:

   ```toml
   SUPABASE_URL = "https://YOUR-PROJECT-REF.supabase.co"
   SUPABASE_KEY = "YOUR-SUPABASE-API-KEY"
   ```

5. Deploy or reboot the app after dependency or secrets changes.

Keep `setuptools==80.9.0` in `requirements.txt` for the currently used `face_recognition_models` package. A dependency upgrade should be tested with a clean deployment before changing this pin.

---

## Important notes and limitations

- Face recognition depends on the quality, lighting, angle, and visibility of faces in the input images. Test it with representative classroom conditions.
- The face-recognition model is trained from student embeddings stored in Supabase. Register students with clear, suitable face images.
- Voice attendance is experimental in the current code. Validate its implementation and recognition performance before using it as an authoritative attendance method.
- The application stores biometric embeddings. Treat them as sensitive personal data, obtain appropriate consent, restrict database access, and define retention/deletion procedures before using the system with real students.
- This project is an attendance-assistance tool. Teachers should review the proposed results before confirming attendance.

---

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make focused changes and test the affected student and teacher flows.
4. Do not commit virtual environments, Streamlit secrets, API keys, or other credentials.
5. Open a pull request describing the change and how it was tested.

---

## Author

**AH-Riad**  
GitHub: [@AH-Riad](https://github.com/AH-Riad)
