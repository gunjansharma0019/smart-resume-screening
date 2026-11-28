# 📄 Smart Resume Screening System

An intelligent resume screening application built using **Python, Machine Learning, NLP, and Streamlit**. This project helps evaluate how closely a candidate's resume matches a given job description using TF-IDF text similarity and skill-based matching.

The system analyzes resumes, calculates a match score, identifies matching skills, and highlights missing skills to support faster candidate evaluation.

## 🚀 Features

- 📂 **Multiple File Format Support:** Upload resumes in PDF, DOCX, and TXT formats.
- 📝 **Job Description Analysis:** Paste a job description for candidate evaluation.
- 🧠 **TF-IDF Text Similarity:** Uses TF-IDF vectorization and cosine similarity to compare resume content with job requirements.
- 🎯 **Skill Matching:** Identifies relevant skills present in the resume and job description.
- 📊 **Match Score:** Calculates an overall resume-to-job-description matching percentage.
- ✅ **Matching Skills:** Displays skills that match the job requirements.
- ⚠️ **Missing Skills Analysis:** Highlights skills required by the job but missing from the resume.
- 📄 **Extracted Resume Text:** Allows users to view the extracted resume content.
- 💻 **Interactive Dashboard:** Simple and user-friendly Streamlit interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Scikit-learn | TF-IDF and cosine similarity |
| PyPDF2 | PDF text extraction |
| python-docx | DOCX text extraction |
| Pandas | Data handling dependency |
| NumPy | Numerical computing dependency |
| Regular Expressions | Text preprocessing |

## ⚙️ How It Works

The application follows these steps:

1. **Upload Resume:** The user uploads a resume in PDF, DOCX, or TXT format.
2. **Enter Job Description:** The recruiter enters the job description.
3. **Text Extraction:** Resume content is extracted from the uploaded file.
4. **Text Preprocessing:** Text is converted to lowercase and cleaned.
5. **Skill Extraction:** Relevant technical skills are identified using a predefined skill list.
6. **Similarity Calculation:** TF-IDF vectorization and cosine similarity calculate textual similarity.
7. **Match Score Calculation:** Skill matching and text similarity are combined to calculate the final score.
8. **Result Generation:** The application displays the match percentage, matching skills, and missing skills.

## 📊 Match Score Calculation

The system uses two components:

- Skill Matching Score: 70% weight
- Text Similarity Score: 30% weight

**Final Match Score:**

`Final Score = (0.70 × Skill Score) + (0.30 × Similarity Score)`

When no recognized job-description skills are detected, the system uses the text similarity score directly.

### Match Categories

| Match Score | Result |
|---|---|
| 70% and above | Strong Match |
| 50%–69.99% | Moderate Match |
| Below 50% | Low Match |

## 📁 Project Structure

```text
smart-resume-screening/
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/gunjansharma0019/smart-resume-screening.git
```

### 2. Navigate to the Project Folder

```bash
cd smart-resume-screening
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## 🎯 Applications

- Initial resume screening
- Candidate-job matching
- Recruitment assistance
- Skill gap identification
- HR and talent acquisition workflows

## 🔮 Future Enhancements

- Multiple resume screening and candidate ranking
- Advanced NLP and semantic similarity
- Candidate database management
- Recruiter login and authentication
- Downloadable screening reports
- Resume improvement recommendations
- Advanced analytics dashboard

## 👩‍💻 Author

**Gunjan Sharma**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: [gunjansharma0019](https://github.com/gunjansharma0019)

LinkedIn: [Gunjan Sharma](https://www.linkedin.com/in/gunjansharma00/)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Python, Machine Learning, NLP, and Streamlit.**
