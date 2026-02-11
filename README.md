# AI Agent Mastery

> A 16-week professional certification program for building production-ready AI agents

## 📋 Program Overview

**AI Agent Mastery** is a comprehensive, free certification program designed for professionals in banking, finance, consulting, and technology who want to master the architecture, development, and deployment of autonomous AI agents.

### Program Structure
- **Duration**: 16 weeks
- **Format**: Monday-Friday daily lessons
- **Total Lessons**: 80 lessons
- **Certification**: Professional certificate upon completion
- **Cost**: 100% free

### Target Audience
- Software Engineers and Developers
- Data Scientists and ML Engineers
- Product Managers
- Technology Consultants
- Executives and Decision Makers
- Researchers and Academics

### Prerequisites
- Basic programming knowledge (Python preferred)
- Familiarity with APIs and web services
- Interest in AI/ML concepts (no prior AI experience required for Beginner track)

---

## 🗓️ Curriculum

| Week | Topic | Focus |
|------|-------|-------|
| 1 | Agent Fundamentals | Paradigm, lifecycle, types |
| 2 | Agent Architecture | Components, memory, planning |
| 3 | LLMs as Core | Prompting, context, structured output |
| 4 | Tools & Functions | Function calling, API integration |
| 5 | Memory & Persistence | Vector DBs, long-term memory |
| 6 | Planning & Reasoning | CoT, ReAct, Tree of Thoughts |
| 7 | Multi-Agent Systems | Coordination, communication |
| 8 | Modern Frameworks | LangChain, LangGraph, CrewAI |
| 9 | Prototyping | Testing, debugging, iteration |
| 10 | Enterprise Use Cases | Customer service, automation |
| 11 | Security & Ethics | Prompt injection, privacy, bias |
| 12 | Optimization | Cost, latency, scaling |
| 13 | UX & Human-Agent Interaction | Design, transparency, trust |
| 14 | Production Deployment | Docker, monitoring, CI/CD |
| 15 | Advanced Integrations | Legacy systems, cloud services |
| 16 | Capstone Project | End-to-end agent development |

---

## 📁 Repository Structure

```
lms/
├── index.html                    # Landing page with signup form
├── CURRICULUM.md                 # Detailed curriculum outline
├── README.md                     # This file
│
├── emails/                       # 80 daily email templates
│   ├── week01/                   # Week 1 emails
│   │   ├── day01-morning.md     # Morning lesson
│   │   ├── day01-evening.md     # Evening assessment
│   │   └── ...
│   ├── week02/
│   └── ... (through week16)
│
├── rubrics/                      # Evaluation system
│   ├── EVALUATION_RUBRICS.md    # Scoring criteria
│   └── GPT_EVALUATION_PROMPTS.md # GPT-4o-mini prompts
│
├── tracking/                     # Progress tracking
│   └── TRACKING_SCHEMA.md       # Airtable/Notion schema
│
└── assets/                       # Images, logos, etc.
```

---

## 🚀 Setup Instructions

### 1. Landing Page Deployment

The landing page (`index.html`) can be deployed to any static hosting service:

**Option A: Netlify (Recommended)**
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
cd lms
netlify deploy --prod --dir .
```

**Option B: GitHub Pages**
1. Push repository to GitHub
2. Enable GitHub Pages in repository settings
3. Select source branch (main)

**Option B: Vercel**
```bash
npm install -g vercel
cd lms
vercel --prod
```

### 2. Email Automation Setup

#### Using Mailchimp
1. Create 80 email campaigns (16 weeks × 5 days × 2 emails)
2. Use provided templates from `emails/` folder
3. Set up automation workflows for daily delivery
4. Configure merge tags: `{{name}}`, `{{email}}`

#### Using ConvertKit
1. Import email templates as sequences
2. Set up automation rules
3. Configure subscriber segmentation

#### Using Custom System (Python)
```python
# Example using SendGrid
from sendgrid import SendGridAPIClient
from sendgrid.helpers.mail import Mail

# Load email template
def send_daily_email(student_email, week, day, morning=True):
    template_path = f"emails/week{week:02d}/day{day:02d}-{'morning' if morning else 'evening'}.md"
    # ... email sending logic
```

### 3. Evaluation System Setup

#### GPT-4o-mini Integration
```python
import openai

def evaluate_submission(submission_text, week, day):
    prompt = load_evaluation_prompt(week, day)
    
    response = openai.ChatCompletion.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": prompt},
            {"role": "user", "content": submission_text}
        ]
    )
    
    return parse_evaluation(response.choices[0].message.content)
```

#### Using Make/Zapier
1. Trigger: New email submission received
2. Action: Send to GPT-4o-mini for evaluation
3. Action: Update tracking spreadsheet
4. Action: Send feedback email to student

### 4. Progress Tracking Setup

#### Airtable Setup
1. Create new base from "AI Agent Mastery" template
2. Import schema from `tracking/TRACKING_SCHEMA.md`
3. Set up automations for reminders and alerts
4. Create views for instructors and students

#### Notion Setup
1. Create database with properties from schema
2. Set up relations between tables
3. Configure rollups for calculated fields
4. Create dashboard views

#### Google Sheets + Apps Script
```javascript
// Auto-calculate overall scores
function calculateOverallScore(studentRow) {
  // Implementation
}

// Send weekly summary
function sendWeeklySummary() {
  // Implementation
}
```

---

## 📝 Daily Workflow

### Morning (8:00 AM)
1. Automation sends morning lesson email to all active students
2. Email includes: topic, resources, assignment, duration

### Student Work (Flexible)
1. Student receives email
2. Completes reading/watching resources
3. Works on assignment
4. Submits by replying to email or through portal

### Evening Evaluation (Automated)
1. Submission triggers GPT-4o-mini evaluation
2. Score and feedback generated (1-5 scale, 3 bullets, 1 suggestion)
3. Evening assessment email sent
4. Student completes quick self-assessment

### Weekly Project (Friday)
1. Larger project assignment
2. Due Sunday night
3. Human review (optional) or GPT evaluation
4. Score counts 2x daily assignments

---

## 🎯 Certification Requirements

To receive the AI Agent Mastery certificate:

1. **Completion**: All 80 daily submissions submitted
2. **Performance**: Overall average score ≥ 3.5/5.0
3. **Week Projects**: All 16 week projects submitted
4. **Capstone**: Final project score ≥ 4.0/5.0
5. **Timeline**: Complete within 20 weeks of enrollment

---

## 📊 Evaluation System

### Scoring Rubric
- **5 (Exceptional)**: Exceeds expectations, demonstrates mastery
- **4 (Proficient)**: Solid work, good understanding
- **3 (Satisfactory)**: Meets requirements, adequate understanding
- **2 (Developing)**: Partial understanding, needs improvement
- **1 (Beginning)**: Minimal understanding, significant gaps

### Feedback Format
Every evaluation includes:
- Score (1-5)
- Three specific feedback bullets (strengths)
- One concrete improvement suggestion

### Evaluation Methods
- **Daily Assignments**: GPT-4o-mini automated evaluation
- **Week Projects**: GPT-4o-mini with optional human review
- **Capstone Project**: Human evaluation required

---

## 🔒 Privacy & Security

### Data Handling
- Student data encrypted at rest
- Email addresses used only for course delivery
- Submissions retained for evaluation purposes only
- Option to delete data upon completion

### AI Evaluation
- GPT-4o-mini does not retain submission data
- No student PII sent to evaluation API
- Evaluation prompts do not include student identities

---

## 🤝 Contributing

This is an open educational resource. Contributions welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Areas for Contribution
- Additional email templates
- Translations
- Video content links
- Exercise variations
- Framework-specific examples

---

## 📜 License

MIT License - Free for personal and commercial use.

Attribution appreciated but not required.

---

## 🆘 Support

### Student Support
- Community Discord: [Link]
- Q&A Forum: [Link]
- Email: support@aiagentmastery.com

### Technical Issues
- GitHub Issues: [Repository issues]
- Documentation: [Wiki link]

---

## 🙏 Acknowledgments

- Built with inspiration from LangChain, Anthropic, and OpenAI research
- Evaluation system powered by GPT-4o-mini
- Community contributions welcome

---

## 📈 Future Roadmap

- [ ] Advanced track for experienced practitioners
- [ ] Domain-specific tracks (Finance, Healthcare, Legal)
- [ ] Live cohort sessions
- [ ] Mentor matching program
- [ ] Enterprise licensing

---

**Ready to master AI agents? Enroll at [your-domain.com]**

Built with 💙 for the future of enterprise AI
