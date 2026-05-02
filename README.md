# 🎓 TN InternFair

> **CSR-Powered Fair Internship Ecosystem — Government of Tamil Nadu**
> *Get Paid During Evaluation • AI-Fair Assessment • Government Verified • Blockchain Transparent*

---

## 📖 About the Project - Problem It Solves

**The Problem:**
Students in Tamil Nadu often face exploitation during internship assessments. They spend weeks building assignments or completing tasks for companies without any guarantee of a job, and without being compensated for their time and effort. Companies, on the other hand, struggle to efficiently evaluate candidates at scale and often lack a structured way to utilize their Corporate Social Responsibility (CSR) funds meaningfully.

**The Solution:**
TN InternFair is a comprehensive ecosystem that revolutionizes the internship hiring process:
1. **Compensated Assessments:** Companies must deposit CSR funds into an escrow wallet to post a task. Students are paid for completing evaluation tasks, whether they are hired or not.
2. **AI-Powered Fair Evaluation:** Submissions are automatically evaluated by a crew of AI agents (CrewAI) for technical correctness, plagiarism, and skill alignment, removing human bias.
3. **Government Oversight & Blockchain Audit:** The government monitors the entire platform to prevent exploitation. All transactions and scores are logged on an immutable blockchain ledger to ensure complete transparency.

---

## ✨ Features

- **For Students:**
  - Guaranteed payouts from company CSR funds for valid evaluation task submissions.
  - Resume AI analysis and automated skill-to-task matching.
  - Built-in wallet with transparent transaction history.
- **For Companies:**
  - Automated AI candidate ranking (Technical, Originality, Skills Match).
  - CSR fund management via an escrow system (funds lock upon task creation, release upon AI evaluation, refund if task expires).
  - Plagiarism and fraud detection.
- **For Government / Admins:**
  - Live dashboards tracking CSR funds utilized and exploitation prevented.
  - Bias monitoring and company compliance reporting.
  - Blockchain transaction ledger viewer for auditing.

---

## 🛠️ Tech Stack Used

### Frontend
- **HTML5, CSS3, Vanilla JavaScript:** Chosen for a lightweight, dependency-free frontend that is fast to load and easy to maintain without requiring a heavy build step.
- **Custom CSS Animations & CSS Variables:** Used to build a modern design system without relying on external libraries like Tailwind or Bootstrap, keeping the UI bespoke.

### Backend
- **FastAPI (Python):** Selected for its high performance, async capabilities, and auto-generated API documentation (Swagger UI).
- **MongoDB / Motor:** Used as the NoSQL database for flexible schema design (users, tasks, transactions) with async drivers for fast I/O.
- **PyJWT & Passlib:** Utilized for secure authentication, token generation, and password hashing (bcrypt).

### AI & Algorithms
- **CrewAI:** A multi-agent AI framework used to orchestrate 4 specialized AI evaluators (Technical, Plagiarism, Resume, Fraud). Chosen because it breaks down complex evaluation logic into dedicated expert personas.
- **Ollama (LLaMA3 / Local LLMs):** Runs the LLMs locally to ensure data privacy (student code isn't sent to cloud APIs) and zero API costs.
- **LangChain:** Used alongside CrewAI to manage prompts and embedding similarities.

### Security & Transparency
- **Blockchain Ledger (SHA-256 Hashing):** A custom immutable ledger algorithm that chains transaction hashes (`SHA256(timestamp + from + to + amount + prev_hash)`). Used to guarantee that payment and grading records cannot be tampered with.

---

## 📋 Prerequisites

To run the full stack locally, you will need:
- **Python 3.9+**
- **Ollama** (installed and running locally with the `llama3` model for AI evaluation)
- **MongoDB** (optional, the system can fallback to in-memory mock data if MongoDB is not running)

---

## 🚀 How to Run

### 1. Frontend Only (Mock Data Mode)
The frontend works completely standalone using mock data. No installation required.
```bash
cd frontend
python -m http.server 3000
# Open http://localhost:3000 in your browser
```

### 2. Full Stack Setup (With Backend)

**Step 1: Setup Backend Environment**
```bash
# Clone the repository
git clone https://github.com/jenilia2786/TN-InternFair-A-CSR-Powered-Fair-Internship-Platform.git
cd TN-InternFair-A-CSR-Powered-Fair-Internship-Platform

# Create virtual environment and activate
python -m venv venv
source venv/bin/activate        # Linux/Mac
# venv\Scripts\activate         # Windows

# Install dependencies
pip install -r requirements.txt
```

**Step 2: Configure Environment**
```bash
cp .env.example .env
# Edit .env to set your JWT_SECRET and MONGODB_URL (if using MongoDB)
```

**Step 3: Start AI Service (Ollama)**
```bash
# Ensure Ollama is running in the background
ollama run llama3
```

**Step 4: Generate Mock Data & Start Backend**
```bash
# Generate mock users, companies, and tasks
python -m backend.database.mock_data

# Start the FastAPI server
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# API Docs available at: http://localhost:8000/docs
```

**Step 5: Start Frontend**
```bash
# Open a new terminal
cd frontend
python -m http.server 3000
```

---

## 🔗 Links to Test

Once the local servers are running, use these direct links and credentials to test different user flows:

**Frontend Application:** [http://localhost:3000](http://localhost:3000)  
**Backend API Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)

### 🔑 Test Credentials

| Role | Login Page | Email | Password | Notes |
|------|------------|-------|----------|-------|
| **Student** | `/frontend/student/login.html` | `student1@nm.tn.gov.in` | `student123` | Has ₹12,400 in wallet |
| **Student** | `/frontend/student/login.html` | `student2@nm.tn.gov.in` | `student123` | Has ₹8,750 in wallet |
| **Company** | `/frontend/company/login.html` | `techcorp@company.com` | `company123` | CSR Escrow: ₹2.45L |
| **Company** | `/frontend/company/login.html` | `startup@company.com` | `company123` | CSR Escrow: ₹78K |
| **Government** | `/frontend/government/login.html` | `admin@tn.gov.in` | `admin123` | Requires OTP: `123456` |

---

*Built for TN InternFair Hackathon — Transforming Internship Culture in Tamil Nadu*
