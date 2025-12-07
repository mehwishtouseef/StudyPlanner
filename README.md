# Study Session Planner Assistant 📚

> An intelligent, AI-powered study schedule generator that transforms academic goals into actionable, personalized study plans.

[![Next.js](https://img.shields.io/badge/Next.js-14.2-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-blue)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38bdf8)](https://tailwindcss.com/)

## 🎯 Project Overview

**Study Session Planner** is a web application designed to help university students create structured, intelligent study schedules for exams, projects, and assignments. Instead of vague intentions like "I'll study tomorrow," students get concrete, day-by-day plans that allocate time based on topic difficulty, priority, and available hours.

**Built for**: Software Engineering Midterm Exam (Option 3)
**Course**: Software Engineering
**Semester**: Fall 2024

---

## ✨ Key Features

- **4-Step Wizard**: Intuitive interface for goal setting, topic entry, availability, and schedule generation
- **Intelligent Scheduling**: Allocates study time based on difficulty, priority, and availability
- **Smart Revision**: Automatically adds revision sessions for difficult topics
- **AI Study Assistant**: Integrated chatbot powered by Cerebras LLM
- **PDF Export**: Professional, formatted study schedules ready to print
- **Fully Responsive**: Works seamlessly on mobile, tablet, and desktop

---

## 🚀 Quick Start

### Prerequisites

- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher
- **Cerebras API Key**: Sign up at [Cerebras Cloud](https://cloud.cerebras.com/)

### Installation

```bash
# 1. Clone or navigate to project directory
cd study-planner

# 2. Install dependencies
npm install

# 3. Create environment file
cat > .env.local << EOF
CEREBRAS_API_KEY=your_api_key_here
EOF

# 4. Run development server
npm run dev

# 5. Open browser at http://localhost:3000/code
```

---

## 📖 How to Use

### Creating a Study Schedule

1. **Step 1 - Goal Setting**:
   - Select goal type (Final Exam, Midterm, Project, etc.)
   - Enter subject name
   - Choose deadline date
   - Select session length (45/60/90/120 min)

2. **Step 2 - Topics**:
   - Add study topics
   - Set difficulty (Easy/Medium/Hard)
   - Set priority (Low/Medium/High)

3. **Step 3 - Availability**:
   - Add time slots for each day
   - Multiple slots per day supported

4. **Step 4 - Generated Schedule**:
   - Review your personalized schedule
   - Download as PDF
   - Chat with AI assistant for study tips

### Using AI Study Assistant

Click the floating AI button (bottom-right) to:
- Get study tips and motivation
- Ask about time management techniques
- Request advice on specific topics
- Discuss stress management

---

## 💡 Example

### Input:
- Goal: Final Exam in Data Structures
- Deadline: 7 days from today
- Topics: Arrays (Easy), BST (Hard), DP (Hard)
- Availability: 2 hours daily on weekdays

### Output:
- 14-session study plan over 7 days
- Hard topics get 60% more time
- Revision sessions in final 2 days
- Total: ~12-14 hours of study time

---

## 🛠️ Development

```bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

---

## 📦 Tech Stack

- **Framework**: Next.js 14.2 with React 18
- **Styling**: Tailwind CSS 3.4
- **AI**: Cerebras Cloud (llama-3.3-70b / gpt-oss-120b)
- **PDF**: jsPDF + jspdf-autotable
- **Markdown**: react-markdown + remark-gfm
- **Icons**: lucide-react

---

## 📂 Project Structure

```
/
├── app/
│   ├── code/page.js          # Main Study Planner (1163 lines)
│   ├── api/chat/route.js     # AI Chatbot API (100 lines)
│   ├── page.js               # Homepage
│   └── globals.css           # Global styles
├── ProblemStatement.md       # Problem analysis
├── UseCases.md               # Use cases & design
├── TestPlan.md               # Test cases
├── AI-log.md                 # AI usage documentation
├── UI-Sketch-and-Vision.md   # UI design & future vision
├── ReleaseRoadmap.md         # 3mo/1yr/2yr roadmap
└── README.md                 # This file
```

---

## 🧪 Testing

See **TestPlan.md** for comprehensive test cases.

Manual testing checklist:
- ✅ Goal setting works
- ✅ Topic entry/removal works
- ✅ Schedule generation works
- ✅ PDF export downloads
- ✅ AI chatbot responds
- ✅ Responsive on all devices

---

## 🐛 Troubleshooting

### API key not found
```bash
# Ensure .env.local exists with:
CEREBRAS_API_KEY=your_actual_api_key

# Restart server
npm run dev
```

### PDF not downloading
- Check browser console for errors
- Allow popups/downloads in browser

### Build errors
```bash
# Clear cache and rebuild
rm -rf .next node_modules
npm install
npm run build
```

---

## 🚢 Deployment

### Vercel (Recommended)
1. Push to GitHub
2. Import repo on Vercel
3. Add `CEREBRAS_API_KEY` environment variable
4. Deploy

---

## 📊 Documentation

For complete documentation, see:
- **ProblemStatement.md**: Pain points, MVP goals, scope
- **UseCases.md**: 3 detailed use cases + system design
- **TestPlan.md**: 5 test cases with results
- **AI-log.md**: AI tools usage log (4 prompts documented)
- **UI-Sketch-and-Vision.md**: UI wireframes + future vision
- **ReleaseRoadmap.md**: 3-month, 1-year, 2-year evolution plan

---

## 🎓 Academic Integrity

- Developed individually for SE Midterm Exam
- AI tools (Claude Code) used with full documentation
- All code understood and can be explained in viva
- No code copied from classmates

---

## 📜 License

Academic project - All rights reserved

---

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Cerebras for LLM API access
- Tailwind CSS for rapid styling
- Claude Code (Anthropic) for development assistance

---

**Made with ❤️ for Software Engineering Midterm**
**Version**: 1.0 (MVP)
**Status**: Ready for Submission ✅