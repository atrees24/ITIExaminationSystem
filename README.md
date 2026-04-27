# ITI Examination System — Enhanced Edition

A modern, fully-featured online examination platform built with **ASP.NET Core 8 MVC**, **Dapper**, and **SQL Server**.

---

## ✨ What's New in This Version

| Feature | Status |
|---|---|
| ⏱️ Exam Countdown Timer (auto-submit on time up) | ✅ New |
| 🔀 Question & Choice Randomization per student | ✅ New |
| 📊 Automatic score calculation on submission | ✅ Enhanced |
| 🔒 Prevent re-taking after submission | ✅ New |
| 🎨 Full UI/UX redesign (sidebar, dark nav, cards) | ✅ New |
| 🏗️ Clean Architecture (Service Layer + Interfaces) | ✅ New |
| 📐 ViewModels (no more ViewBag data passing) | ✅ New |
| 🔐 Anti-forgery token on all POST forms | ✅ New |
| 📱 Mobile-responsive sidebar layout | ✅ New |
| 🎉 Animated results page with confetti (pass) | ✅ New |

---

## 📁 Project Structure

```
ITIExaminationSystem/
├── Controllers/
│   ├── AccountController.cs    # Login, Logout
│   ├── ExamController.cs       # StartExam, TakeExam, SubmitExam, Result
│   ├── StudentController.cs    # Dashboard
│   └── HomeController.cs       # Root redirect
│
├── Interfaces/
│   ├── IExamService.cs         # Exam operations contract
│   └── IStudentService.cs      # Student operations contract
│
├── Services/
│   ├── ExamService.cs          # All exam DB logic (Dapper)
│   └── StudentService.cs       # All student DB logic (Dapper)
│
├── Models/                     # Domain models (map to DB tables)
├── ViewModels/                 # View-specific data shapes
│
├── Views/
│   ├── Account/Login.cshtml    # Split-panel login page
│   ├── Exam/TakeExam.cshtml    # Exam with timer + custom radio UI
│   ├── Exam/Result.cshtml      # Animated result with score ring
│   ├── Student/Index.cshtml    # Dashboard with stats + history
│   └── Shared/_Layout.cshtml   # Sidebar layout (used by dashboard)
│
└── wwwroot/
    ├── css/site.css            # Full design system
    └── js/site.js              # Sidebar toggle, UX helpers
```

---

## 🗄️ Database Setup

### Step 1: Run the Migration Script

Before running the app, execute `DatabaseMigration.sql` on your SQL Server:

```sql
-- It adds 3 new columns to Student_Exam:
-- IsSubmitted BIT     — prevents re-taking
-- StartedAt   DATETIME — when exam started
-- SubmittedAt DATETIME — when exam was submitted
```

Run in SSMS or via `sqlcmd`:
```bash
sqlcmd -S . -d ITIExaminationSystem -E -i DatabaseMigration.sql
```

### Step 2: Connection String

Update `appsettings.json` if your SQL Server instance differs:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=ITIExaminationSystem;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

---

## 🚀 Running the Project

```bash
cd ITIExaminationSystem
dotnet restore
dotnet run
```

Then open: `http://localhost:5000`

---

## 🔑 How the Features Work

### ⏱️ Exam Timer
- Duration is set to **30 minutes** (configurable in `ExamService.cs` → `DefaultDurationMinutes`)
- Timer counts down in the sticky header
- **Yellow** at 5 minutes remaining
- **Red & pulsing** at 1 minute remaining
- **Auto-submits** the form when time reaches 00:00
- A `beforeunload` warning prevents accidental tab closure

### 🔀 Randomization
- Questions are shuffled with `OrderBy(_ => Guid.NewGuid())` in `ExamService.GetExamForStudentAsync()`
- MCQ choices are **also** shuffled per attempt
- True/False choices remain fixed (True, False)

### 🔒 Prevent Re-taking
- When a student submits, `IsSubmitted = 1` is written to `Student_Exam`
- `TakeExam` action checks this flag on every load
- If already submitted → immediately redirected to `Result`
- The `SubmitExam` POST also checks the flag as a double guard

### 📊 Auto Score Calculation
- On submission, all answers are saved via `SP_SubmitStudentAnswer`
- Then `SP_CorrectExam` is called — your existing stored procedure handles grading
- The grade is stored back in `Student_Exam.Grade`
- Result page shows score, percentage, progress ring, and pass/fail status

---

## 🏗️ Architecture Principles Applied

| Principle | Implementation |
|---|---|
| **Single Responsibility** | Controllers only handle HTTP; Services handle data |
| **Dependency Inversion** | Controllers depend on `IExamService`, not `ExamService` |
| **DRY** | All SQL is in Services, not repeated across controllers |
| **PRG Pattern** | SubmitExam uses Post-Redirect-Get to prevent double submissions |
| **ViewModels** | No raw domain models passed to views; no `ViewBag` data leaking |

---

## 📦 NuGet Packages

| Package | Version | Purpose |
|---|---|---|
| Dapper | 2.1.66 | Micro-ORM for SQL queries |
| Microsoft.Data.SqlClient | 6.1.4 | SQL Server connection |

No Entity Framework — the project continues using **Dapper + Stored Procedures** as originally designed.
