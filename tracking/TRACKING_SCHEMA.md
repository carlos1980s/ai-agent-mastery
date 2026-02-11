# AI Agent Mastery - Student Progress Tracker

## Overview
This tracking system is designed to work with Airtable, Notion, or any spreadsheet application.

---

## Core Tables

### 1. Students Table

| Field Name | Type | Description |
|------------|------|-------------|
| Student ID | Text (Primary) | Unique identifier (e.g., STU-001) |
| Full Name | Text | Student's full name |
| Email | Email | Primary contact email |
| Company | Text | Organization they work for |
| Role | Select | Executive/Manager/Engineer/Data/Product/Consultant/Researcher/Other |
| Experience Level | Select | Beginner/Intermediate/Advanced |
| Enrollment Date | Date | When they joined the program |
| Status | Select | Active/Inactive/Completed/Dropped |
| Week Current | Number | Current week they're on (1-16) |
| Overall Score | Formula | Average of all submission scores |
| Certificate Status | Select | Not Eligible/In Progress/Eligible/Issued |

---

### 2. Submissions Table

| Field Name | Type | Description |
|------------|------|-------------|
| Submission ID | Text (Primary) | Unique ID (e.g., SUB-001-W01-D01) |
| Student | Link → Students | Associated student |
| Week | Number | Week number (1-16) |
| Day | Number | Day number (1-5) |
| Topic | Text | Topic for the day |
| Submission Date | DateTime | When submitted |
| Content | Long Text | The actual submission content |
| Score | Number (1-5) | Assigned score |
| Feedback Bullet 1 | Text | First feedback point |
| Feedback Bullet 2 | Text | Second feedback point |
| Feedback Bullet 3 | Text | Third feedback point |
| Improvement Suggestion | Long Text | Actionable improvement |
| Evaluated By | Select | GPT-4o-mini/Human |
| Evaluation Date | DateTime | When evaluated |
| Resubmission | Checkbox | Is this a resubmission? |
| Original Score | Number | Score before resubmission |

---

### 3. Week Projects Table

| Field Name | Type | Description |
|------------|------|-------------|
| Project ID | Text (Primary) | Unique ID (e.g., PRJ-W01) |
| Student | Link → Students | Associated student |
| Week | Number | Week number (1-16) |
| Project Title | Text | Title of the project |
| Submission Date | DateTime | When submitted |
| Content URL | URL | Link to project (GitHub, doc, etc.) |
| Architecture Score | Number (1-5) | Architecture & Design (25%) |
| Implementation Score | Number (1-5) | Technical Implementation (25%) |
| Completeness Score | Number (1-5) | Completeness (20%) |
| Documentation Score | Number (1-5) | Documentation (15%) |
| Innovation Score | Number (1-5) | Innovation/Creativity (15%) |
| Final Score | Formula | Weighted average |
| Feedback | Long Text | Detailed feedback |
| Status | Select | Submitted/Under Review/Approved/Needs Revision |

---

### 4. Capstone Projects Table

| Field Name | Type | Description |
|------------|------|-------------|
| Capstone ID | Text (Primary) | Unique ID |
| Student | Link → Students | Associated student |
| Project Title | Text | Title of capstone |
| Problem Statement | Long Text | What problem does it solve? |
| Demo URL | URL | Link to demo video/recording |
| Code Repository | URL | GitHub/GitLab link |
| Documentation | URL | Link to full documentation |
| Business Value Score | Number (1-5) | 20% weight |
| Technical Excellence Score | Number (1-5) | 25% weight |
| Completeness Score | Number (1-5) | 20% weight |
| Presentation Score | Number (1-5) | 15% weight |
| Innovation Score | Number (1-5) | 10% weight |
| Documentation Score | Number (1-5) | 10% weight |
| Final Score | Formula | Weighted average |
| Evaluator Notes | Long Text | Detailed evaluation |
| Status | Select | Planning/In Progress/Submitted/Approved/Excellence |

---

### 5. Weekly Progress Summary Table

| Field Name | Type | Description |
|------------|------|-------------|
| Summary ID | Text (Primary) | Unique ID |
| Student | Link → Students | Associated student |
| Week | Number | Week number |
| Days Completed | Number | Days submitted (0-5) |
| Days Late | Number | Days submitted after deadline |
| Week Average Score | Formula | Average score for the week |
| Project Submitted | Checkbox | Week project submitted? |
| Project Score | Number | Score for week project |
| Week Status | Select | On Track/Behind/Complete |
| Notes | Long Text | Any issues or achievements |

---

## Views (Recommended)

### For Instructors

1. **All Students Dashboard**
   - Grid view of all students with current status
   - Sorted by: Overall Score (descending)
   - Fields: Name, Status, Current Week, Overall Score, Certificate Status

2. **At-Risk Students**
   - Filter: Status = Active AND (Days Late > 3 OR Overall Score < 3.0)
   - Sorted by: Days Late (descending)

3. **Submissions Pending Review**
   - Filter: Score is empty
   - Group by: Week

4. **Week Project Reviews**
   - Filter: Week Projects where Status = "Submitted"
   - Sorted by: Submission Date

5. **Certificate Eligible**
   - Filter: Certificate Status = "Eligible"
   - All required fields completed

### For Students (Self-Service)

1. **My Progress**
   - Filter: Student = Current User
   - Shows all their submissions with scores

2. **My Week Projects**
   - Filter: Student = Current User
   - Project statuses and scores

3. **Leaderboard (Optional)**
   - Top 10 students by overall score
   - Anonymous or with permission

---

## Formulas

### Overall Score Calculation (Students Table)
```
AVERAGE(
  Submissions.Score,
  Week Projects.Final Score * 2,
  Capstone Projects.Final Score * 5
) / (1 + 2 + 5)
```

### Week Average (Weekly Progress Summary)
```
AVERAGE(
  Submissions.Score where Week = This Week
)
```

### Days Completed (Weekly Progress Summary)
```
COUNT(
  Submissions where Week = This Week AND Student = This Student
)
```

---

## Automations (Airtable/Notion)

### Daily Reminder Email
- **Trigger**: 24 hours before deadline
- **Condition**: Student has not submitted for current day
- **Action**: Send reminder email

### Late Submission Alert
- **Trigger**: Submission past deadline
- **Action**: Flag for review, notify instructor

### Score Below Threshold
- **Trigger**: Score < 3.0
- **Action**: Send encouragement email with resources

### Week Complete Celebration
- **Trigger**: All 5 days submitted for a week
- **Action**: Send congratulatory email

### Certificate Eligible Notification
- **Trigger**: All requirements met
- **Action**: Send certificate eligibility email with next steps

---

## Reports

### Weekly Instructor Report
- New enrollments this week
- Submissions received
- Average scores by week
- At-risk students
- Week project submissions

### Monthly Progress Report
- Completion rates by week
- Score trends
- Dropout analysis
- Certificate issuance

### Cohort Analytics
- Compare cohorts over time
- Identify challenging topics
- Optimize curriculum

---

## Export Formats

### For Certification
- Student name
- Completion date
- Final score
- Topics covered
- PDF certificate

### For Enterprise Reporting
- Anonymous progress data
- Completion rates
- Time-to-completion
- Score distributions

